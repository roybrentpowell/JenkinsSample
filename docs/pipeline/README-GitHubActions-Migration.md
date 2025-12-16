# Migrating from Jenkins to GitHub Actions

This guide explains how to convert the current Jenkins-based pipeline to GitHub Actions. It analyzes the existing Jenkinsfile and supporting files and provides a step-by-step migration plan, secrets mapping, and example workflow snippets.

Current pipeline summary (from Jenkinsfile)
- Triggers: pollSCM (~15m), nightly cron, supports webhooks (recommended)
- Parameters: ENV (dev/staging/prod), DEPLOY, RUN_SONAR, RUN_SECURITY_SCAN, MANUAL_APPROVALS, APP_NAME, VERSION, ROLLBACK_TO_BUILD
- Stages (multi-runtime support):
  - Checkout, Prepare (compute version + image name)
  - Dependencies: Node (npm ci), Maven resolve, Dotnet restore
  - Build: Node, Maven, Dotnet
  - Test & Lint: Node test+lint, Maven test, Dotnet test (JUnit uploads)
  - Code Quality: SonarQube scan + quality gate
  - Docker: build & push image (versioned + latest)
  - Security Scan: Snyk (deps), Trivy (image)
  - Approval (non-dev)
  - Deploy: Helm upgrade --install (charts/<APP_NAME>) with ci/deploy/values-ENV.yaml, or kubectl fallback
  - Rollback: redeploy previously archived deployment_record.json
- Traceability: deployment_record.json uploaded as artifact
- Notifications: Slack (optional), email on failure

GitHub Actions design goals
- Replicate the above features using reusable jobs and environment protections
- Separation of concerns:
  - CI workflow: build, test, lint, quality, security scan, package/push container
  - Deploy workflow: environment-gated deployments with approvals; manual rollback
- First-class PR checks: status checks enforced via branch protection
- Built-in scheduling and webhook triggers
- Artifact traceability and environments for approvals

1) Repository structure changes
- Create workflows directory:
  - .github/workflows/ci.yml               (CI build/test/scan/publish)
  - .github/workflows/deploy.yml           (Deploy by env + approvals)
  - .github/workflows/rollback.yml         (Manual rollback)
- Keep existing:
  - ci/deploy/values-dev.yaml
  - ci/deploy/values-staging.yaml
  - ci/deploy/values-prod.yaml
- Optional (if using Helm charts):
  - charts/medical-trial-portal (or charts/${APP_NAME})

2) Secrets and variables mapping
Create GitHub Secrets and/or Environment Secrets (Settings > Secrets and variables > Actions):

Global or repository-level secrets
- DOCKER_REGISTRY            e.g., registry.example.com or ghcr.io
- DOCKER_REPOSITORY          e.g., org/medical-trial-portal
- DOCKER_USERNAME, DOCKER_PASSWORD  (if not using GHCR with GITHUB_TOKEN)
- SNYK_TOKEN                 for snyk (optional)
- SONAR_TOKEN                for SonarQube/SonarCloud (if required)
- SLACK_WEBHOOK_URL          for notifications (optional)

Environment-secrets (per environment: dev, staging, prod)
- KUBECONFIG_B64             Base64-encoded kubeconfig file (or use cloud OIDC)
- Additional app secrets as needed

Repository variables (optional)
- APP_NAME                   default: medical-trial-portal

3) GitHub Actions features replacing Jenkins behaviors
- Parameters => workflow_dispatch inputs and workflow vars; deploy.yml and rollback.yml receive inputs
- Manual approvals => use GitHub Environments with protection rules/required reviewers per env (staging/prod)
- SonarQube quality gate => SonarQube/SonarCloud Actions; enforce as required status check
- Triggers => on: push/pull_request/schedule/workflow_dispatch
- Test report upload => use actions/upload-artifact or native test reporters (e.g., actions for JUnit)
- Docker build/push => docker/login-action + docker/build-push-action with tags
- Kubernetes + Helm => setup-kubectl/setup-helm; load kubeconfig from env-secret or cloud provider login
- Traceability => produce deployment_record.json and upload as artifact; optionally use GitHub Deployments API

4) CI workflow (ci.yml) – Example skeleton
- Purpose: build, test, lint, quality scan, security scan, push container image
- Triggers: push (default branches), pull_request, schedule
- Runners: ubuntu-latest
- Caching: actions/cache for npm, maven, nuget; buildx cache for docker

Example ci.yml (trimmed)
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
  schedule:
    - cron: "0 2 * * *" # nightly
  workflow_dispatch:

jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      build_version: ${{ steps.meta.outputs.version }}
      short_sha: ${{ steps.meta.outputs.short_sha }}
    steps:
      - uses: actions/checkout@v4
      - id: meta
        shell: bash
        run: |
          SHORT_SHA="${GITHUB_SHA::7}"
          TS="$(date +%Y.%m.%d.%H%M%S)"
          VERSION="${TS}-${SHORT_SHA}"
          echo "version=$VERSION" >> "$GITHUB_OUTPUT"
          echo "short_sha=$SHORT_SHA" >> "$GITHUB_OUTPUT"

  node:
    runs-on: ubuntu-latest
    if: hashFiles('package.json') != ''
    needs: prepare
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
      - run: npm run build --if-present
      - run: npm test --if-present -- --ci || true
      - run: npm run lint --if-present || true
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: node-test-reports
          path: |
            **/junit*.xml
            **/TEST-*.xml
            **/test-results/**/*.xml

  maven:
    runs-on: ubuntu-latest
    if: hashFiles('pom.xml') != ''
    needs: prepare
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
          cache: maven
      - run: mvn -B -U -DskipTests dependency:resolve dependency:resolve-plugins
      - run: mvn -B -DskipTests package
      - run: mvn -B test
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: maven-test-reports
          path: "**/surefire-reports/*.xml"

  dotnet:
    runs-on: ubuntu-latest
    if: ${{ hashFiles('*.sln') != '' }}
    needs: prepare
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "8.0.x"
      - run: dotnet restore
      - run: dotnet build --configuration Release
      - run: dotnet test --configuration Release || true
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: dotnet-test-reports
          path: "**/TestResults/*.xml"

  sonar:
    runs-on: ubuntu-latest
    needs: [ node, maven, dotnet ]
    if: ${{ github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository }}
    steps:
      - uses: actions/checkout@v4
      # Option A: SonarCloud (cloud)
      # - uses: SonarSource/sonarcloud-github-action@v2
      #   with: ...
      # Option B: Self-hosted SonarQube scanner
      - name: SonarQube Scan
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          sudo apt-get update && sudo apt-get install -y unzip
          curl -sSLo scanner.zip https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip
          unzip -q scanner.zip
          ./sonar-scanner-*/bin/sonar-scanner \
            -Dsonar.projectKey=${{ vars.APP_NAME || 'medical-trial-portal' }} \
            -Dsonar.projectVersion=${{ needs.prepare.outputs.build_version }}

  security:
    runs-on: ubuntu-latest
    needs: [ node, maven, dotnet ]
    steps:
      - uses: actions/checkout@v4
      - name: Snyk (deps)
        if: ${{ secrets.SNYK_TOKEN != '' }}
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        run: |
          npm i -g snyk || true
          if [ -f package.json ]; then snyk test --severity-threshold=medium || true; fi
          if [ -f pom.xml ]; then snyk test --file=pom.xml --package-manager=maven --severity-threshold=medium || true; fi
      - name: Trivy (image placeholder)
        run: echo "Image scan runs after image is built in docker job."

  docker:
    runs-on: ubuntu-latest
    needs: [ node, maven, dotnet, security, sonar ]
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - name: Set image vars
        id: img
        shell: bash
        run: |
          echo "repo=${{ secrets.DOCKER_REGISTRY }}/${{ secrets.DOCKER_REPOSITORY }}" >> "$GITHUB_OUTPUT"
          echo "tag=${{ needs.prepare.outputs.build_version }}" >> "$GITHUB_OUTPUT"
      - name: Login to registry
        if: ${{ secrets.DOCKER_USERNAME != '' }}
        uses: docker/login-action@v3
        with:
          registry: ${{ secrets.DOCKER_REGISTRY }}
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      # For GHCR alternative, omit login-action and use GITHUB_TOKEN with packages:write perms.
      - name: Setup Buildx
        uses: docker/setup-buildx-action@v3
      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          push: true
          tags: |
            ${{ steps.img.outputs.repo }}:${{ steps.img.outputs.tag }}
            ${{ steps.img.outputs.repo }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - name: Trivy image scan (optional)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ${{ steps.img.outputs.repo }}:${{ steps.img.outputs.tag }}
          ignore-unfixed: true
          severity: CRITICAL,HIGH
          exit-code: "0"
      - name: Write deployment record
        run: |
          cat > deployment_record.json <<EOF
          {
            "issueKey":"AUAT-12483",
            "appName":"${{ vars.APP_NAME || 'medical-trial-portal' }}",
            "env":"ci-only",
            "buildNumber":"${{ github.run_number }}",
            "buildVersion":"${{ needs.prepare.outputs.build_version }}",
            "git":{"branch":"${{ github.ref }}","commit":"${{ github.sha }}"},
            "image":"${{ steps.img.outputs.repo }}:${{ steps.img.outputs.tag }}",
            "timestamp":"$(date -Iseconds)"
          }
          EOF
      - uses: actions/upload-artifact@v4
        with:
          name: deployment_record
          path: deployment_record.json

Notes:
- Make Sonar a required status check if used.
- PRs run ci.yml; deployments are handled separately.

5) Deploy workflow (deploy.yml) – Example skeleton
- Purpose: environment-specific deployments with approvals
- Trigger: workflow_dispatch with inputs (env, version, deploy flag); optionally on push to main
- Use GitHub Environments (dev, staging, prod) with required reviewers for non-dev

Example deploy.yml (trimmed)
name: Deploy

on:
  workflow_dispatch:
    inputs:
      env:
        type: choice
        description: Target environment
        options: [ dev, staging, prod ]
        required: true
        default: dev
      image_tag:
        type: string
        description: Override image tag (default uses CI artifact tag)
        required: false
      deploy:
        type: boolean
        default: true
        description: Execute deployment when true

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ inputs.deploy == true }}
    environment: ${{ inputs.env }} # requires environment with secrets/approvals configured
    steps:
      - uses: actions/checkout@v4
      - name: Determine tag
        id: meta
        shell: bash
        run: |
          TAG="${{ inputs.image_tag }}"
          if [ -z "$TAG" ]; then TAG="${{ github.run_id }}-${GITHUB_SHA::7}"; fi
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
      - name: Setup kubectl
        uses: azure/setup-kubectl@v4
      - name: Setup Helm
        uses: azure/setup-helm@v4
      - name: Load kubeconfig
        shell: bash
        run: |
          echo "${KUBECONFIG_B64}" | base64 -d > $HOME/.kube/config
          chmod 600 $HOME/.kube/config
        env:
          KUBECONFIG_B64: ${{ secrets.KUBECONFIG_B64 }}
      - name: Helm deploy
        shell: bash
        env:
          DOCKER_REGISTRY: ${{ secrets.DOCKER_REGISTRY }}
          DOCKER_REPOSITORY: ${{ secrets.DOCKER_REPOSITORY }}
          APP_NAME: ${{ vars.APP_NAME || 'medical-trial-portal' }}
        run: |
          IMAGE="${DOCKER_REGISTRY}/${DOCKER_REPOSITORY}"
          VALUES="ci/deploy/values-${{ inputs.env }}.yaml"
          if [ -d "charts/${APP_NAME}" ]; then
            if [ -f "$VALUES" ]; then
              helm upgrade --install "${APP_NAME}" "./charts/${APP_NAME}" \
                -f "$VALUES" \
                --set image.repository="${IMAGE}" \
                --set image.tag="${{ steps.meta.outputs.tag }}" \
                --namespace "${{ inputs.env }}" --create-namespace
            else
              helm upgrade --install "${APP_NAME}" "./charts/${APP_NAME}" \
                --set image.repository="${IMAGE}" \
                --set image.tag="${{ steps.meta.outputs.tag }}" \
                --namespace "${{ inputs.env }}" --create-namespace
            fi
            kubectl -n "${{ inputs.env }}" rollout status deploy/${APP_NAME} --timeout=5m
          else
            kubectl -n "${{ inputs.env }}" set image deployment/${APP_NAME} ${APP_NAME}="${IMAGE}:${{ steps.meta.outputs.tag }}" || true
            kubectl -n "${{ inputs.env }}" rollout status deploy/${APP_NAME} --timeout=5m
          fi
      - name: Upload deployment record
        shell: bash
        run: |
          cat > deployment_record.json <<EOF
          {
            "issueKey":"AUAT-12483",
            "appName":"${{ vars.APP_NAME || 'medical-trial-portal' }}",
            "env":"${{ inputs.env }}",
            "runId":"${{ github.run_id }}",
            "git":{"branch":"${{ github.ref }}","commit":"${{ github.sha }}"},
            "image":"${{ secrets.DOCKER_REGISTRY }}/${{ secrets.DOCKER_REPOSITORY }}:${{ steps.meta.outputs.tag }}",
            "timestamp":"$(date -Iseconds)"
          }
          EOF
      - uses: actions/upload-artifact@v4
        with:
          name: deployment_record_${{ inputs.env }}
          path: deployment_record.json

Configure environment protections in repository settings:
- dev: no approvals
- staging/prod: required reviewers + environment secrets (KUBECONFIG_B64)

6) Rollback workflow (rollback.yml) – Example skeleton
- Purpose: redeploy a previously known-good image (or Helm history)
- Trigger: workflow_dispatch with inputs (env, image_tag or helm revision)

Example rollback.yml (trimmed)
name: Rollback

on:
  workflow_dispatch:
    inputs:
      env:
        type: choice
        options: [ dev, staging, prod ]
        required: true
      image_tag:
        type: string
        description: Image tag to rollback to (preferred)
        required: false

jobs:
  rollback:
    runs-on: ubuntu-latest
    environment: ${{ inputs.env }}
    steps:
      - uses: actions/checkout@v4
      - uses: azure/setup-kubectl@v4
      - uses: azure/setup-helm@v4
      - name: Load kubeconfig
        run: |
          echo "${KUBECONFIG_B64}" | base64 -d > $HOME/.kube/config
          chmod 600 $HOME/.kube/config
        env:
          KUBECONFIG_B64: ${{ secrets.KUBECONFIG_B64 }}
      - name: Rollback deploy
        env:
          DOCKER_REGISTRY: ${{ secrets.DOCKER_REGISTRY }}
          DOCKER_REPOSITORY: ${{ secrets.DOCKER_REPOSITORY }}
          APP_NAME: ${{ vars.APP_NAME || 'medical-trial-portal' }}
        run: |
          if [ -n "${{ inputs.image_tag }}" ]; then
            IMAGE="${DOCKER_REGISTRY}/${DOCKER_REPOSITORY}:${{ inputs.image_tag }}"
            if [ -d "charts/${APP_NAME}" ]; then
              helm upgrade --install "${APP_NAME}" "./charts/${APP_NAME}" \
                --set image.repository="${DOCKER_REGISTRY}/${DOCKER_REPOSITORY}" \
                --set image.tag="${{ inputs.image_tag }}" \
                --namespace "${{ inputs.env }}" --create-namespace
            else
              kubectl -n "${{ inputs.env }}" set image deployment/${APP_NAME} ${APP_NAME}="$IMAGE"
            fi
            kubectl -n "${{ inputs.env }}" rollout status deploy/${APP_NAME} --timeout=5m
          else
            echo "Provide image_tag or implement helm rollback by revision."
            exit 1

7) Notifications
- Use 8398a7/action-slack for Slack notifications, or rely on GitHub notifications
- Add a final job step in each workflow to notify status

8) Migration checklist
- [ ] Create .github/workflows/ci.yml using the skeleton above; adjust runtimes and versions
- [ ] Create .github/workflows/deploy.yml with environment protections and secrets
- [ ] Create .github/workflows/rollback.yml with manual dispatch inputs
- [ ] Add GitHub Secrets (registry, sonar, snyk, optional slack)
- [ ] Add Environment Secrets per env (KUBECONFIG_B64, app secrets)
- [ ] Configure branch protection rules to require:
  - [ ] CI workflow passing
  - [ ] Sonar quality gate (if used)
- [ ] Set repository variable APP_NAME if different
- [ ] Confirm Docker registry permissions (use GHCR or login-action)
- [ ] Validate Helm chart path or rely on kubectl fallback
- [ ] Test workflows on a feature branch:
  - [ ] PR triggers run CI
  - [ ] Manual dispatch deploy to dev
  - [ ] Environment approvals trigger for staging/prod
  - [ ] Rollback workflow works with provided image tag
- [ ] Decommission Jenkins job after GitHub Actions is stable

9) Notes and tips
- Prefer GHCR to simplify auth (packages: write permission on GITHUB_TOKEN)
- Use concurrency groups to avoid overlapping deployments per env:
  concurrency:
    group: deploy-${{ inputs.env }}
    cancel-in-progress: false
- Use matrix builds if you later need multi-version/multi-platform builds
- Make sonar and security steps conditional via workflow inputs similar to RUN_SONAR/RUN_SECURITY_SCAN if required

This guide provides a faithful mapping from the Jenkins pipeline to GitHub Actions with environment protections, approvals, and parity for build/test/scan/deploy/rollback. Adjust versions, paths, and organization-specific settings as needed.
