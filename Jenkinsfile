
pipeline {
    agent any

    tools {
        maven 'Maven-3.9.16'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Nitesh-74/employee-management-microservices.git'
            }
        }

        stage('Verify Files') {
            steps {
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Find Maven Projects') {
            steps {
                sh 'find . -name pom.xml -not -path "*/target/*"'
            }
        }

        stage('Build Service Registry') {
            steps {
                dir('service-registry') {
                    sh 'mvn -B clean package'
                }
            }
        }

        stage('Build Config Server') {
            steps {
                dir('config-server') {
                    sh 'mvn -B clean package'
                }
            }
        }

        stage('Build Department Service') {
            steps {
                dir('department-service') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Build Employee Service') {
            steps {
                dir('employee-service') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Build Organization Service') {
            steps {
                dir('organization-service') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Build API Gateway') {
            steps {
                dir('api-gateway') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Verify Build Artifacts') {
            steps {
                sh '''
                    find . -path "*/target/*.jar" -not -name "*.original"
                '''
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: '*/target/*.jar',
                             fingerprint: true
        }
    }
}
s