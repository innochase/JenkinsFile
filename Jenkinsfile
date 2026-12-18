
pipeline {
    agent none

    parameters {
        string(
            name: 'DEV_WORKSPACE',
            defaultValue: '/var/www/vms',
            description: 'Development server Compose directory'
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
        IMAGE_VERSION = "dev.${BUILD_NUMBER}"
        TRIVY_IMAGE = 'aquasec/trivy:0.76.1'
        APP_GIT_URL = 'https://github.com/innochase/vms.git'
    }

    stages {

        stage('Build and Publish') {
            agent {
                node {
                    label 'built-in'
                    customWorkspace '/opt/Platform_Work_Space/vms'
                }
            }

            stages {

                stage('SCM Checkout') {
                    steps {
                        git branch: 'main',
                            credentialsId: 'github-credentials',
                            url: "${APP_GIT_URL}"

                        sh '''
                            set -eu

                            echo "===== SCM CHECKOUT ====="
                            git branch --show-current
                            git log -1 --oneline

                            test -f docker-compose.yml
                        '''
                    }
                }

                stage('Validate and Build Images') {
                    steps {
                        sh '''
                            set -eu

                            export ECR_REGISTRY
                            export ECR_REPO
                            export IMAGE_VERSION

                            echo "===== COMPOSE IMAGE REFERENCES ====="

                            docker compose config --images

                            echo "===== BUILD API ====="
                            docker compose build api

                            echo "===== BUILD WORKER ====="
                            docker compose build worker

                            echo "===== BUILD WEB ====="
                            docker compose build web

                            echo "===== VERIFY BUILT IMAGES ====="

                            docker image inspect \
                              "$ECR_REGISTRY/$ECR_REPO:vms-api-$IMAGE_VERSION"

                            docker image inspect \
                              "$ECR_REGISTRY/$ECR_REPO:vms-worker-$IMAGE_VERSION"

                            docker image inspect \
                              "$ECR_REGISTRY/$ECR_REPO:vms-web-$IMAGE_VERSION"
                        '''
                    }
                }

                stage('Trivy Security Scan (Optional)') {
                    steps {
                        script {
                            def images = [
                                "${env.ECR_REGISTRY}/${env.ECR_REPO}:vms-api-${env.IMAGE_VERSION}",
                                "${env.ECR_REGISTRY}/${env.ECR_REPO}:vms-worker-${env.IMAGE_VERSION}",
                                "${env.ECR_REGISTRY}/${env.ECR_REPO}:vms-web-${env.IMAGE_VERSION}"
                            ]

                            for (img in images) {
                                try {
                                    sh """
                                        docker run --rm \
                                          -v /var/run/docker.sock:/var/run/docker.sock \
                                          -v trivy-cache:/root/.cache/ \
                                          "${env.TRIVY_IMAGE}" image \
                                          --severity HIGH,CRITICAL \
                                          --exit-code 1 \
                                          --no-progress \
                                          --format table \
                                          "${img}"
                                    """
                                } catch (Exception e) {
                                    echo "WARNING: Trivy scan failed or vulnerabilities detected for ${img}."
                                    echo "Continuing because Trivy is optional."
                                }
                            }
                        }
                    }
                }

                stage('Push Images to ECR') {
                    steps {
                        sh '''
                            set -eu

                            echo "===== AWS IDENTITY ====="
                            aws sts get-caller-identity

                            echo "===== ECR LOGIN ====="

                            aws ecr get-login-password \
                              --region "$AWS_DEFAULT_REGION" |
                              docker login \
                                --username AWS \
                                --password-stdin "$ECR_REGISTRY"

                            echo "===== PUSH API ====="

                            docker push \
                              "$ECR_REGISTRY/$ECR_REPO:vms-api-$IMAGE_VERSION"

                            echo "===== PUSH WORKER ====="

                            docker push \
                              "$ECR_REGISTRY/$ECR_REPO:vms-worker-$IMAGE_VERSION"

                            echo "===== PUSH WEB ====="

                            docker push \
                              "$ECR_REGISTRY/$ECR_REPO:vms-web-$IMAGE_VERSION"

                            echo "===== ALL VMS IMAGES PUSHED ====="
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

                    echo "===== AWS IDENTITY ====="
                    aws sts get-caller-identity

                    echo "===== ECR LOGIN ====="

                    aws ecr get-login-password \
                      --region "$AWS_DEFAULT_REGION" |
                      docker login \
                        --username AWS \
                        --password-stdin "$ECR_REGISTRY"

                    cd "$DEV_WORKSPACE"

                    test -f docker-compose.yml
                    test -f .env

                    export ECR_REGISTRY
                    export ECR_REPO
                    export IMAGE_VERSION

                    echo "===== DEPLOY VERSION ====="
                    echo "$IMAGE_VERSION"

                    echo "===== VALIDATE COMPOSE ====="

                    docker compose --env-file .env config --quiet

                    echo "===== RESOLVED IMAGES ====="

                    docker compose --env-file .env config --images

                    echo "===== PULL APPLICATION IMAGES ====="

                    docker compose --env-file .env pull api worker web

                    echo "===== DEPLOY APPLICATION ====="

                    docker compose --env-file .env up -d --remove-orphans

                    echo "===== CONTAINER STATUS ====="

                    docker compose --env-file .env ps

                    echo "===== VMS DEPLOYMENT COMPLETED ====="
                '''
            }
        }
    }

    post {
        success {
            echo "VMS pipeline successful: ${IMAGE_VERSION}"
        }

        failure {
            echo "VMS pipeline failed. Check the failed stage."
        }

        always {
            echo "VMS pipeline execution completed."
        }
    }
}
