pipeline {

    agent any

    stages{

        stage ('Test'){
            steps{
                sh 'mvn -version'
                sh 'mvn -f hello-app/pom.xml test'
            }
            post {
                always {
                    junit 'hello-app/target/surefire-reports/*.xml'
                }
            }
        }

        stage ('build'){
            steps{
                sh 'mvn -version'
                sh 'mvn -f hello-app/pom.xml -B -DskipTests clean package'
            }
            post {
                success {
                    echo 'Now archieving the artifacts...'
                    archiveArtifacts artifacts: '**/*.jar'
                }
            }
        }
    }
}