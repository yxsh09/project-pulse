pipeline {

    agent any

    environment {

        APP_NAME = "project-pulse"

        AWS_REGION = "ap-south-1"

        ECR_REGISTRY = "627581621088.dkr.ecr.ap-south-1.amazonaws.com"

        ECR_REPOSITORY = "project-pulse"

        IMAGE_TAG = "${BUILD_NUMBER}"

    }


    stages {


        stage('Checkout Code') {

            steps {

                echo "Checking out source code"

                git branch: 'main',
                    url: 'https://github.com/yxsh09/project-pulse.git'

            }
        }



        stage('Maven Build') {

            steps {

                echo "Building Spring Boot Application"

                sh '''
                    mvn clean package -DskipTests
                '''

            }
        }



        stage('Unit Test') {

            steps {

                echo "Running Tests"

                sh '''
                    mvn test
                '''

            }
        }




        stage('Docker Build') {

            steps {

                echo "Building Docker Image"

                sh '''
                    docker build \
                    -t ${APP_NAME}:${IMAGE_TAG} .
                '''

            }
        }




        stage('Docker Login to ECR') {

            steps {

                echo "Authenticating with AWS ECR"


                sh '''

                aws ecr get-login-password \
                --region ${AWS_REGION} | \
                docker login \
                --username AWS \
                --password-stdin ${ECR_REGISTRY}

                '''

            }
        }




        stage('Docker Tag Image') {

            steps {

                echo "Tagging Image"


                sh '''

                docker tag \
                ${APP_NAME}:${IMAGE_TAG} \
                ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}


                docker tag \
                ${APP_NAME}:${IMAGE_TAG} \
                ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest

                '''

            }
        }





        stage('Push Image to ECR') {

            steps {

                echo "Pushing Image to AWS ECR"


                sh '''

                docker push \
                ${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}


                docker push \
                ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest

                '''

            }
        }





        stage('Deployment') {

            steps {

                echo "Deployment stage"

                echo "Next: Kubernetes EKS deployment"

            }
        }

    }



    post {


        success {

            echo '''
            ==================================
            BUILD SUCCESSFUL
            Docker Image pushed to ECR
            ==================================
            '''

        }


        failure {

            echo '''
            ==================================
            BUILD FAILED
            Check Jenkins Console Logs
            ==================================
            '''

        }


    }

}