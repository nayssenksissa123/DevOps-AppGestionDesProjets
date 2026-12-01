pipeline {
    agent any

    tools {
        jdk   'JAVA_HOME'
        maven 'M2_HOME'
    }

    triggers {
        githubPush()
    }

    environment {
        EMAIL_TO   = 'nayssenk@gmail.com'
        IMAGE_NAME = 'nayssenksissa123/backend'
        IMAGE_TAG  = "1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('Récupération du code (GitHub)') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/nayssenksissa123/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Tests unitaires') {
            steps {
                dir('backend') {
                    // Lance les tests et génère le rapport de couverture JaCoCo
                    sh 'mvn clean test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    // 'SonarQube' = nom du serveur déclaré dans Administrer Jenkins > System
                    // Jenkins injecte automatiquement l'URL et le token (credential sonar-token)
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.token=$SONAR_AUTH_TOKEN'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                // Attend le résultat envoyé par SonarQube (webhook) et arrête le pipeline si échec
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Création du livrable (target)') {
            steps {
                dir('backend') {
                    // Construit le livrable seulement si le Quality Gate est passé
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build Image Docker') {
            steps {
                dir('backend') {
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Push DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    retry(5) {
                        sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                    }
                    retry(5) {
                        sh "docker push ${IMAGE_NAME}:latest"
                    }
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            echo "Build réussi : Quality Gate passé, image ${IMAGE_NAME}:${IMAGE_TAG} poussée sur Docker Hub"
        }
        failure {
            emailext(
                to: "${EMAIL_TO}",
                subject: "ECHEC du build : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """Le build ${env.JOB_NAME} #${env.BUILD_NUMBER} a échoué.

Consulter les logs : ${env.BUILD_URL}console""",
                attachLog: true
            )
        }
    }
}
