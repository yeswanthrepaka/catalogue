pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    environment {
        appVersion = ""
    }
    options {
        timeout(time: 5, unit: 'MINUTES')
    }
    stages {
        stage('Read Version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    appVersion = packageJson.version
                    echo "Building from ${appVersion}"
                }
            }
        }
        stage('Downloading Dependencies') {
            steps {
                script {
                    sh """
                        npm install
                    """
                }
            }
        }
        stage('Building Image') {
            steps {
                script {
                    sh """
                        docker build -t catalogue:$appVersion .
                    """
                }
            }
        }
    }

    post {
        always {
            echo "I always says hello"
        }
        success {
            echo "Pipeline success"
        }
        failure {
            scho "Pipeline failure"
        }
    }
}