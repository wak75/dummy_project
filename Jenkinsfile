pipeline {
    agent any
    
    tools {
        nodejs 'NodeJS' // Make sure NodeJS is configured in Jenkins Global Tool Configuration
    }
    
    environment {
        REPO_URL = 'https://github.com/wak75/dummy_project.git'
        BRANCH = 'main'
    }
    
    stages {
        stage('Checkout') {
            steps {
                script {
                    echo 'Checking out code from repository...'
                    git branch: "${BRANCH}",
                        url: "${REPO_URL}"
                }
            }
        }
        
        stage('Install Dependencies') {
            steps {
                script {
                    echo 'Installing npm dependencies...'
                    sh 'npm install'
                }
            }
        }
        
        stage('Run Tests') {
            steps {
                script {
                    echo 'Running test cases...'
                    sh 'npm test'
                }
            }
        }
        
        stage('Archive Test Results') {
            steps {
                script {
                    echo 'Archiving test results...'
                    // Archive any test reports if generated
                    archiveArtifacts artifacts: '**/coverage/**', allowEmptyArchive: true
                }
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully! All tests passed.'
        }
        failure {
            echo 'Pipeline failed. Please check the logs for details.'
        }
        always {
            echo 'Cleaning up workspace...'
            cleanWs()
        }
    }
}