pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'master', url: 'https://github.com/vijaya27/devops-observability-pipeline.git'
            }
        }

        stage('Build & Deploy') {
            agent {
                docker {
                    image 'williamyeh/ansible:debian10'  // Prebuilt Ansible + Docker image
                    args '-v /var/run/docker.sock:/var/run/docker.sock -v $WORKSPACE:/workspace'
                }
            }
            steps {
                sh 'cd /workspace && ansible-playbook ansible/deploy.yml'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo '✅ Deployment stage complete!'
            }
        }
    }
}
