pipeline {
    agent any

    stages {
        stage('SCM Synchronization') {
            steps {
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                bat 'mvn clean package'
            }
        }
    }

    post {
        always {
            junit '**/target/surefire-reports/*.xml'
        }
    }
}
