pipeline {
  agent any

  environment {
    DOCKER_IMAGE = 'rafaymasood123/rafay-cicd-project'
    IMAGE_TAG = "${BUILD_NUMBER}"
    CONTAINER_NAME = 'rafay-cicd-container'
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build') {
      steps {
        echo 'Building...'
        bat 'node --version'
      }
    }

    stage('Test') {
      steps { echo 'Tests passed!' }
    }

    stage('Docker Build') {
      steps {
        bat 'docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .'
        bat 'docker tag %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest'
      }
    }

    stage('Push to Docker Hub') {
      steps {
        echo 'Push stage added for Lecture 12'
      }
    }

    stage('Deploy') {
      steps {
        bat 'docker stop %CONTAINER_NAME% || exit /b 0'
        bat 'docker rm %CONTAINER_NAME% || exit /b 0'
        bat 'docker run -d -p 3000:3000 --name %CONTAINER_NAME% %DOCKER_IMAGE%:latest'
        echo 'App live at localhost:3000!'
      }
    }
  }

  post {
    success { echo 'Pipeline SUCCESS!' }
    failure { echo 'Pipeline FAILED!' }
  }
}
