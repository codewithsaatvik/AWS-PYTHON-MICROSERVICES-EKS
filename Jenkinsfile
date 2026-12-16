pipeline {
    agent any

    environment {
    AWS_REGION = 'us-east-1'
    AWS_ACCOUNT_ID = '139826823302'
    ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    EKS_CLUSTER = 'digital-library-dev-eks'
    IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('CleanWorkspace') {
            steps {
                cleanWs ()
            }
        }
        stage ('CODE') {
            steps {
                 git branch: 'main',
                    url: 'https://github.com/dinesh4567/AWS-Python-microservices-app.git'
            }
        }
        stage('Verify Repository') {
            steps {
                sh '''
                echo "Current Directory:"
                pwd

                echo ""
                echo "Repository Contents:"
                ls -la

                echo ""
                echo "Kubernetes Folder:"
                ls -R k8s
                '''
            }
        }
        stage ('sonar analysis') {
            environment{
                SCANNER_HOME = tool 'sonar'
            }
            
            steps {
                withSonarQubeEnv('sonar') {
                    sh "${SCANNER_HOME}/bin/sonar-scanner -Dsonar.projectKey=python-library -Dsonar.projectName=python-library -Dsonar.sources=. -Dsonar.python.version=3.9"
                }
            }
        }
        stage ('quality Gates') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage ('Build Images') {
            steps {
                sh '''
                docker build -t ${ECR_REGISTRY}/digital-library/database:${IMAGE_TAG} ./database
                docker build -t ${ECR_REGISTRY}/digital-library/auth-service:${IMAGE_TAG} ./auth-service
                docker build -t ${ECR_REGISTRY}/digital-library/book-service:${IMAGE_TAG} ./book-service
                docker build -t ${ECR_REGISTRY}/digital-library/borrow-service:${IMAGE_TAG} ./borrow-service
                docker build -t ${ECR_REGISTRY}/digital-library/frontend:${IMAGE_TAG} ./frontend
                docker images | grep digital-library
            '''
            }
        }
        stage ('TrivySCAN') {
            steps {
                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 ${ECR_REGISTRY}/digital-library/database:${IMAGE_TAG}'
                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 ${ECR_REGISTRY}/digital-library/auth-service:${IMAGE_TAG}'
                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 ${ECR_REGISTRY}/digital-library/book-service:${IMAGE_TAG}'
                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 ${ECR_REGISTRY}/digital-library/borrow-service:${IMAGE_TAG}'
                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 ${ECR_REGISTRY}/digital-library/frontend:${IMAGE_TAG}'
            }
        }
        stage('AWS ECR Login') {
            steps {
                sh '''
                aws sts get-caller-identity

                aws ecr get-login-password --region ${AWS_REGION} | docker login \
                    --username AWS \
                    --password-stdin ${ECR_REGISTRY}
                '''
            }
        }
        stage('Push Images to ECR') {
            steps {
            sh '''
                docker push ${ECR_REGISTRY}/digital-library/database:${IMAGE_TAG}
                docker push ${ECR_REGISTRY}/digital-library/auth-service:${IMAGE_TAG}
                docker push ${ECR_REGISTRY}/digital-library/book-service:${IMAGE_TAG}
                docker push ${ECR_REGISTRY}/digital-library/borrow-service:${IMAGE_TAG}
                docker push ${ECR_REGISTRY}/digital-library/frontend:${IMAGE_TAG}
                '''
            }
        }
        stage('Connect to EKS') {
            steps {
                sh '''
                aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER}

                kubectl config current-context

                kubectl get nodes
                '''
            }
        }
        stage('Prepare Kubernetes Manifests') {
            steps {
                sh '''
                find k8s -name "deployment.yaml" -type f \
                    -exec sed -i "s|ECR_REGISTRY|${ECR_REGISTRY}|g" {} +

                find k8s -name "deployment.yaml" -type f \
                    -exec sed -i "s|:latest|:${IMAGE_TAG}|g" {} +

                echo "Updated image references:"
                grep -R "image:" k8s
                '''
            }
        }
        stage('Deploy to EKS') {
            steps {
                sh '''
                kubectl apply -f k8s/namespace.yaml

                kubectl apply -f k8s/database/

                kubectl apply -f k8s/application/

                kubectl apply -f k8s/auth/

                kubectl apply -f k8s/book/

                kubectl apply -f k8s/borrow/

                kubectl apply -f k8s/frontend/

                # kubectl apply -f k8s/ingress/
                '''
            }
        }
        stage('Verify Deployment') {
            steps {
                sh '''
                echo "Namespaces"
                kubectl get ns

                echo "Pods"
                kubectl get pods -n library

                echo "Services"
                kubectl get svc -n library

                echo "Deployments"
                kubectl get deployment -n library

                
                # echo "Ingress"
                # kubectl get ingress -n library 
                
                '''
            }
        }
    }
}