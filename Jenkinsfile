pipeline {
    agent any

    environment {
        APP_NAME = "jsreport-app"
        IMAGE = "jsreport/jsreport:latest"
        PORT = "5488"
    }

    stages {

        stage('Verify Docker') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Pull jsreport Image') {
            steps {
                sh "docker pull ${IMAGE}"
            }
        }

        stage('Stop Existing Container') {
            steps {
                sh '''
                if [ "$(docker ps -aq -f name=${APP_NAME})" ]; then
                    docker stop ${APP_NAME} || true
                    docker rm ${APP_NAME} || true
                else
                    echo "No existing container"
                fi
                '''
            }
        }

        stage('Run jsreport') {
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
            echo "jsreport deployed on port ${PORT}"
        }
    }
}
