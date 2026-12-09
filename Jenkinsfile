
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:55000"
        IMAGE_NAME = "rishitha-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

          stage('2. python version check') {
            steps {
                sh 'python3 --version'
            }
        }
        
        stage('3. Application Build & Test') {
            steps {
                sh 'python3 app.py'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                sh """
                    docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} \
                    -t ${REGISTRY}/${IMAGE_NAME}:latest .
                """
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                sh "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                sh "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available in the registry."
        }
    }
}
