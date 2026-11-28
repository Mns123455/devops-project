
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'maven'
    }

    environment {
        IMAGE_NAME = 'java-login-app'
        CONTAINER_NAME = 'java-login-container'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat '''
                    mvn sonar:sonar ^
                    -Dsonar.projectKey=java-login-app ^
                    -Dsonar.projectName=Java-Login-App
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t java-login-app:v1 .'
            }
        }

        stage('Docker Deploy') {
            steps {
                bat '''
                docker rm -f java-login-container 2>NUL
                docker run -d --name java-login-container -p 8080:8080 java-login-app:v1
                '''
            }
        }
    }

    post {
        success {
            echo 'Java Login App deployed successfully'
        }
    }
}
