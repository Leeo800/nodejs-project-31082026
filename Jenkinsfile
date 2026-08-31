pipeline {
    agent any

    tools {
        // Must match the exact name configured in Jenkins "Global Tool Configuration"
        nodejs 'node' 
    }

    environment {
        CI = 'true'
        // Replace with your actual Git credentials ID saved in Jenkins
        GIT_CREDENTIALS_ID = 'my-git-credentials'
        GIT_REPO_URL       = 'https://github.com/Leeo800/nodejs-project-31082026.git'
        GIT_BRANCH         = 'main'
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo "Fetching code from branch ${env.GIT_BRANCH}..."
                // Safely clones the repository using stored Jenkins credentials
                git credentialsId: "${env.GIT_CREDENTIALS_ID}", 
                    url: "${env.GIT_REPO_URL}", 
                    branch: "${env.GIT_BRANCH}"
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing npm packages...'
                // 'npm ci' ensures clean, reproducible installs from package-lock.json
                sh 'npm ci'
            }
        }

        stage('Lint & Test') {
            steps {
                echo 'Running test suites...'
                sh 'npm test --if-present'
            }
        }

        stage('Build') {
            steps {
                echo 'Building production bundle...'
                sh 'npm run build --if-present'
            }
        }
    }

    post {
        always {
            echo 'Pipeline completed. Wiping workspace to save disk space...'
            deleteDir()
        }
        success {
            echo 'Build and test steps completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Please review the build logs.'
        }
    }
}
