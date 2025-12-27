pipeline {
    agent any

    environment {
        APP_NAME = "jsreport-app"
        IMAGE = "jsreport/jsreport:latest"
        PORT = "5488"
    }

    stages {

        stage('Check Docker') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Pull jsreport Image') {
            steps {
                sh "docker pull ${IMAGE}"
            }
        }

        stage('Stop Existing Container (if any)') {
            steps {
                sh '''
                if [ "$(docker ps -aq -f name=${APP_NAME})" ]; then
                    echo "Stopping existing container..."
                    docker stop ${APP_NAME} || true
                    docker rm ${APP_NAME} || true
                else
                    echo "No existing container found"
                fi
                '''
            }
        }

        stage('Run jsreport Container') {
            steps {
                sh """
                docker run -d \
                  --name ${APP_NAME} \
                  -p ${PORT}:5488 \
                  -v jsreport-data:/jsreport \
                  --restart unless-stopped \
                  ${IMAGE}
                """
            }
        }
    }

    post {
        success {
            echo "✅ jsreport deployed successfully on port ${PORT}"
        }
        failure {
            echo "❌ Deployment failed. Check logs."
        }
    }
}
