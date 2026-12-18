
pipeline {
    agent none

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        AWS_DEFAULT_REGION = 'us-east-1'
        ECR_REGISTRY = '464329421624.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPO = 'prod/innochase-app-us'

        BUILD_WORKSPACE = '/opt/Platform_Work_Space/Innocdp'
    }

    stages {

        stage('Checkout') {
            agent { label 'built-in' }

            steps {
                dir("${BUILD_WORKSPACE}") {
                    git branch: 'main',
                        credentialsId: 'github-credentials',
                        APP_GIT_URL: 'https://github.com/innochase/innocdp.git'

                    sh '''
                        set -eu

                        echo "===== SOURCE CHECK ====="
                        git rev-parse --short HEAD

                        echo "===== ENV FILE CHECK ====="
                        test -s .env || {
                            echo "ERROR: Build-server .env is missing"
                            exit 1
                        }

                        chmod 600 .env

                        echo "===== COMPOSE VALIDATION ====="
                        export IMAGE_VERSION="dev.${BUILD_NUMBER}"

                        docker compose --env-file .env config --quiet
                        docker compose --env-file .env config --images
                    '''
                }
            }
        }

        stage('Build Images') {
            agent { label 'built-in' }

            steps {
                dir("${BUILD_WORKSPACE}") {
                    sh '''
                        set -eu

                        export IMAGE_VERSION="dev.${BUILD_NUMBER}"

                        echo "===== IMAGE VERSION ====="
                        echo "$IMAGE_VERSION"

                        for service in api worker beat web; do
                            echo "===== BUILDING $service ====="
                            docker compose --env-file .env build "$service"
                        done

                        echo "===== VERIFY BUILT IMAGES ====="

                        for service in api worker beat web; do
                            image="${ECR_REGISTRY}/${ECR_REPO}:innocdp-${service}-${IMAGE_VERSION}"

                            docker image inspect "$image" >/dev/null || {
                                echo "ERROR: Image not found: $image"
                                exit 1
                            }

                            echo "Verified: $image"
                        done
                    '''
                }
            }
        }

        stage('Trivy Security Scan') {
            agent { label 'built-in' }

            steps {
                dir("${BUILD_WORKSPACE}") {
                    sh '''
                        set -eu

                        export IMAGE_VERSION="dev.${BUILD_NUMBER}"

                        for service in api worker beat web; do
                            image="${ECR_REGISTRY}/${ECR_REPO}:innocdp-${service}-${IMAGE_VERSION}"

                            echo "===== TRIVY SCAN: $service ====="

                            docker run --rm \
                                -v /var/run/docker.sock:/var/run/docker.sock \
                                aquasec/trivy:0.76.1 \
                                image \
                                --exit-code 0 \
                                --severity HIGH,CRITICAL \
                                "$image"
                        done

                        echo "===== SECURITY SCANS COMPLETED ====="
                    '''
                }
            }
        }

        stage('Push Images to ECR') {
            agent { label 'built-in' }

            steps {
                dir("${BUILD_WORKSPACE}") {
                    sh '''
                        set -eu

                        export IMAGE_VERSION="dev.${BUILD_NUMBER}"

                        echo "===== ECR LOGIN ====="

                        aws ecr get-login-password \
                            --region "$AWS_DEFAULT_REGION" |
                            docker login \
                                --username AWS \
                                --password-stdin "$ECR_REGISTRY"

                        for service in api worker beat web; do
                            image="${ECR_REGISTRY}/${ECR_REPO}:innocdp-${service}-${IMAGE_VERSION}"

                            echo "===== PUSHING $service ====="
                            docker push "$image"
                        done

                        echo "===== ECR PUSH COMPLETED ====="
                    '''
                }
            }
        }

        stage('Deploy to Marketing') {
            agent { label 'marketing' }

            steps {
                sh '''
                    set -eu

                    export IMAGE_VERSION="dev.${BUILD_NUMBER}"

                    echo "===== MARKETING NODE ====="
                    hostname

                    echo "===== APPLICATION DIRECTORY ====="
                    cd /var/www/cdp
                    pwd

                    test -s .env || {
                        echo "ERROR: Marketing .env is missing"
                        exit 1
                    }

                    test -f docker-compose.yml || {
                        echo "ERROR: docker-compose.yml is missing"
                        exit 1
                    }

                    echo "===== VALIDATE COMPOSE CONFIGURATION ====="

                    docker compose --env-file .env config --quiet
                    docker compose --env-file .env config --images

                    echo "===== ECR LOGIN ====="

                    aws ecr get-login-password \
                        --region "$AWS_DEFAULT_REGION" |
                        docker login \
                            --username AWS \
                            --password-stdin "$ECR_REGISTRY"

                    echo "===== PULL APPLICATION IMAGES ====="

                    docker compose --env-file .env pull \
                        api worker beat web

                    echo "===== START APPLICATION ====="

                    docker compose --env-file .env up -d \
                        api worker beat web

                    echo "===== CONTAINER STATUS ====="

                    docker compose --env-file .env ps

                    echo "===== DEPLOYMENT COMPLETED ====="
                '''
            }
        }
    }

    post {
        success {
            echo 'Innocdp build, scan, ECR push and Marketing deployment completed successfully.'
        }

        failure {
            echo 'Innocdp pipeline failed. Check the failed stage logs.'
        }

        always {
            echo 'Innocdp pipeline execution finished.'
        }
    }
}
