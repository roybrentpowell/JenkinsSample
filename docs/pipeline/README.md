# Jenkins Pipeline for Medical Trial Portal (AUAT-12483)

This document describes the Jenkins CI/CD pipeline implemented in the repository Jenkinsfile and the environment-specific Helm values under ci/deploy. It maps directly to acceptance criteria in AUAT-12483.

Scope:
- Multi-runtime support (Node/Java/.NET) auto-detected per repo
- Build, test, code quality, security scanning, containerization, and Kubernetes deployment
- Rollback and traceability
- SCM and scheduled triggers
- Notifications (Slack/Email optional)

Repository artifacts:
- Jenkinsfile
- ci/deploy/values-dev.yaml
- ci/deploy/values-staging.yaml
- ci/deploy/values-prod.yaml
- charts/<appName> (optional; Helm path expected when using Helm-based deploy)

## Acceptance Criteria Mapping

1. Jenkinsfile with Groovy DSL stored in the repository
   - Implemented at repo root as Jenkinsfile.

2. Stages for checkout, dependency resolution, build, testing, code quality, security scanning, deployment
   - Stages: Checkout, Prepare, Dependencies, Build, Test & Lint, Code Quality (SonarQube), Enforce Quality Gate, Docker: Build & Push, Security Scan, Approval (non-dev), Deploy, Rollback.

3. Supports scheduled builds and builds triggered by code changes in GitHub
   - triggers { pollSCM('H/15 * * * *'); cron('H 2 * * *') }
   - Use GitHub webhooks for immediate SCM triggers (recommended for Multibranch Pipeline).

4. Build and deployment time reduced by automation/parallelization
   - Parallel dependency install, build, and test where possible; caching-friendly steps (npm ci, Maven local cache, Docker layer cache).

5. Prevents environment inconsistencies
   - Env-specific values files (ci/deploy/values-*.yaml), manual approvals for non-dev, rollout status checks, namespace isolation.

6. Automatic verification before merging to main
   - Unit tests, lint, and SonarQube quality gate. Use GitHub branch protection rules to require Jenkins and Sonar status checks.

7. Traceability of deployed code
   - deployment_record.json archived with commit, branch, image tag, env, build number/version.

8. Rollback mechanism
   - Set ROLLBACK_TO_BUILD parameter to re-deploy a previously archived release (via Helm or kubectl).

9. Notification mechanisms
   - Slack notifications (optional) and Email-ext on failure.

10. Env-specific deployment configurations
   - ci/deploy/values-dev.yaml, values-staging.yaml, values-prod.yaml provided. Chart-based deploy with overrides.

11. Documentation provided
   - This README covers setup, usage, prerequisites, and troubleshooting.

## Prerequisites

Jenkins
- Jenkins controller with:
  - Pipeline, Pipeline: Declarative, Credentials, Git, GitHub Branch Source
  - Copy Artifact, Email Extension (Email-ext), Slack Notification (optional)
  - SonarQube Scanner for Jenkins (for waitForQualityGate)
  - Kubernetes CLI (kubectl), and Helm installed on build agents
  - Docker installed on Linux agents with permission to build and push
  - Node.js/npm, Java+Maven, and .NET SDK as needed by your repository
  - Optional: trivy CLI for image scanning, snyk CLI (or `npx snyk`) for deps scanning

Agents
- Linux agent(s) labeled linux (pipeline agent label is linux)
- Tools on agent PATH: docker, kubectl, helm, node/npm, java/mvn, dotnet (as needed), trivy (optional), `npx` available.

SonarQube
- Jenkins “Manage Jenkins > Configure System” SonarQube server named: SonarQube
- If using standalone sonar-scanner, ensure it is installed or configured via Jenkins tool management.

Credentials
- docker-registry (Username/Password): for `docker login` to DOCKER_REGISTRY
- snyk-token (Secret Text): Snyk auth token (optional)
- kubeconfig-dev (Secret File): kubeconfig for dev cluster/namespace
- kubeconfig-staging (Secret File): kubeconfig for staging
- kubeconfig-prod (Secret File): kubeconfig for prod

Environment Variables (Jenkins global or in job)
- DOCKER_REGISTRY (e.g., registry.example.com or ghcr.io/org)
- DOCKER_REPOSITORY (e.g., org/medical-trial-portal)
- SLACK_CHANNEL (optional, e.g., #cicd-alerts; requires Slack plugin config)

GitHub Integration
- For instant SCM triggers use a Multibranch Pipeline with GitHub app/webhook configured
- Protect target branches and require Jenkins build success and Sonar quality gate

## Pipeline Parameters

- ENV: dev | staging | prod (target environment)
- DEPLOY: boolean, default true (skip deployment if false)
- RUN_SONAR: boolean, default true (enable Sonar analysis and quality gate)
- RUN_SECURITY_SCAN: boolean, default true (Snyk/Trivy scanning)
- MANUAL_APPROVALS: boolean, default true (approval for non-dev)
- APP_NAME: application release name (defaults to medical-trial-portal)
- VERSION: optional explicit version (otherwise timestamp+shortSHA)
- ROLLBACK_TO_BUILD: if set, pipeline performs rollback using artifacts from that build

## Triggers

- SCM: recommended via GitHub webhook (in Multibranch)
- pollSCM: fallback every ~15 minutes
- cron: nightly build around 02:00

## Stage Details

1) Checkout
- `checkout scm`; captures GIT_COMMIT_SHA, GIT_BRANCH_NAME, SHORT_SHA

2) Prepare
- Derives BUILD_VERSION (or uses provided VERSION)
- Sets display name and image repository

3) Dependencies (parallel)
- Node: npm ci|install if package.json exists
- Maven: resolve dependencies
- .NET: restore if solution present

4) Build (parallel)
- Node: npm run build
- Maven: mvn package (skip tests here)
- .NET: dotnet build -c Release

5) Test & Lint (parallel)
- Node: npm test and npm run lint (if defined)
- Maven: mvn test with JUnit report publishing
- .NET: dotnet test with JUnit-style report publishing

6) Code Quality: SonarQube
- Maven sonar:sonar or standalone sonar-scanner
- Enforce Quality Gate via waitForQualityGate

7) Docker: Build & Push
- Build image ${DOCKER_REGISTRY}/${DOCKER_REPOSITORY}:${BUILD_VERSION}
- Push versioned and latest tags

8) Security Scan (parallel)
- Snyk dependency scan (Node/Maven autodetection)
- Trivy image scan (if installed)

9) Approval (non-dev)
- Manual input step governed by MANUAL_APPROVALS

10) Deploy
- Uses kubeconfig-<ENV> credential
- Prefers Helm with ./charts/${APP_NAME} and ci/deploy/values-${ENV}.yaml
- Fallback to kubectl set image + rollout status

11) Rollback (optional)
- Set ROLLBACK_TO_BUILD to a prior successful build number
- Copies deployment_record.json from that build and re-deploys prior image
- Uses Helm (preferred) or kubectl fallback

## Traceability

- deployment_record.json archived with:
  - issueKey, appName, env, buildNumber, buildVersion
  - git branch/commit
  - image name:tag
  - timestamp
- Build display name includes appName, version, env

## Usage Examples

- Build/Test without deployment
  - DEPLOY=false

- Deploy to dev
  - ENV=dev, DEPLOY=true

- Deploy to staging with approval
  - ENV=staging, MANUAL_APPROVALS=true (default)

- Deploy to prod with approval
  - ENV=prod, MANUAL_APPROVALS=true (default)

- Rollback to an earlier build
  - ROLLBACK_TO_BUILD=123 (no other action is taken; pipeline will execute the rollback stage)

## Validation and Linting

- Jenkinsfile validation:
  - Use the “Replay” or “Pipeline Syntax” tools in Jenkins, or the Pipeline Linter if installed
- Dry-run strategies:
  - DEPLOY=false to validate build/test/scan without env changes
  - RUN_SONAR=false and/or RUN_SECURITY_SCAN=false to isolate build/testing if needed
- Helm template lint (optional):
  - helm lint ./charts/${APP_NAME}
  - helm template ./charts/${APP_NAME} -f ci/deploy/values-dev.yaml

## Troubleshooting

- SonarQube not configured:
  - Ensure server name is “SonarQube” in Jenkins global config and scanners are available
- Docker push fails:
  - Ensure docker-registry credentials and DOCKER_REGISTRY/DOCKER_REPOSITORY are correct
- kubectl/helm not found:
  - Install on linux agent and ensure on PATH
- Trivy not found:
  - Install trivy or disable RUN_SECURITY_SCAN
- Snyk auth fails:
  - Provide snyk-token secret text credential
- Helm chart path missing:
  - Provide charts/${APP_NAME} folder; pipeline falls back to kubectl set image
- Missing kubeconfig credentials:
  - Ensure kubeconfig-dev/staging/prod secret files are configured

## Security & Secrets

- Secrets are injected at runtime via Jenkins credentials binding:
  - docker-registry (username/password)
  - snyk-token (secret text)
  - kubeconfig-<env> (file)
- Application secrets should be provisioned as Kubernetes Secrets (referenced by names in values-*.yaml)

## Notes

- Agents must be Linux nodes with Docker engine for build/push
- For PR verification, use Multibranch Pipeline + branch protection rules requiring:
  - Jenkins build success
  - SonarQube quality gate (if applicable)
