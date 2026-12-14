
pipeline {
    agent any

    environment {
        DOCKER_CREDENTIALS_ID = 'docker-cred'
        DOCKER_IMAGE          = 'mandevsecops/fast-api-chatbot'

        GIT_CREDENTIALS_ID    = 'github-cred'
        GITHUB_REPO           = 'https://github.com/mansoordevops/fast-api-chatbot.git'
        MANIFEST_BRANCH       = 'main'

        SONAR_SERVER_NAME     = 'sonarqube_env'
        SONAR_SCANNER_TOOL    = 'sonar-scanner'
    }

    stages {

        stage('Checkout Source Code') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            when {
                not {
                    changeset "k8s/**"
                }
            }
            steps {
                script {
                    def scannerHome = tool "${SONAR_SCANNER_TOOL}"

                    withSonarQubeEnv("${SONAR_SERVER_NAME}") {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=fast-api-chatbot-key \
                            -Dsonar.projectName=fast-api-chatbot-project \
                            -Dsonar.sources=. \
                            -Dsonar.exclusions=**/venv/**,**/.venv/**,**/__pycache__/**,**/.pytest_cache/**,**/static/**
                        """
                    }
                }
            }
        }

        stage('Build & Push Docker Image') {
            when {
                not {
                    changeset "k8s/**"
                }
            }
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKER_CREDENTIALS_ID}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        sh """
                            echo "\$DOCKER_PASS" | docker login \
                            -u "\$DOCKER_USER" --password-stdin

                            docker build \
                            -t ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                            -t ${DOCKER_IMAGE}:latest .

                            docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                            docker push ${DOCKER_IMAGE}:latest

                            docker logout
                        """
                    }
                }
            }
        }

        stage('Update Kubernetes Manifest') {
            when {
                not {
                    changeset "k8s/**"
                }
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${GIT_CREDENTIALS_ID}",
                        usernameVariable: 'GH_USER',
                        passwordVariable: 'GH_TOKEN'
                    )
                ]) {
                    sh """
                        git remote set-url origin \
                        https://\${GH_USER}:\${GH_TOKEN}@github.com/mansoordevops/fast-api-chatbot.git

                        git fetch origin ${MANIFEST_BRANCH}
                        git checkout -B ${MANIFEST_BRANCH} origin/${MANIFEST_BRANCH}

                        sed -i '/name: fast-api-chatbot/{n;s|image:.*|          image: ${DOCKER_IMAGE}:${BUILD_NUMBER}|;}' k8s/Deployment.yaml

                        git config user.name "mansoordevops"
                        git config user.email "muhammedmansoor.zoople@gmail.com"

                        git add k8s/Deployment.yaml

                        if ! git diff --cached --quiet; then
                            git commit -m "chore: update chatbot image to ${BUILD_NUMBER} [skip ci]"
                            git push origin HEAD:${MANIFEST_BRANCH}
                        else
                            echo "No manifest changes to commit."
                        fi
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'FastAPI Chatbot pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
