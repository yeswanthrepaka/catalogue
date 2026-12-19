pipeline {
    agent {
        node {
            label 'ROBOSHOP'
        }
    }
    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo "Building"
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