
pipeline {
    agent any

    tools {
        jdk 'JDK17'
    }

    environment {
        IMAGE_NAME = 'java-login-app'
        CONTAINER_NAME = 'java-login-container'
    }

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Git Checkout Started'
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                dir('DevOps-Project-01/Java-Login-App') {
                    bat 'mvn clean package -DskipTests'
                }
            }
        }

        
            
stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube') {
            bat '''
            mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar -Dsonar.projectKey=java-login-app
            '''
        }
    }
}
    
                    
                        
           
        
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('DevOps-Project-01/Java-Login-App') {
                    bat 'docker build -t java-login-app:v1 .'
                }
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
