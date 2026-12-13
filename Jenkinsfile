pipeline {
    agent {
        label 'roboshop'
    }

    environment{
        appVersion = ""
        ACC_ID = "117873461274"
        region = "us-east-1"
        project = "roboshop1"
        component = "catalogue"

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

        stage ('unit test') {
            steps{
                script{
                    sh """
                        npm test
                    """
                }
            }

        }


        stage('Create ECR repo'){
            steps{
                script{
                    sh """
                        if aws ecr describe-repositories \
                          --repository-names ${project}/${component} \
                          --region ${region} > /dev/null 2>&1; then
                          echo "ECR repository already exists"
                        else 
                            echo "Creating ECR repository..."
                            aws ecr create-repository \
                            --repository-name ${project}/${component} \
                            --region ${region}
                        fi
                    """
                }
            }
        }

        stage('Build Image'){
            steps{
                script{
                    sh """
                         aws ecr get-login-password --region ${region} | docker login --username AWS --password-stdin ${ACC_ID}.dkr.ecr.${region}.amazonaws.com
                         docker build -t  ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion} .
                         docker push ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion}
                    """
                }
            }
        }


        stage ('SonarQube Analysis'){
            steps {
                script {
                    def scannerHome = tool name: 'sonar-8' // agent configuration
                    withSonarQubeEnv('sonar-server') { // analysing and uploading to server
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }


        stage("Quality Gate") {
            steps {
            timeout(time: 1, unit: 'HOURS') {
            waitForQualityGate abortPipeline: true
                }
            }
        }

    }
}