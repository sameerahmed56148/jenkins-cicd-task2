pipeline {
    agent any

    triggers {
        // Requires the GitHub plugin and a configured GitHub webhook.
        githubPush()
    }

    environment {
        IMAGE_NAME = "simple-web-app:latest"
        CONTAINER_NAME = "simple-web-app"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm $IMAGE_NAME pytest -q'
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker rm -f $CONTAINER_NAME || true
                    docker run -d --name $CONTAINER_NAME -p 5000:5000 $IMAGE_NAME
                """
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully.'
            echo 'Application should be available at http://localhost:5000'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs in Jenkins.'
        }
    }
}
