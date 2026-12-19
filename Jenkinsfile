pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    environment {
        appVersion = ""
        acc_id = "402079574041"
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
                    withAWS(credentials: 'aws-creds', region: "us-east-1") {
                        sh """
                            aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 402079574041.dkr.ecr.us-east-1.amazonaws.com
                            docker build -t ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/roboshop/catalogue:${appVersion} .
                            docker push ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/roboshop/catalogue:${appVersion}
                        """
                    }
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