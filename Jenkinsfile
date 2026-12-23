pipeline {
  agent any

  tools {
    jdk 'jdk-17'
  }

  environment {
    SCANNER_HOME = tool 'sonar'
    IMAGE        = 'drisyadileep/tooplate:v1'
  }

  stages {
    stage('Clean workspace') {
      steps { cleanWs() }
    }

    stage('Checkout code') {
      steps {
        git branch: 'main', url: 'https://github.com/Drisyadileep13/tooplates-docker-site.git'
      }
    }

    stage('SonarQube analysis') {
      steps {
        withSonarQubeEnv('sonar') {
          sh """$SCANNER_HOME/bin/sonar-scanner \
            -Dsonar.projectName=tooplate \
            -Dsonar.projectKey=tooplate \
            -Dsonar.sources=2167_orbital \
            -Dsonar.exclusions=**/images/**"""
        }
      }
    }

    stage('Quality gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: false
        }
      }
    }

    stage('Docker build') {
      steps { sh 'docker build -t $IMAGE .' }
    }

    stage('Trivy filesystem scan') {
      steps { sh 'trivy fs . > trivyfs.txt' }
    }

    stage('Trivy image scan') {
      steps { sh 'trivy image $IMAGE' }
    }

    stage('Push to Docker Hub') {
      steps {
        script {
          withDockerRegistry(credentialsId: 'dockerhub') {
            sh 'docker push $IMAGE'
          }
        }
      }
    }

    stage('Deploy container') {
      steps {
        sh 'docker rm -f site || true'
        sh 'docker run -d --name site --restart unless-stopped -p 8081:80 $IMAGE'
      }
    }
  }
}
