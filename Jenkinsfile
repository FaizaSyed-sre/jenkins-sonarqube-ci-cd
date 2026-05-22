pipeline {

    agent any

    stages {

        stage('Build Docker Image') {

            steps {

                sh 'docker build -t jenkins-cicd-app .'
            }
        }

        stage('Run Container') {

            steps {

                sh 'docker rm -f cicd-container || true'
                sh 'docker run -d -p 8095:80 --name cicd-container jenkins-cicd-app'
            }
        }
    }
}