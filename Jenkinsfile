pipeline {

    agent any

    environment {

        IMAGE = "03ayesha/myapp"

    }

    stages {

        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                bat 'docker build -t %IMAGE%:%BUILD_NUMBER% .'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {

                    bat 'echo %PASS% | docker login -u %USER% --password-stdin'

                }
            }
        }

        stage('Push Image') {
            steps {
                bat 'docker push %IMAGE%:%BUILD_NUMBER%'
            }
        }

        stage('Deploy') {
            steps {
                bat 'kubectl apply -f deployment.yaml'
                bat 'kubectl apply -f service.yaml'
            }
        }

    }

}