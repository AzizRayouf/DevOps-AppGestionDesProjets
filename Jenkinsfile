pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    triggers {
        githubPush()
    }

    environment {
        DOCKER_IMAGE = "rayoufaziz/backend-app"
        DOCKER_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Unit Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.token=$SONAR_AUTH_TOKEN'
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            TASK_URL=$(grep '^ceTaskUrl=' target/sonar/report-task.txt | cut -d'=' -f2-)
                            for i in $(seq 1 30); do
                                STATUS=$(curl -s -u "$SONAR_AUTH_TOKEN:" "$TASK_URL" | grep -o '"status":"[^"]*"' | head -1 | cut -d'"' -f4)
                                echo "Analyse SonarQube statut: $STATUS"
                                if [ "$STATUS" = "SUCCESS" ]; then break; fi
                                if [ "$STATUS" = "FAILED" ] || [ "$STATUS" = "CANCELED" ]; then exit 1; fi
                                sleep 2
                            done
                            QG_STATUS=$(curl -s -u "$SONAR_AUTH_TOKEN:" "${SONAR_HOST_URL%/}/api/qualitygates/project_status?projectKey=backend-devops" | grep -o '"status":"[^"]*"' | head -1 | cut -d'"' -f4)
                            echo "Quality Gate status: $QG_STATUS"
                            if [ "$QG_STATUS" != "OK" ]; then
                                echo "Quality Gate ECHOUE ($QG_STATUS) !"
                                exit 1
                            fi
                        '''
                    }
                }
            }
        }
        stage('Build Deliverable') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                    sh 'ls -lh target/*.jar'
                }
            }
        }
        stage('Build Docker Image') {
            steps {
                dir('backend') {
                    sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} -t ${DOCKER_IMAGE}:latest ."
                }
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                    sh "docker push ${DOCKER_IMAGE}:latest"
                    sh 'docker logout'
                }
            }
        }
    }

    post {
        failure {
            mail to: 'rayouf.aziz25@gmail.com',
                 subject: "Echec du build Jenkins : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "La pipeline a echoue lors du build #${env.BUILD_NUMBER}.\nConsulte les logs ici : ${env.BUILD_URL}"
        }
    }
}
