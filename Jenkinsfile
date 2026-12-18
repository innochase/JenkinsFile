
pipeline {
    agent none

    parameters {
        string(
            name: 'DEV_WORKSPACE',
            defaultValue: '/var/www/innotimesheet',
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
        IMAGE_VERSION = "dev.${env.BUILD_NUMBER}"
        TRIVY_IMAGE = 'aquasec/trivy:0.76.1'
        APP_GIT_URL = 'https://github.com/innochase/innotimesheet.git'
    }

    stages {
        stage('Build and Publish') {
            agent {
                node {
                    label 'built-in'
                    customWorkspace '/opt/Platform_Work_Space/innotimesheet'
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

                            echo "===== COMPOSE VALIDATION ====="
                            docker compose config --quiet

                            echo "===== COMPOSE IMAGES ====="
                            docker compose config --images
                        '''
                    }
                }

                stage('Docker Build') {
                    steps {
                        sh '''
                            set -eu

                            echo "===== BUILDING INNOTIMESHEET ====="

                            docker compose build api worker web

                            echo "===== VERIFYING BUILT ECR IMAGES ====="

                            for IMAGE in api worker web
                            do
                                docker image inspect \
                                  "$ECR_REGISTRY/$ECR_REPO:innotimesheet-$IMAGE-$IMAGE_VERSION"
                            done

                            echo "===== BUILD COMPLETE ====="
                        '''
                    }
                }

                stage('Trivy Security Scan (Optional)') {
                    steps {
                        script {
                            try {
                                sh '''
                                    set -eu

                                    for IMAGE in api worker web
                                    do
                                        echo "===== SCANNING INNOTIMESHEET $IMAGE ====="

                                        docker run --rm \
                                          -v /var/run/docker.sock:/var/run/docker.sock \
                                          -v trivy-cache:/root/.cache/ \
                                          "$TRIVY_IMAGE" image \
                                          --severity HIGH,CRITICAL \
                                          --exit-code 1 \
                                          --no-progress \
                                          --format table \
                                          "$ECR_REGISTRY/$ECR_REPO:innotimesheet-$IMAGE-$IMAGE_VERSION"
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

                            echo "===== AWS IDENTITY ====="
                            aws sts get-caller-identity

                            echo "===== ECR LOGIN ====="

                            aws ecr get-login-password \
                              --region "$AWS_DEFAULT_REGION" |
                              docker login \
                              --username AWS \
                              --password-stdin "$ECR_REGISTRY"

                            for IMAGE in api worker web
                            do
                                echo "===== PUSHING INNOTIMESHEET $IMAGE ====="

                                docker push \
                                  "$ECR_REGISTRY/$ECR_REPO:innotimesheet-$IMAGE-$IMAGE_VERSION"
                            done

                            echo "===== ECR PUSH COMPLETE ====="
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

                    

                    export ECR_REGISTRY="$ECR_REGISTRY"
                    export ECR_REPO="$ECR_REPO"
                    export IMAGE_VERSION="$IMAGE_VERSION"

                    echo "===== VALIDATING COMPOSE ====="

                    docker compose config --quiet
                    docker compose config --images

                    echo "===== PULLING INNOTIMESHEET IMAGES ====="

                    docker compose pull

                    echo "===== STARTING INNOTIMESHEET SERVICES ====="

                    docker compose up -d --remove-orphans

                    echo "===== DEPLOYMENT STATUS ====="

                    docker compose ps
                '''
            }
        }
    }

    post {
        success {
            echo "InnoTimesheet pipeline successful: ${IMAGE_VERSION}"
        }

        failure {
            echo "InnoTimesheet pipeline failed. Check the failed stage."
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}
