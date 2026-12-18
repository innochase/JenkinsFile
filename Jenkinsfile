pipeline {
    agent none

    parameters {
        string(
            name: 'DEV_WORKSPACE',
            defaultValue: '/var/www/InnoAts',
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
        APP_GIT_URL = 'https://github.com/innochase/innoats.git'
    }

    stages {

        // ==========================================
        // BUILD AND PUBLISH FROM BUILD SERVER
        // ==========================================

        stage('Build and Publish') {

            agent {
                node {
                    label 'built-in'
                    customWorkspace '/opt/Platform_Work_Space/InnoAts'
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

                            echo "===== SCM CHECKOUT ====="

                            git branch --show-current
                            git log -1 --oneline

                            echo "===== ENV FILE CHECK ====="

                            test -f .env || {
                                echo "ERROR: .env missing in build workspace"
                                exit 1
                            }

                            for key in \
                                ELASTIC_PASSWORD \
                                JWT_SECRET_KEY \
                                ALLOWED_HOSTS \
                                REDIS_PASSWORD
                            do
                                if grep -qE "^${key}=.+" .env; then
                                    echo "$key: present"
                                else
                                    echo "ERROR: $key missing or empty"
                                    exit 1
                                fi
                            done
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

                            echo "===== BUILDING INNOATS IMAGES ====="

                            docker compose --env-file .env build

                            echo "===== BUILD COMPLETED ====="

                            docker compose --env-file .env config --images
                        '''
                    }
                }

                // ----------------------------------
                // TRIVY SCAN
                // ----------------------------------

                stage('Trivy Security Scan (Optional)') {
                    steps {
                        script {
                            try {
                                sh '''
                                    set -eu

                                    for IMAGE in \
                                        inno-ats-backend \
                                        inno-ats-doc-converter \
                                        inno-ats-celery-worker \
                                        inno-ats-celery-portal \
                                        inno-ats-celery-beat \
                                        inno-ats-frontend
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

                            echo "===== PUSHING INNOATS IMAGES ====="

                            for IMAGE in \
                                inno-ats-backend \
                                inno-ats-doc-converter \
                                inno-ats-celery-worker \
                                inno-ats-celery-portal \
                                inno-ats-celery-beat \
                                inno-ats-frontend
                            do
                                FULL_IMAGE="$ECR_REGISTRY/$ECR_REPO:$IMAGE-$IMAGE_VERSION"

                                echo "Pushing $FULL_IMAGE"

                                docker push "$FULL_IMAGE"
                            done

                            echo "===== ALL IMAGES PUSHED ====="
                        '''
                    }
                }
            }
        }

        // ==========================================
        // DEPLOY TO DEVELOPMENT SERVER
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

                    echo "===== DEPLOYING INNOATS ====="

                    cd "$DEV_WORKSPACE"

                    export ECR_REGISTRY
                    export ECR_REPO
                    export IMAGE_VERSION

                    echo "Deploying image version: $IMAGE_VERSION"

                    docker compose config --images

                    docker compose pull

                    docker compose up -d --remove-orphans

                    echo "===== CONTAINER STATUS ====="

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
            echo "InnoAts pipeline successful: ${IMAGE_VERSION}"
        }

        failure {
            echo "InnoAts pipeline failed. Check the failed stage."
        }

        always {
            echo "InnoAts pipeline execution completed."
        }
    }
}
