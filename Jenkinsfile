pipeline {
    agent {
        label 'roboshop'
    }

    environment{
        appVersion = ""
        ACC_ID = "117873461274"
        region = "us-east-1"
    }
    stages {
        stage ('Read version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    appVersion = packageJson.version
                    echo "Building  version: ${appVersion}"

                }
            }
        }

        stage('install dependecies'){
            steps{
                script{
                    sh """
                        npm install 
                    """
                }
            }
        }

        stage('Build Image'){
            steps{
                script{
                    sh """
                         aws ecr get-login-password --region ${region} | docker login --username AWS --password-stdin ${ACC_ID}.dkr.ecr.${region}.amazonaws.com
                    """
                }
            }
        }
        
    }
}