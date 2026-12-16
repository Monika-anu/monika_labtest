
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                sh 'python3 --version'
                sh 'python3 app.py'
            }
        }

        stage('3. Build Docker Image') {
            steps {
                sh 'docker build -t abh-app:${BUILD_NUMBER} .'
            }
        }

        stage('4. Tag Docker Image') {
            steps {
                sh 'docker tag abh-app:${BUILD_NUMBER} localhost:5000/abh-app:${BUILD_NUMBER}'
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                sh 'docker push localhost:5000/abh-app:${BUILD_NUMBER}'
            }
        }
    }
}
