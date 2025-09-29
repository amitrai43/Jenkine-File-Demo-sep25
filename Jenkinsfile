pipeline {
    // any available server where Jenkins can run
    agent any

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Clone Code') {
            steps {
                git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
            }
        }

        stage('Code Review') {
            steps {
                sh 'mvn pmd:pmd'
            }
        }

        stage('Compile Code') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Test Code') {
            steps {  // You had 'stesps' typo here
                sh 'mvn test'
            }
        }

        stage('Package Code') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
