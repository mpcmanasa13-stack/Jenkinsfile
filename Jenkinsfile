pipeline {
    agent any

    environment {
        // Replace with your Docker Hub username and a name for your image
        DOCKER_HUB_USER = 'your-dockerhub-username'
        APP_NAME = 'my-python-app'
    }

    stages {
        stage('Checkout') {
            steps {
                // This pulls your code from GitHub
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // Builds the image using your existing Dockerfile
                    sh "docker build -t ${DOCKER_HUB_USER}/${APP_NAME}:latest ."
                }
            }
        }

        stage('Login & Push to Docker Hub') {
            steps {
                // 'docker-hub-credentials' is the ID you'll set in Jenkins later
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo \$PASS | docker login -u \$USER --password-stdin"
                    sh "docker push ${DOCKER_HUB_USER}/${APP_NAME}:latest"
                }
            }
        }

        stage('Run & Test App') {
            steps {
                // This runs your container and executes the python script inside
                sh "docker run --rm ${DOCKER_HUB_USER}/${APP_NAME}:latest python app.py"
            }
        }
    }
}
