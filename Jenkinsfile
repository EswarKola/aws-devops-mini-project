pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading GitHub project'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'test -f index.html'
                sh 'test -f style.css'
                sh 'test -f Dockerfile'
                echo 'All website files verified'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t aws-devops-website:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker rm -f devops-website || true

                docker run -d \
                --name devops-website \
                --restart unless-stopped \
                -p 8081:80 \
                aws-devops-website:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost:8081/'
                echo 'Website deployment successful'
            }
        }

    }

}
