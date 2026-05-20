pipeline {
  agent { label 'docker-agent' }

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        sh 'git rev-parse --short HEAD'
      }
    }

    stage('Agent Check') {
      steps {
        sh '''
          echo "Running on: $(hostname)"
          whoami
          pwd
          docker --version
          kubectl version --client=true
        '''
      }
    }

    stage('Docker Check') {
      steps {
        sh 'docker ps'
      }
    }

    stage('Mock Build') {
      steps {
        sh '''
          echo "Build stage OK"
          echo "This is a polling trigger test from GitHub."
        '''
      }
    }

    stage('Mock Deploy') {
      steps {
        sh '''
          echo "Deploy mock OK"
          echo "Replace this stage later with docker build/push and kubectl apply."
        '''
      }
    }
  }

  post {
    success {
      echo 'SUCCESS: GitHub polling triggered Jenkins Controller, and Agent executed Jenkinsfile.'
    }

    failure {
      echo 'FAILED: Check Jenkins console output.'
    }

    always {
      echo 'Pipeline finished.'
    }
  }
}
