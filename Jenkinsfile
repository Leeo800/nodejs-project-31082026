pipeline {
    agent any

    tools {
        // Updated from 'node' to 'nodejs' to match your global tool configuration
        nodejs 'nodejs' 
    }

    environment {
        CI = 'true'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Install Dependencies') {
            steps {
                echo 'Installing project dependencies...'
                sh 'npm ci'
            }
        }
        stage('Run Linting & Tests') {
            steps {
                echo 'Running unit tests...'
                sh 'npm test --if-present'
            }
        }
    }
}

