pipeline {
    agent any
    stages {
        stage('Check Java Version'){
            steps {
                bat 'java -version'
                bat 'javac -version'
            }
        }
        stage('Compile Java Program'){
            steps {
                bat 'javac Hello.java'
            }
        }
        stage('Run Java Program'){
            steps {
                bat 'java Hello'
            }
        }
    }
    post {
        success {
            echo 'Build completed successfully!'
        }
        failure {
            echo 'Build failed!'
        }
    }
}