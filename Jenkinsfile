pipeline {
    agent {
        label 'roboshop'
    }

    environment{
        appVersion = ""
        ACC_ID = "117873461274"
        region = "us-east-1"
        project = "roboshop"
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


        stage('Dependabot Alerts Check') {
                steps {
                    script {
                        withCredentials([string(credentialsId: 'github-token', variable: 'GITHUB_TOKEN_SCAN')]) {
                            def repoUrl = sh(script: 'git remote get-url origin', returnStdout: true).trim()
                            def repoPath = repoUrl.replaceAll(/.*github\.com[\/:]/, '').replaceAll(/\.git$/, '')

                            def alertCount = sh(
                                script: """
                                    curl -sf \
                                        -H "Authorization: Bearer \$GITHUB_TOKEN_SCAN" \
                                        -H "Accept: application/vnd.github+json" \
                                        -H "X-GitHub-Api-Version: 2022-11-28" \
                                        "https://api.github.com/repos/${repoPath}/dependabot/alerts?state=open&per_page=100" \
                                    | jq '[.[] | select(.security_vulnerability.severity == "high" or .security_vulnerability.severity == "critical")] | length'
                                """,
                                returnStdout: true
                            ).trim()


                            echo "======================================"
                            echo "Dependabot Security Scan Results"
                            echo "Repository: ${repoPath}"
                            echo "HIGH / CRITICAL Vulnerabilities: ${alertCount}"
                            echo "======================================"

                            if (alertCount.toInteger() > 0) {
                                error "Dependabot Scan FAILED! Vulnerabilities detected."
                            } else {
                                echo "Dependabot Scan PASSED! No HIGH or CRITICAL vulnerabilities found."
                            }

                            
    
                        }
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

        stage('Trivy OS Scan') {
            steps {
                script {
                    echo "Starting Trivy OS vulnerability scan..."

                    def scanResult = sh(
                        script: """
                            trivy image \
                                --scanners vuln \
                                --vuln-type  os \
                                --severity HIGH,MEDIUM \
                                --format table \
                                --output trivy-os-report.txt \
                                --exit-code 1 \
                                ${acc_id}.dkr.ecr.${region}.amazonaws.com/${project}/${component}:${appVersion}
                        """,
                        returnStatus: true
                    )

                    sh 'cat trivy-os-report.txt'

                    if (scanResult != 0) {
                        error "Trivy OS scan failed. HIGH/MEDIUM vulnerabilities found."
                    } else {
                        echo "Trivy OS scan passed!"
                    }
                }
            }
        }

        stage('Trivy Dockerfile Scan') {
            steps {
                script {
                    echo "Starting Trivy Dockerfile security scan..."

                    def scanResult = sh(
                        script: """
                            trivy config \
                                --severity HIGH,MEDIUM \
                                --format table \
                                --output trivy-dockerfile-report.txt \
                                --exit-code 1 \
                                    Dockerfile
                        """,
                        returnStatus: true
                    )          

                    if (fileExists('trivy-dockerfile-report.txt')) {
                    sh 'cat trivy-dockerfile-report.txt'
                    }

                    if (scanResult != 0) {
                    error "Trivy found HIGH/MEDIUM misconfigurations. Pipeline failed."
                    } else {
                    echo "No HIGH or MEDIUM misconfigurations found. Pipeline continues."
                    }
                }
            }
        }



        stage('Push  Image to ECR'){
            steps{
                script{
                    sh """
                         aws ecr get-login-password --region ${region} | docker login --username AWS --password-stdin ${ACC_ID}.dkr.ecr.${region}.amazonaws.com
                         docker push ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion}
                    """
                }
            }
        }
        

    }
}