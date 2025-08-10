pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ajay-agrawal1/docker-cicd-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t docker-cicd-demo .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run -d -p 4000:4000 --name docker-cicd-demo-container docker-cicd-demo'
            }
        }
    }
}

