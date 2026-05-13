pipeline {

    agent any

    environment {

        APP_IMAGE = "springboot-app"
        APP_CONTAINER = "springboot-container"

        DB_IMAGE = "postgres:15"
        DB_CONTAINER = "postgres-container"

        DB_NAME = "common_app"
        DB_USER = "postgres"
        DB_PASSWORD = "postgres"

        DOCKER_NETWORK = "springboot-network"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'git@github.com:gurkiran333/springboot-rest-api.git'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t $APP_IMAGE .
                '''
            }
        }

        stage('Create Docker Network') {
            steps {
                sh '''
                docker network create $DOCKER_NETWORK || true
                '''
            }
        }

        stage('Remove Old Containers') {
            steps {
                sh '''
                docker rm -f $APP_CONTAINER || true
                docker rm -f $DB_CONTAINER || true
                '''
            }
        }

        stage('Run PostgreSQL Container') {
            steps {
                sh '''
                docker run -d \
                  --name $DB_CONTAINER \
                  --network $DOCKER_NETWORK \
                  -e POSTGRES_DB=$DB_NAME \
                  -e POSTGRES_USER=$DB_USER \
                  -e POSTGRES_PASSWORD=$DB_PASSWORD \
                  -p 5432:5432 \
                  --restart always \
                  $DB_IMAGE
                '''
            }
        }

        stage('Wait For PostgreSQL') {
             steps {
                sh '''
                echo "Waiting for PostgreSQL to start..."
                sleep 30
                '''
            }
        }

        stage('Run Spring Boot Container') {
             steps {
                sh '''
                docker run -d \
                  --name $APP_CONTAINER \
                  --network $DOCKER_NETWORK \
                  -e SERVER_PORT=8082 \
                  -e DB_URL=postgres-container:5432/common_app \
                  -e DB_USERNAME=postgres \
                  -e DB_PASSWORD=postgres \
                  -p 8082:8082 \
                  --restart always \
                  $APP_IMAGE
                '''
            }
        }

        stage('Verify Deployment') {
               steps {
                sh '''
                docker ps
                '''
            }
        }
    }
}