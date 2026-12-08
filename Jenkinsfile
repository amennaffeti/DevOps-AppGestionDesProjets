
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

        stage('2 - Build Spring Boot') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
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

        stage('4 - Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t $DOCKERHUB_IMAGE:$BUILD_NUMBER \
                    -t $DOCKERHUB_IMAGE:latest \
                    -f backend/Dockerfile backend
                '''
            }
        }

        stage('5 - Docker Push') {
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
