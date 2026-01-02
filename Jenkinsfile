pipeline {
  agent any

  stages {
    stage('Clone Repo') {
      steps {
        git 'https://github.com/narayanG07/devops-local-cicd.git'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t devops-local-app .'
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        sh 'kubectl apply -f k8s/'
      }
    }
  }
}
