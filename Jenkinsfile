pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'sarrabouhafa'
        IMAGE_NAME     = 'studentmang-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/sarrabouhafa/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw && ./mvnw clean package -DskipTests'
                }
            }
        }
            stage('Analyse SonarQube') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    dir('backend') {
                        sh './mvnw sonar:sonar -Dsonar.projectKey=studentmang -Dsonar.host.url=http://localhost:9000 -Dsonar.token=$SONAR_TOKEN'
                    }
                }
            }
        }

        stage('Création de l\'image Docker') {
            steps {
                dir('backend') {
                    sh "docker build -t ${DOCKERHUB_USER}/${IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Push de l\'image sur Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push ${DOCKERHUB_USER}/${IMAGE_NAME}:latest
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS'
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
        failure {
            echo 'BUILD FAILED'
        }
        always {
            sh 'docker logout || true'
        }
    }
}
