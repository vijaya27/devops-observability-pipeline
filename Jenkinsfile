pipeline {
    agent any

    environment {
        IMAGE_NAME = "devops-pipeline-app"
        APP_PORT = "5000"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'master', url: 'https://github.com/vijaya27/devops-observability-pipeline.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop $IMAGE_NAME || true
                docker rm $IMAGE_NAME || true
                '''
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p $APP_PORT:5000 --name $IMAGE_NAME $IMAGE_NAME'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl http://localhost:$APP_PORT || true'
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful!"
        }
        failure {
            echo "❌ Deployment failed. Check console logs."
        }
    }
}
