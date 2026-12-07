pipeline {
  agent any
  environment {
    IMAGE_NAME = "spidy786/gousiya-electronics"
    IMAGE_TAG = "${BUILD_NUMBER}"
  }

  stages {
    stage('Clone') {
      steps {
        git url: 'https://github.com/4BD20CS104/A-Complete-DevOps-project.git'
      }
    }
    stage('Build Image') {
      steps {
        sh 'docker build -t $IMAGE_NAME:@IMAGE_TAG .'
      }
    }
    stage('Push Image') {
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'dockerhub-creds',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
            )
          ]} {
              sh '''echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin docker push $IMAGE_NAME:$IMAGE_TAG'''
        }
                        }
                        }
    stage('Deploy to Kubernetes') {
      steps {
        sh '''kubecl set image deployment/gousiya-electronics \
        website=$IMAGE_NAME:$IMAGE_TAG
        '''
      }
    }
                        }
                        }
              
