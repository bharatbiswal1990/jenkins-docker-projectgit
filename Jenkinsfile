pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-docker-app'
        CONTAINER_NAME = 'jenkins-docker-app'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker run -d \
                      --name ${CONTAINER_NAME}-test \
                      ${IMAGE_NAME}:${BUILD_NUMBER}

                    sleep 5

                    docker ps | grep ${CONTAINER_NAME}-test

                    docker rm -f ${CONTAINER_NAME}-test
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      -p 8081:80 \
                      ${IMAGE_NAME}:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}
