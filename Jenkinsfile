
pipeline {
    agent any

    environment {
        APP_NAME = 'jenkins-day3-java'
        DEPLOY_HOST = '172.31.7.84'
        DEPLOY_USER = 'ubuntu'
        JAR_FILE = 'jenkins-day3-java-1.0-SNAPSHOT.jar'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code downloaded successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
                echo 'Tests completed successfully'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
                sh 'ls -lh target/'
                echo 'JAR package created successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting deployment...'

                sh """
                    scp -o StrictHostKeyChecking=no target/${JAR_FILE} ${DEPLOY_USER}@${DEPLOY_HOST}:/home/${DEPLOY_USER}/
                """

                echo 'JAR file transferred successfully'
            }
        }
    }

    post {
        success {
            echo 'Jenkins CI/CD Pipeline SUCCESS!'
        }

        failure {
            echo 'Jenkins CI/CD Pipeline FAILED!'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}

