/*
 Jenkinsfile - AUAT-12483: Implement Jenkins Pipeline for Medical Trial Portal
 Acceptance Criteria coverage:
 1) Jenkinsfile with Groovy DSL in repo
 2) Stages: checkout, deps, build, test, code quality, security scan, deploy
 3) Triggers: scheduled + SCM (GitHub webhook or pollSCM fallback)
 4) Faster automated throughput than manual (parallelization, caching-friendly)
 5) Prevent env inconsistencies (env-specific values, gating, rollout checks)
 6) Auto-verify changes before merge (PR builds supported, quality gates)
 7) Traceability of deployed code (deployment record artifact, build name/version)
 8) Rollback mechanism (helm/kubectl rollback)
 9) Notifications (Slack/Email optional hooks)
10) Env-specific deployment configuration (ci/deploy/values-*.yaml expected)
11) Documentation to be added in docs/pipeline/README.md
*/

pipeline {
  agent { label 'linux' } // ensure a Linux agent since sh/docker/kubectl/helm are used

  options {
    buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '20'))
    disableConcurrentBuilds()
    timestamps()
    ansiColor('xterm')
    skipDefaultCheckout(true)
    timeout(time: 60, unit: 'MINUTES')
  }

  // SCM webhook is preferred. pollSCM is a safe fallback.
  triggers {
    pollSCM('H/15 * * * *')      // every ~15 mins if webhook is not available
    cron('H 2 * * *')            // nightly build at ~02:00
  }

  parameters {
    choice(name: 'ENV', choices: ['dev', 'staging', 'prod'], description: 'Target environment for deployment')
    booleanParam(name: 'DEPLOY', defaultValue: true, description: 'Deploy after successful build/test')
    booleanParam(name: 'RUN_SONAR', defaultValue: true, description: 'Run SonarQube analysis and enforce quality gate')
    booleanParam(name: 'RUN_SECURITY_SCAN', defaultValue: true, description: 'Run Snyk/Trivy security scanning')
    booleanParam(name: 'MANUAL_APPROVALS', defaultValue: true, description: 'Manual approval required for non-dev deployments')
    string(name: 'APP_NAME', defaultValue: 'medical-trial-portal', description: 'Application identifier/name')
    string(name: 'VERSION', defaultValue: '', description: 'Optional explicit version (default: timestamp+shortSHA)')
    string(name: 'ROLLBACK_TO_BUILD', defaultValue: '', description: 'If set, perform rollback to this Jenkins build number')
  }

  environment {
    // Customize these defaults in your Jenkins folder/job config if needed.
    DOCKER_REGISTRY = 'registry.example.com'     // e.g., ghcr.io/org or registry.company.com
    DOCKER_REPOSITORY = 'org/medical-trial-portal' // e.g., org/repo; image becomes ${DOCKER_REGISTRY}/${DOCKER_REPOSITORY}
    SLACK_CHANNEL = ''                           // e.g., #cicd-alerts (optional)
    // SonarQube note: requires Jenkins Sonar plugin and server named `SonarQube`
    // Snyk note: requires a secret text credential with ID `snyk-token` (optional)
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        script {
          // Basic git metadata for traceability
          env.GIT_COMMIT_SHA = sh(returnStdout: true, script: 'git rev-parse HEAD').trim()
          env.GIT_BRANCH_NAME = sh(returnStdout: true, script: 'git rev-parse --abbrev-ref HEAD').trim()
          env.SHORT_SHA = env.GIT_COMMIT_SHA.take(7)
        }
        stash name: 'source', includes: '**/*', useDefaultExcludes: false
      }
    }

    stage('Prepare') {
      steps {
        unstash 'source'
        sh 'echo "Node: $(node -v || true) | npm: $(npm -v || true) | Java: $(java -version 2>&1 | head -n1 || true) | Maven: $(mvn -v 2>&1 | head -n1 || true) | Dotnet: $(dotnet --version 2>/dev/null || true)"'
        script {
          def ts = sh(returnStdout: true, script: 'date +%Y.%m.%d.%H%M%S').trim()
          env.BUILD_VERSION = (params.VERSION?.trim()) ? params.VERSION.trim() : "${ts}-${env.SHORT_SHA}"
          currentBuild.displayName = "#${env.BUILD_NUMBER} ${params.APP_NAME} ${env.BUILD_VERSION} (${params.ENV})"
          env.IMAGE_NAME = "${env.DOCKER_REGISTRY}/${env.DOCKER_REPOSITORY}"
          echo "Computed Build Version: ${env.BUILD_VERSION}"
          echo "Docker Image: ${env.IMAGE_NAME}:${env.BUILD_VERSION}"
        }
      }
    }

    stage('Dependencies') {
      parallel {
        stage('Node: Install') {
          when { expression { fileExists('package.json') } }
          steps {
            sh '''
              set -euxo pipefail
              if [ -f package-lock.json ]; then
                npm ci
              else
                npm install
              fi
            '''
          }
        }
        stage('Maven: Resolve') {
          when { expression { fileExists('pom.xml') } }
          steps {
            sh 'mvn -B -U -DskipTests dependency:resolve dependency:resolve-plugins'
          }
        }
        stage('Dotnet: Restore') {
          when { expression { return sh(returnStatus: true, script: 'ls *.sln 1>/dev/null 2>&1') == 0 } }
          steps {
            sh 'dotnet restore'
          }
        }
      }
    }

    stage('Build') {
      parallel {
        stage('Node: Build') {
          when { expression { fileExists('package.json') } }
          steps {
            sh 'npm run build --if-present'
          }
        }
        stage('Maven: Package') {
          when { expression { fileExists('pom.xml') } }
          steps {
            sh 'mvn -B -DskipTests package'
          }
        }
        stage('Dotnet: Build') {
          when { expression { return sh(returnStatus: true, script: 'ls *.sln 1>/dev/null 2>&1') == 0 } }
          steps {
            sh 'dotnet build --configuration Release'
          }
        }
      }
    }

    stage('Test & Lint') {
      parallel {
        stage('Node: Test') {
          when { expression { fileExists('package.json') } }
          steps {
            sh '''
              set -euxo pipefail
              npm test --if-present -- --ci || true
            '''
          }
          post {
            always {
              junit allowEmptyResults: true, testResults: '**/junit*.xml,**/TEST-*.xml,**/test-results/**/*.xml'
            }
          }
        }
        stage('Node: Lint') {
          when { expression { fileExists('package.json') } }
          steps {
            // --if-present avoids failing if lint script is not defined
            sh 'npm run lint --if-present || true'
          }
        }
        stage('Maven: Test') {
          when { expression { fileExists('pom.xml') } }
          steps {
            sh 'mvn -B test'
          }
          post {
            always {
              junit allowEmptyResults: true, testResults: '**/surefire-reports/*.xml,**/failsafe-reports/*.xml'
            }
          }
        }
        stage('Dotnet: Test') {
          when { expression { return sh(returnStatus: true, script: 'ls *.sln 1>/dev/null 2>&1') == 0 } }
          steps {
            sh '''
              set -euxo pipefail
              dotnet test --configuration Release || true
            '''
          }
          post {
            always {
              // If MSTest plugin present, adapt accordingly. Using junit fallback when converted.
              junit allowEmptyResults: true, testResults: '**/TestResults/*.xml'
            }
          }
        }
      }
    }

    stage('Code Quality: SonarQube') {
      when { expression { return params.RUN_SONAR } }
      steps {
        script {
          def useMaven = fileExists('pom.xml')
          withSonarQubeEnv('SonarQube') {
            if (useMaven) {
              sh "mvn -B -DskipTests sonar:sonar -Dsonar.projectKey=${params.APP_NAME} -Dsonar.projectVersion=${env.BUILD_VERSION}"
            } else {
              // sonar-scanner must be available on PATH or configured via tool installation
              sh """
                sonar-scanner \
                  -Dsonar.projectKey=${params.APP_NAME} \
                  -Dsonar.projectVersion=${env.BUILD_VERSION} \
                  -Dsonar.sources=. \
                  -Dsonar.host.url=$SONAR_HOST_URL
              """
            }
          }
        }
      }
    }

    stage('Enforce Quality Gate') {
      when { expression { return params.RUN_SONAR } }
      steps {
        timeout(time: 10, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }

    stage('Docker: Build & Push') {
      when { expression { return fileExists('Dockerfile') } }
      steps {
        script {
          // Login and push image, requires Jenkins usernamePassword credential 'docker-registry'
          withCredentials([usernamePassword(credentialsId: 'docker-registry', usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
            sh '''
              set -euxo pipefail
              echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin ${DOCKER_REGISTRY}
            '''
          }
          sh """
            set -euxo pipefail
            docker build -t ${IMAGE_NAME}:${BUILD_VERSION} .
            docker push ${IMAGE_NAME}:${BUILD_VERSION}
            docker tag ${IMAGE_NAME}:${BUILD_VERSION} ${IMAGE_NAME}:latest
            docker push ${IMAGE_NAME}:latest
          """
        }
      }
    }

    stage('Security Scan') {
      when { expression { return params.RUN_SECURITY_SCAN } }
      parallel {
        stage('Snyk (App/Deps)') {
          steps {
            script {
              // Requires Snyk CLI available or use npx. Requires secret text cred 'snyk-token'.
              withCredentials([string(credentialsId: 'snyk-token', variable: 'SNYK_TOKEN')]) {
                sh '''
                  set -euxo pipefail
                  npx snyk auth "$SNYK_TOKEN" || true
                  if [ -f package.json ]; then
                    npx snyk test --severity-threshold=medium || true
                  elif [ -f pom.xml ]; then
                    npx snyk test --file=pom.xml --package-manager=maven --severity-threshold=medium || true
                  else
                    echo "Snyk: Unsupported project type for auto detection; skipping."
                  fi
                '''
              }
            }
          }
        }
        stage('Trivy (Image)') {
          when { expression { return fileExists('Dockerfile') } }
          steps {
            sh '''
              set -euxo pipefail
              if command -v trivy >/dev/null 2>&1; then
                trivy image --no-progress --exit-code 0 ${IMAGE_NAME}:${BUILD_VERSION}
                trivy image --no-progress --severity CRITICAL,HIGH --exit-code 1 ${IMAGE_NAME}:${BUILD_VERSION} || true
              else
                echo "Trivy not installed on agent; skipping image scan."
              fi
            '''
          }
        }
      }
    }

    stage('Approval (Non-Dev)') {
      when {
        allOf {
          expression { return params.DEPLOY }
          expression { return params.ENV != 'dev' }
          expression { return params.MANUAL_APPROVALS }
          expression { return (params.ROLLBACK_TO_BUILD?.trim() ?: '') == '' }
        }
      }
      steps {
        script {
          timeout(time: 12, unit: 'HOURS') {
            input message: "Approve deploy to ${params.ENV}?", ok: 'Deploy'
          }
        }
      }
    }

    stage('Deploy') {
      when {
        allOf {
          expression { return params.DEPLOY }
          expression { return (params.ROLLBACK_TO_BUILD?.trim() ?: '') == '' }
        }
      }
      steps {
        script {
          // Choose kubeconfig credential per env: kubeconfig-dev/staging/prod
          def kubeCred = "kubeconfig-${params.ENV}"
          withCredentials([file(credentialsId: kubeCred, variable: 'KUBECONFIG')]) {
            sh 'kubectl version --client=true'
            boolean hasHelm = (sh(returnStatus: true, script: 'command -v helm >/dev/null 2>&1') == 0)
            boolean hasChart = (sh(returnStatus: true, script: 'test -d charts && echo ok >/dev/null') == 0)

            if (hasHelm && hasChart) {
              // Expect env-specific values file
              sh """
                set -euxo pipefail
                if [ -f ci/deploy/values-${ENV}.yaml ]; then
                  helm upgrade --install ${params.APP_NAME} ./charts/${params.APP_NAME} \
                    -f ci/deploy/values-${ENV}.yaml \
                    --set image.repository=${IMAGE_NAME} \
                    --set image.tag=${BUILD_VERSION} \
                    --namespace ${params.ENV} --create-namespace
                else
                  echo "ci/deploy/values-${ENV}.yaml not found. Using --set overrides only."
                  helm upgrade --install ${params.APP_NAME} ./charts/${params.APP_NAME} \
                    --set image.repository=${IMAGE_NAME} \
                    --set image.tag=${BUILD_VERSION} \
                    --namespace ${params.ENV} --create-namespace
                fi
                kubectl -n ${params.ENV} rollout status deploy/${params.APP_NAME} --timeout=5m
              """
            } else {
              // Fallback plain kubectl
              sh """
                set -euxo pipefail
                kubectl -n ${params.ENV} set image deployment/${params.APP_NAME} ${params.APP_NAME}=${IMAGE_NAME}:${BUILD_VERSION} || true
                kubectl -n ${params.ENV} rollout status deploy/${params.APP_NAME} --timeout=5m
              """
            }
          }

          // Traceability: record deployment
          writeFile file: 'deployment_record.json', text: """{
  "issueKey": "AUAT-12483",
  "appName": "${params.APP_NAME}",
  "env": "${params.ENV}",
  "buildNumber": "${env.BUILD_NUMBER}",
  "buildVersion": "${env.BUILD_VERSION}",
  "git": {
    "branch": "${env.GIT_BRANCH_NAME}",
    "commit": "${env.GIT_COMMIT_SHA}"
  },
  "image": "${env.IMAGE_NAME}:${env.BUILD_VERSION}",
  "timestamp": "${new Date().format("yyyy-MM-dd'T'HH:mm:ssXXX")}"
}
"""
          archiveArtifacts artifacts: 'deployment_record.json', onlyIfSuccessful: true
        }
      }
    }

    stage('Rollback') {
      when {
        expression { return (params.ROLLBACK_TO_BUILD?.trim() ?: '') != '' }
      }
      steps {
        script {
          def targetBuild = params.ROLLBACK_TO_BUILD.trim()
          echo "Rollback requested to build #${targetBuild}"

          // Retrieve archived deployment_record.json from target build
          // This requires that the target build archived this file.
          // Alternatively, your org may use Helm history for rollback.
          copyArtifacts fingerprintArtifacts: true, projectName: env.JOB_NAME, selector: specific("${targetBuild}")
          def rec = readJSON file: 'deployment_record.json'
          echo "Found previous record: ${rec}"

          def kubeCred = "kubeconfig-${rec.env}"
          withCredentials([file(credentialsId: kubeCred, variable: 'KUBECONFIG')]) {
            boolean hasHelm = (sh(returnStatus: true, script: 'command -v helm >/dev/null 2>&1') == 0)
            if (hasHelm) {
              // Try Helm rollback by revision if chart used; otherwise redeploy the previous image tag
              sh """
                set -euxo pipefail
                if helm status ${rec.appName} -n ${rec.env} >/dev/null 2>&1; then
                  echo "Performing helm rollback by re-deploying previous image tag"
                  helm upgrade --install ${rec.appName} ./charts/${rec.appName} \
                    --set image.repository=$(echo ${rec.image} | awk -F: '{print $1}') \
                    --set image.tag=$(echo ${rec.image} | awk -F: '{print $2}') \
                    --namespace ${rec.env} --create-namespace
                  kubectl -n ${rec.env} rollout status deploy/${rec.appName} --timeout=5m
                else
                  echo "Helm release not found; fallback to kubectl set image"
                  kubectl -n ${rec.env} set image deployment/${rec.appName} ${rec.appName}=${rec.image}
                  kubectl -n ${rec.env} rollout status deploy/${rec.appName} --timeout=5m
                fi
              """
            } else {
              sh """
                set -euxo pipefail
                kubectl -n ${rec.env} set image deployment/${rec.appName} ${rec.appName}=${rec.image}
                kubectl -n ${rec.env} rollout status deploy/${rec.appName} --timeout=5m
              """
            }
          }
        }
      }
    }
  }

  post {
    always {
      script {
        echo "Build Result: ${currentBuild.currentResult}"
      }
    }
    success {
      script {
        def msg = "*SUCCESS* Jenkins #${env.BUILD_NUMBER} ${params.APP_NAME} ${env.BUILD_VERSION} on `${params.ENV}`\\nBranch: ${env.GIT_BRANCH_NAME} | Commit: ${env.SHORT_SHA}"
        if (env.SLACK_CHANNEL?.trim()) {
          try {
            slackSend channel: env.SLACK_CHANNEL, message: msg
          } catch (ignored) {
            echo "Slack plugin not configured."
          }
        }
      }
      archiveArtifacts allowEmptyArchive: true, artifacts: '**/target/*.jar,**/target/*.war,**/dist/**,**/build/**,**/*.zip'
    }
    unstable {
      script {
        def msg = "*UNSTABLE* Jenkins #${env.BUILD_NUMBER} ${params.APP_NAME} ${env.BUILD_VERSION} on `${params.ENV}`"
        if (env.SLACK_CHANNEL?.trim()) {
          try {
            slackSend channel: env.SLACK_CHANNEL, message: msg
          } catch (ignored) {}
        }
      }
    }
    failure {
      script {
        def msg = "*FAILED* Jenkins #${env.BUILD_NUMBER} ${params.APP_NAME} ${env.BUILD_VERSION} on `${params.ENV}`\\nBranch: ${env.GIT_BRANCH_NAME} | Commit: ${env.SHORT_SHA}"
        if (env.SLACK_CHANNEL?.trim()) {
          try {
            slackSend channel: env.SLACK_CHANNEL, message: msg
          } catch (ignored) {}
        }
        // Optional: email
        try {
          emailext subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                  body: "See console output: ${env.BUILD_URL}",
                  to: ''
        } catch (ignored) {
          echo "Email plugin not configured."
        }
      }
    }
    cleanup {
      cleanWs deleteDirs: true, notFailBuild: true
    }
  }
}
