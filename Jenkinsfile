pipeline {
    agent {
        label 'docker-builder'
    }

    stages {

        stage('Check Agent') {
            steps {
                sh 'whoami'
                sh 'java --version'
                sh 'git --version'
                sh 'docker --version'
                sh 'docker ps'
                sh 'docker images'
                sh 'docker --version'
                sh 'docker ps'
                sh 'docker images'
            }
        }
    }
}
