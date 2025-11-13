pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo '🧱 Building the project...'
                // Example: compile or package code
                sh 'echo "Build step executed"'
            }
        }

        stage('Test') {
            steps {
                echo '🧪 Running tests...'
                // Example: run unit tests
                sh 'echo "Test step executed"'
            }
        }

        stage('Deploy') {
            steps {
                echo '🚀 Deploying application...'
                // Example: deploy to test or staging environment
                sh 'echo "Deploy step executed"'
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed. Please check the logs.'
        }
    }
}
