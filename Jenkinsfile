pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/pavan-aws/java-project.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                scp target/*.jar ubuntu@APP-EC2-IP:/home/ubuntu/
                '''
            }
        }
    }
}
