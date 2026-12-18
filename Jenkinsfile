pipeline {
    // Run on any available agent/node
    agent any

    // Define global environment variables and credentials
    environment {
        APP_NAME = 'my-app'
        // Pulls secret credentials configured in Jenkins
        DEPLOY_TOKEN = credentials('GitJenUsrPwd')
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
            post {
                always {
                    // Archives JUnit test reports so Jenkins can display test trends
                    junit allowEmptyResults: true, testResults: 'reports/**/*.xml'
                }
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
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed. Check the console logs.'
        }
        always {
            // Clean up workspace files to save disk space
            cleanWs()
        }
    }
}

