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

                echo "Cloning Project Pulse Repository"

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



        stage('AWS ECR Login') {

            steps {

                echo "Login to AWS ECR"


                withCredentials([

                    string(
                    credentialsId: 'AWS_ACCESS_KEY_ID',
                    variable: 'AWS_ACCESS_KEY_ID'
                    ),

                    string(
                    credentialsId: 'AWS_SECRET_ACCESS_KEY',
                    variable: 'AWS_SECRET_ACCESS_KEY'
                    )

                ]) {


                    sh '''

                    aws configure set aws_access_key_id $AWS_ACCESS_KEY_ID

                    aws configure set aws_secret_access_key $AWS_SECRET_ACCESS_KEY

                    aws configure set region ${AWS_REGION}


                    aws ecr get-login-password \
                    --region ${AWS_REGION} | \
                    docker login \
                    --username AWS \
                    --password-stdin ${ECR_REGISTRY}


                    '''

                }

            }

        }




        stage('Docker Tag Image') {

            steps {

                echo "Tagging Docker Image"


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


                echo '''

                Docker image pushed successfully.

                Next step:
                Deploy to AWS EKS using Kubernetes.

                '''

            }

        }


    }



    post {


        success {

            echo '''

            ==================================
            PROJECT PULSE PIPELINE SUCCESSFUL
            Image pushed to AWS ECR
            ==================================

            '''

        }


        failure {


            echo '''

            ==================================
            PROJECT PULSE PIPELINE FAILED
            Check logs
            ==================================

            '''

        }

    }

}
