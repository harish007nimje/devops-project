pipeline {
    agent any

    environment {
        IMAGE_NAME = "harishnimje/devops-project"
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    stages {

        stage('Git Checkout') {
            steps {
                git 'https://github.com/harish007nimje/devops-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {

                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push $IMAGE_NAME:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh '''
                kubectl set image deployment/devops-app \
                devops-app=$IMAGE_NAME:$IMAGE_TAG

                kubectl rollout status deployment/devops-app
                '''
            }
        }
    }
}
