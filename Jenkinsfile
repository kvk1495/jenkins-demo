pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub'
                sh 'ls -l'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting application build'
                sh 'mkdir -p build'
                sh 'cp index.html build/'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'test -f build/index.html'
                echo 'Application test successful'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh 'cat build/index.html'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
