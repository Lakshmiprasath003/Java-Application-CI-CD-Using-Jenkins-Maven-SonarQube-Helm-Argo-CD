
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    tools {
        maven 'Maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Unit Testing') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar -Dsonar.qualitygate.wait=true -Dsonar.qualitygate.timeout=300'
                }
            }
        }

        stage('Package Application') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t habit-tracker:${BUILD_NUMBER} .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-hub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG="$(mktemp -d)"
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USERNAME" --password-stdin

                        docker tag habit-tracker:${BUILD_NUMBER} ${DOCKER_USERNAME}/habit-tracker:${BUILD_NUMBER}

                        docker push ${DOCKER_USERNAME}/habit-tracker:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }

        stage('Update Helm Values') {
            steps {
                sh '''
                    sed -i '/^image:/,/^[^ ]/s/^  tag:.*/  tag: "'"${BUILD_NUMBER}"'"/' habit-tracker/values.yaml

                    grep -A 3 '^image:' habit-tracker/values.yaml
                '''
            }
        }

        stage('Git Commit and Push') {
            steps {
                withCredentials([
                    gitUsernamePassword(
                        credentialsId: 'github-credentials',
                        gitToolName: 'Default'
                    )
                ]) {
                    sh '''
                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@example.com"

                        git add habit-tracker/values.yaml

                        if ! git diff --cached --quiet; then
                            git commit -m "Update image tag to ${BUILD_NUMBER} [skip ci]"
                            git push origin HEAD:main
                        fi
                    '''
                }
            }
        }
    }
}
