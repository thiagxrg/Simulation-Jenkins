pipeline {
    agent any

    stages {

        stage('Install') {
            steps {
                echo 'Installing dependencies'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build') {
            steps {
                echo 'Build successful'
            }
        }
    }
}