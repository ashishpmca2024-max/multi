pipeline {
    agent any 

    stages {

        stage ('checkout') {
            steps {
                checkout scm
            }
        }
        stage ('build step') {
            steps{
                sh 'docker build -t python:$BUILD_NUMBER'
            }
        }
    }
}