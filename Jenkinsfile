pipeline {
    agent {
        lablel 'roboshop'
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
        
    }
}