pipeline {
    agent any

    tools { jdk 'JDK_21' }

    stages {
        stage('mark build') {
            steps {
                script {
                    env.tag = "0.1.1.${BUILD_NUMBER}"
                    currentBuild.displayName = env.tag
                }
            }
        }

        stage('build') {
            steps {
                sh 'mkdir -p output'
                sh "mvn -B -ntp versions:set -DnewVersion=${env.tag}"
                sh 'mvn -B -ntp clean package'
                sh "cp target/registration-*.jar output/"
            }
        }

        stage('archive') {
            steps {
                dir('output') {
                    archiveArtifacts artifacts: "registration-${env.tag}.jar", followSymlinks: false
                }
            }
        }
    }
}