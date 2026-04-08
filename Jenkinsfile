pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/harshitha12vraj/jenkins-demo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Building project..."'
            }
        }

        stage('Run') {
            steps {
                sh 'node app.js'
            }
        }
    }
}
