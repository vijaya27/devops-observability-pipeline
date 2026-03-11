pipeline {
    agent any

    environment {
        PROJECT_DIR = "/home/vijaya27/devops-observability-pipeline" 
        IMAGE_NAME = "devops-observability-pipeline"
        APP_PORT = "5000"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git 'https://github.com/vijaya27/devops-observability-pipeline.git'
            }
        }

        stage('Build & Deploy') {
            steps {
                sh """
                cd $PROJECT_DIR
                ansible-playbook ansible/deploy.yml
                """
            }
        }

        stage('Verify Deployment') {
            steps {
                sh "docker ps | grep $IMAGE_NAME"
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful! App running at http://localhost:$APP_PORT"
        }
        failure {
            echo "❌ Deployment failed. Check logs."
        }
    }
}
