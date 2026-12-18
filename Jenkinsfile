pipeline {
    agent none

    parameters {
        string(
            name: 'DEV_WORKSPACE',
            defaultValue: '/var/www/ems',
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
        APP_GIT_URL = 'https://github.com/innochase/ems.git'
    }

    stages {

        // ==========================================
        // BUILD AND PUBLISH
        // ==========================================

        stage('Build and Publish') {
            agent {
                node {
                    label 'built-in'
                    customWorkspace '/opt/Platform_Work_Space/ems'
                }
            }

            stages {

                // ----------------------------------
                // SCM CHECKOUT
                // ----------------------------------

                stage('SCM Checkout') {
                    steps {
                        git branch: 'main',
                            credentialsId: 'github-credentials',
                            url: "${APP_GIT_URL}"

                        sh '''
                            set -eu

                            echo "===== EMS SCM CHECKOUT ====="

                            git branch --show-current
                            git log -1 --oneline

                            echo "===== ENV FILE CHECK ====="

                            test -f .env || {
                                echo "ERROR: EMS .env missing"
                                exit 1
                            }

                            echo "EMS .env exists"
                        '''
                    }
                }

                // ----------------------------------
                // DOCKER BUILD
                // ----------------------------------

                stage('Docker Build') {
                    steps {
                        sh '''
                            set -eu

                            echo "===== BUILDING EMS IMAGES ====="

                            docker compose --env-file .env build

                            echo "===== BUILT IMAGE LIST ====="

                            docker compose --env-file .env config --images
                        '''
                    }
                }

                // ----------------------------------
                // TRIVY SECURITY SCAN
                // ----------------------------------

                stage('Trivy Security Scan (Optional)') {
                    steps {
                        script {
                            try {
                                sh '''
                                    set -eu

                                    for IMAGE in \
                                        ems-api \
                                        ems-workers \
                                        ems-web
                                    do
                                        FULL_IMAGE="$ECR_REGISTRY/$ECR_REPO:$IMAGE-$IMAGE_VERSION"

                                        echo "===== SCANNING $FULL_IMAGE ====="

                                        docker run --rm \
                                            -v /var/run/docker.sock:/var/run/docker.sock \
                                            -v trivy-cache:/root/.cache/ \
                                            "$TRIVY_IMAGE" image \
                                            --severity HIGH,CRITICAL \
                                            --exit-code 1 \
                                            --no-progress \
                                            --format table \
                                            "$FULL_IMAGE"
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

                // ----------------------------------
                // PUSH TO ECR
                // ----------------------------------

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

                            echo "===== PUSHING EMS IMAGES ====="

                            for IMAGE in \
                                ems-api \
                                ems-workers \
                                ems-web
                            do
                                FULL_IMAGE="$ECR_REGISTRY/$ECR_REPO:$IMAGE-$IMAGE_VERSION"

                                echo "Pushing $FULL_IMAGE"

                                docker push "$FULL_IMAGE"
                            done

                            echo "===== ALL EMS IMAGES PUSHED ====="
                        '''
                    }
                }
            }
        }

        // ==========================================
        // DEPLOY TO DEVELOPMENT
        // ==========================================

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

                    echo "===== DEV SERVER AWS IDENTITY ====="

                    aws sts get-caller-identity

                    echo "===== ECR LOGIN ====="

                    aws ecr get-login-password \
                        --region "$AWS_DEFAULT_REGION" |
                        docker login \
                            --username AWS \
                            --password-stdin "$ECR_REGISTRY"

                    echo "===== DEPLOYING EMS ====="

                    cd "$DEV_WORKSPACE"

                    export ECR_REGISTRY
                    export ECR_REPO
                    export IMAGE_VERSION

                    echo "Deploying version: $IMAGE_VERSION"

                    docker compose config --images

                    docker compose pull

                    docker compose up -d --remove-orphans

                    echo "===== EMS CONTAINER STATUS ====="

                    docker compose ps
                '''
            }
        }
    }

    // ==========================================
    // PIPELINE RESULT
    // ==========================================

    post {
        success {
            echo "EMS pipeline successful: ${IMAGE_VERSION}"
        }

        failure {
            echo "EMS pipeline failed. Check the failed stage."
        }

        always {
            echo "EMS pipeline execution completed."
        }
    }
}
