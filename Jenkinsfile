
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
                bat '"C:\\apache-maven-3.10.2\\bin\\mvn.cmd" validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                bat '"C:\\apache-maven-3.10.2\\bin\\mvn.cmd" clean package'
            }
        }
    }

    post {
        always {
            junit '**/target/surefire-reports/*.xml'
        }
    }
}
