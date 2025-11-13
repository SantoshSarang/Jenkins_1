pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building...'
                bat 'echo Build step executed'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing...'
                bat 'echo Test step executed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying...'
                bat 'echo Deploy step executed'
            }
        }
    }
}
