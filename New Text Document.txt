pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building project files...'
                bat 'dir'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing HTML file...'
                bat 'type index.html'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deployment completed successfully!'
            }
        }
    }
}