
pipeline {
    agent any

    environment {
        DOCKERHUB_IMAGE = 'amennaffeti/appgestionprojets'
    }

    stages {

        stage('1 - Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/amennaffeti/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('2 - Build') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean compile -DskipTests'
                }
            }
        }

        stage('3 - Tests') {
            steps {
                dir('backend') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'mysql-db-creds',
                            usernameVariable: 'DB_USER',
                            passwordVariable: 'DB_PASSWORD'
                        )
                    ]) {
                        sh '''
                            export SPRING_DATASOURCE_USERNAME="$DB_USER"
                            export SPRING_DATASOURCE_PASSWORD="$DB_PASSWORD"
                            ./mvnw test
                        '''
                    }
                }
            }
        }

        stage('4 - SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                            -Dsonar.projectKey=AppGestionDesProjets \
                            -Dsonar.projectName=AppGestionDesProjets
                        '''
                    }
                }
            }
        }

        stage('5 - Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('6 - Package') {
            steps {
                dir('backend') {
                    sh './mvnw package -DskipTests'
                }
            }
        }

        stage('7 - Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t $DOCKERHUB_IMAGE:$BUILD_NUMBER \
                    -t $DOCKERHUB_IMAGE:latest \
                    -f backend/Dockerfile backend
                '''
            }
        }

        stage('8 - Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login \
                        -u "$DOCKERHUB_USER" --password-stdin

                        docker push $DOCKERHUB_IMAGE:$BUILD_NUMBER
                        docker push $DOCKERHUB_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }
    }
}


