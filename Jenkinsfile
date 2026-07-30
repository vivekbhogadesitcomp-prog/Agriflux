pipeline {
    agent any

    tools {
        jdk 'jdk21'
        maven 'maven3'
        nodejs 'node22'
    }

    environment {
        BACKEND_DIR = 'agriflux-backend'
        FRONTEND_DIR = 'agriflux-frontend'
        SONARQUBE_SERVER = 'sonarqube'
        SONAR_PROJECT_KEY = 'agriflux'
    }

    stages {

        stage('Checkout') {
            steps {
                echo "========== CHECKOUT =========="
                checkout scm
            }
        }

        stage('Show Workspace') {
            steps {
                echo "========== WORKSPACE =========="
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Backend Build') {
            steps {
                echo "========== BACKEND BUILD =========="

                dir("${BACKEND_DIR}") {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Frontend Build') {
            steps {
                echo "========== FRONTEND BUILD =========="

                dir("${FRONTEND_DIR}") {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {

                echo "========== SONARQUBE ANALYSIS =========="

                dir("${BACKEND_DIR}") {

                    withSonarQubeEnv("${SONARQUBE_SERVER}") {

                        sh """
                        mvn clean package -DskipTests sonar:sonar \
                        -Dsonar.projectKey=${SONAR_PROJECT_KEY}
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {

                echo "========== QUALITY GATE =========="

                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                script {
                    def dcHome = tool 'dependency-check'

                    sh """
                    ${dcHome}/bin/dependency-check.sh \
                    --project "Agriflux" \
                    --scan ${WORKSPACE}/agriflux-backend \
                    --format HTML \
                    --format XML \
                    --out ${WORKSPACE}/dependency-check-report
                    """
                }
            }
        }

    }

    post {

        success {
            echo "======================================="
            echo "Pipeline completed successfully."
            echo "======================================="
        }

        failure {
            echo "======================================="
            echo "Pipeline failed."
            echo "======================================="
        }

        always {
            cleanWs()
        }
    }
}
