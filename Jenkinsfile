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
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE'){
                sh 'docker build -t python:$BUILD_NUMBER'
                }
            }
        }
    }
}