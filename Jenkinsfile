
pipeline {
    agent none

    parameters {
        string(
            name: 'DEV_WORKSPACE',
            defaultValue: '/var/www/rovien',
            description: 'Rovien deployment directory on the dev server'
        )

        booleanParam(
            name: 'DEPLOY_TO_DEV',
            defaultValue: true,
            description: 'Deploy images to the dev server'
        )
    }

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
        ECR_REGISTRY = '464329421624.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPO = 'prod/innochase-app-us'
    }

    stages {

        stage('Build and Push Rovien Images') {
            agent {
                node {
                    label 'built-in'
                    customWorkspace '/opt/Platform_Work_Space/rovien'
                }
            }

            stages {

                stage('Checkout') {
                    steps {
                        checkout([
                            $class: 'GitSCM',
                            branches: [[name: '*/main']],
                            userRemoteConfigs: [[
                                APP_GIT_URL: 'https://github.com/innochase/rovien.git',
                                credentialsId: 'github-credentials'
                            ]]
                        ])

                        sh '''
                            set -eu

                            echo "===== SOURCE CHECK ====="

                            git branch --show-current
                            git log -1 --oneline

                            test -f backend/Dockerfile
                            test -f frontend/Dockerfile
                            test -f deploy/docker-compose.yml
                        '''
                    }
                }

                stage('Validate Frontend Runtime Configuration') {
                    steps {
                        sh '''
                            set -eu

                            echo "===== CHECK RUNTIME CONFIG IMPLEMENTATION ====="

                            test -f frontend/src/app/runtime-config.json/route.ts
                            test -f frontend/src/utils/runtimeConfig.ts

                            echo "Frontend runtime configuration files found."
                        '''
                    }
                }

                stage('Build Backend and Frontend') {
                    steps {
                        script {
                            env.IMAGE_VERSION = "dev.${env.BUILD_NUMBER}"

                            env.BACKEND_IMAGE =
                                "${env.ECR_REGISTRY}/${env.ECR_REPO}:rovien-backend-${env.IMAGE_VERSION}"

                            env.FRONTEND_IMAGE =
                                "${env.ECR_REGISTRY}/${env.ECR_REPO}:rovien-frontend-${env.IMAGE_VERSION}"
                        }

                        sh '''
                            set -eu

                            echo "===== BUILD BACKEND ====="

                            docker build --provenance=false \
                              -t "$BACKEND_IMAGE" \
                              ./backend

                            echo "===== BUILD ENVIRONMENT-NEUTRAL FRONTEND ====="

                            docker build --provenance=false \
                              -t "$FRONTEND_IMAGE" \
                              ./frontend

                            echo "===== VERIFY BUILT IMAGES ====="

                            docker image inspect "$BACKEND_IMAGE" \
                              --format '{{.RepoTags}}'

                            docker image inspect "$FRONTEND_IMAGE" \
                              --format '{{.RepoTags}}'
                        '''
                    }
                }

                stage('Trivy Security Scan') {
                    steps {
                        script {
                            def images = [
                                env.BACKEND_IMAGE,
                                env.FRONTEND_IMAGE
                            ]

                            for (img in images) {
                                echo "Scanning ${img}"

                                int scanStatus = sh(
                                    returnStatus: true,
                                    script: """
                                        docker run --rm \
                                          -v /var/run/docker.sock:/var/run/docker.sock \
                                          aquasec/trivy:0.76.1 \
                                          image \
                                          --severity HIGH,CRITICAL \
                                          --exit-code 1 \
                                          ${img}
                                    """
                                )

                                if (scanStatus != 0) {
                                    echo "WARNING: Trivy reported findings or scan errors for ${img}. Continuing deployment."
                                }
                            }
                        }
                    }
                }

                stage('Push Images to ECR') {
                    steps {
                        sh '''
                            set -eu

                            echo "===== ECR LOGIN ====="

                            aws ecr get-login-password \
                              --region "$AWS_DEFAULT_REGION" |
                              docker login \
                                --username AWS \
                                --password-stdin "$ECR_REGISTRY"

                            echo "===== PUSH BACKEND ====="

                            docker push "$BACKEND_IMAGE"

                            echo "===== PUSH FRONTEND ====="

                            docker push "$FRONTEND_IMAGE"

                            echo "===== PUSH COMPLETE ====="
                        '''
                    }
                }
            }
        }

        stage('Deploy to Development') {
            when {
                expression {
                    return params.DEPLOY_TO_DEV
                }
            }

            agent {
                node {
                    label 'dev'
                }
            }

            steps {
                script {
                    env.IMAGE_VERSION = "dev.${env.BUILD_NUMBER}"

                    env.BACKEND_IMAGE =
                        "${env.ECR_REGISTRY}/${env.ECR_REPO}:rovien-backend-${env.IMAGE_VERSION}"

                    env.FRONTEND_IMAGE =
                        "${env.ECR_REGISTRY}/${env.ECR_REPO}:rovien-frontend-${env.IMAGE_VERSION}"
                }

                sh '''
                    set -eu

                    cd "$DEV_WORKSPACE"

                    COMPOSE_FILE="$DEV_WORKSPACE/deploy/docker-compose.yml"
                    ENV_FILE="$DEV_WORKSPACE/deploy/rovien.env"

                    echo "===== VALIDATE DEV DEPLOYMENT FILES ====="

                    test -f "$COMPOSE_FILE"
                    test -f "$ENV_FILE"

                    docker compose version

                    echo "===== ECR LOGIN ON DEV SERVER ====="

                    aws ecr get-login-password \
                      --region "$AWS_DEFAULT_REGION" |
                      docker login \
                        --username AWS \
                        --password-stdin "$ECR_REGISTRY"

                    echo "===== UPDATE IMAGE REFERENCES ONLY ====="

                    python3 - "$ENV_FILE" "$BACKEND_IMAGE" "$FRONTEND_IMAGE" <<'PY'
import sys
from pathlib import Path

env_file = Path(sys.argv[1])

updates = {
    "BACKEND_IMAGE": sys.argv[2],
    "FRONTEND_IMAGE": sys.argv[3],
}

lines = env_file.read_text().splitlines()
found = set()
result = []

for line in lines:
    stripped = line.strip()

    if not stripped or stripped.startswith("#") or "=" not in line:
        result.append(line)
        continue

    key = line.split("=", 1)[0].strip()

    if key in updates:
        if key not in found:
            result.append(f"{key}={updates[key]}")
            found.add(key)
    else:
        result.append(line)

for key, value in updates.items():
    if key not in found:
        result.append(f"{key}={value}")

env_file.write_text("\\n".join(result) + "\\n")
PY

                    echo "===== VALIDATE COMPOSE CONFIGURATION ====="

                    docker compose \
                      -f "$COMPOSE_FILE" \
                      --env-file "$ENV_FILE" \
                      config --quiet

                    echo "===== PULL NEW IMAGES ====="

                    docker compose \
                      -f "$COMPOSE_FILE" \
                      --env-file "$ENV_FILE" \
                      pull backend frontend

                    echo "===== DEPLOY ROVIEN ====="

                    docker compose \
                      -f "$COMPOSE_FILE" \
                      --env-file "$ENV_FILE" \
                      up -d

                    echo "===== CONTAINER STATUS ====="

                    docker compose \
                      -f "$COMPOSE_FILE" \
                      --env-file "$ENV_FILE" \
                      ps

                    
                    echo "===== ROVIEN DEPLOYMENT SUCCESSFUL ====="
                '''
            }
        }
    }

    post {
        success {
            echo 'Rovien pipeline completed successfully.'
        }

        failure {
            echo 'Rovien pipeline failed. Check the failed stage and deployment logs.'
        }

        always {
            echo 'Rovien CI/CD pipeline finished.'
        }
    }
}
