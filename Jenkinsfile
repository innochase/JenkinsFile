
pipeline {
    agent none

    parameters {
        string(
            name: 'DEV_WORKSPACE',
            defaultValue: '/var/www/Aira',
            description: 'Aira development server Compose directory'
        )

        booleanParam(
            name: 'DEPLOY_TO_DEV',
            defaultValue: true,
            description: 'Deploy to development server'
        )
    }

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
        ECR_REGISTRY = '464329421624.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPO = 'prod/innochase-app-us'
        IMAGE_VERSION = "dev.${env.BUILD_NUMBER}"
        TRIVY_IMAGE = 'aquasec/trivy:0.76.1'
        APP_GIT_URL = 'https://github.com/innochase/aira.git'
    }

    stages {
        stage('Build and Publish') {
            agent {
                node {
                    label 'built-in'
                    customWorkspace '/opt/Platform_Work_Space/Aira'
                }
            }

            stages {
                stage('SCM Checkout') {
                    steps {
                        deleteDir()

                        git branch: 'main',
                            credentialsId: 'github-credentials',
                            url: "${APP_GIT_URL}"

                        sh '''
                            set -eu
                            echo "===== SCM CHECKOUT ====="
                            git branch --show-current
                            git log -1 --oneline
                        '''
                    }
                }

                stage('Docker Build') {
                    steps {
                        sh '''
                            set -eu

                            echo "Building Aira images..."

                            docker compose build

                            echo "===== BUILT IMAGES ====="
                            docker images "$ECR_REGISTRY/$ECR_REPO" \
                                --format '{{.Repository}}:{{.Tag}}'
                        '''
                    }
                }

                stage('Trivy Security Scan') {
                    steps {
                        script {
                            try {
                                sh '''
                                    set -eu

                                    for IMAGE in \
                                        aira-api \
                                        aira-langgraph \
                                        aira-rovien-api \
                                        aira-rovien-web
                                    do
                                        docker run --rm \
                                            -v /var/run/docker.sock:/var/run/docker.sock \
                                            -v trivy-cache:/root/.cache/ \
                                            "$TRIVY_IMAGE" image \
                                            --severity HIGH,CRITICAL \
                                            --exit-code 1 \
                                            --no-progress \
                                            --format table \
                                            "$ECR_REGISTRY/$ECR_REPO:$IMAGE-$IMAGE_VERSION"
                                    done
                                '''
                            } catch (Exception e) {
                                echo "WARNING: Trivy scan failed or vulnerabilities detected."
                                echo "Continuing because Trivy is optional."
                                echo "Details: ${e.getMessage()}"
                            }
                        }
                    }
                }

                stage('Push Images to ECR') {
                    steps {
                        sh '''
                            set -eu

                            aws sts get-caller-identity

                            aws ecr get-login-password \
                                --region "$AWS_DEFAULT_REGION" |
                                docker login \
                                --username AWS \
                                --password-stdin "$ECR_REGISTRY"

                            for IMAGE in \
                                aira-api \
                                aira-langgraph \
                                aira-rovien-api \
                                aira-rovien-web
                            do
                                docker push \
                                    "$ECR_REGISTRY/$ECR_REPO:$IMAGE-$IMAGE_VERSION"
                            done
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
                label 'dev'
            }

            steps {
                sh '''
                    set -eu

                    aws sts get-caller-identity

                    aws ecr get-login-password \
                        --region "$AWS_DEFAULT_REGION" |
                        docker login \
                        --username AWS \
                        --password-stdin "$ECR_REGISTRY"

                    cd "$DEV_WORKSPACE"

                    export ECR_REGISTRY
                    export ECR_REPO
                    export IMAGE_VERSION

                    echo "Deploying Aira version: $IMAGE_VERSION"

                    docker compose config --images
                    docker compose pull
                    docker compose up -d --remove-orphans
                    docker compose ps
                '''
            }
        }
    }

    post {
        success {
            echo "Aira pipeline successful: ${IMAGE_VERSION}"
        }

        failure {
            echo "Aira pipeline failed. Check the failed stage."
        }

        always {
            echo "Aira pipeline execution completed."
        }
    }
}
