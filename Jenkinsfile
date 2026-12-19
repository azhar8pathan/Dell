pipeline {
    agent any
    environment {
        APP_NAME = 'my-web-app'
        // Pulls secret text/credentials configured in Jenkins
        API_KEY  = credentials('IntegrateAzhar')
    }
stages {
        stage('Build') {
            steps {
                echo "Building ${env.APP_NAME} (Build #${env.BUILD_NUMBER})..."
                // Example shell command (use 'bat' instead of 'sh' on Windows)
                sh 'npm install'
                sh 'npm run build'
            }
        }
stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'npm test'
            }
            }
stage('Deploy') {
            // Only run this stage if the build is on the 'main' branch
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to production...'
                sh './deploy.sh'
            }
        }
}
    // Actions to run after all stages complete
        post {
        always {
            echo 'Cleaning up workspace...'
            cleanWs()
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
