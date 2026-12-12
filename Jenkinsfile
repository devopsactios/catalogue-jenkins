pipeline {
    agent {
        label 'roboshop'
    }

    stages {
        stage ('Read version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    def appVersion = packageJson.version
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
        
    }
}