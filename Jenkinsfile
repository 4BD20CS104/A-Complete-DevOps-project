pipeline {
  agent any

  environment {
    IMAGE_NAME = 'spidy786/gousiya-electronics'
    IMAGE_TAG = "v${BUILD_NUMBER}"
  }

  stages {
    stage('Clone') {
      steps {
        checkout scm
      }
    }

    stage('Build Image') {
      steps {
        sh 'docker build -t "$IMAGE_NAME:$IMAGE_TAG" .'
	echo "Image build is completed successfully"
      }
    }

    stage('Copy Kubeconfig') {
    steps {
        sh '''
            docker cp C:/Users/syedf/.kube/config-jenkins jenkins:/root/.kube/config
        '''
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
        ]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker push "$IMAGE_NAME:$IMAGE_TAG"
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
      	sh 'kubectl apply -f deployment.yaml -n my-namespace'
        sh 'kubectl set image deployment/gousiya-electronics gousiya-electronics="$IMAGE_NAME:$IMAGE_TAG" -n my-namespace'
      }
    }
  }
}
