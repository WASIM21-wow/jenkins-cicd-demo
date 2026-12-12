pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t my-web-app:latest .'
            }
        }
        stage('Test') {
            steps {
                echo 'Verifying Docker image exists...'
                sh 'docker images | grep my-web-app'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying container on port 8085...'
                sh 'docker stop web-app-container || true'
                sh 'docker rm web-app-container || true'
                sh 'docker run -d --name web-app-container -p 8085:80 my-web-app:latest'
            }
        }
    }
}
