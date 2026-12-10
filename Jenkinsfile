pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage('Build and test') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'mvn -B clean verify'
                    } else {
                        bat 'mvn -B clean verify'
                    }
                }
            }
        }

        stage('Display student management record') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'java -cp target/classes StudentManagement'
                    } else {
                        bat 'java -cp target\\classes StudentManagement'
                    }
                }
            }
        }

        stage('Display student portal') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'cat "Student Portal/index.html"'
                    } else {
                        bat 'type "Student Portal\\index.html"'
                    }
                }
                archiveArtifacts artifacts: 'Student Portal/**', fingerprint: true
            }
        }
    }

    post {
        always {
            junit 'target/surefire-reports/*.xml'
        }
    }
}
