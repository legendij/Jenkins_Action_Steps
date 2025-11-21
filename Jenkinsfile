pipeline {
    agent any

    environment {
        // Jenkins credentials ID for Docker Hub
        DOCKER_HUB_CREDENTIALS = credentials('dockerhub-credentials-id')
        IMAGE_NAME = 'your-dockerhub-username/your-app'
        IMAGE_TAG = 'latest'
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/your-username/your-app.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                echo "Installing dependencies..."
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials-id', 
                                                      usernameVariable: 'DOCKER_USERNAME', 
                                                      passwordVariable: 'DOCKER_PASSWORD')]) {
                        sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                        sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying application..."
                // Example: SSH into a server or run kubectl commands
                // sh "ssh ubuntu@<EC2-IP> 'docker pull ${IMAGE_NAME}:${IMAGE_TAG} && docker run -d -p 3000:3000 ${IMAGE_NAME}:${IMAGE_TAG}'"
            }
        }
    }

    post {
        always {
            echo "Pipeline finished."
        }
    }
}
