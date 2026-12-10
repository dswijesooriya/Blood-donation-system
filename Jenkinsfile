// ============================================================
// BloodLife - Jenkins Pipeline (Kubernetes Deployment)
// ============================================================

pipeline {
    agent any

    environment {
        DOCKERHUB_CRED = credentials('dockerhub-credentials')
        DOCKERHUB_USER = 'dswijesooriya'
        IMAGE_TAG      = "${BUILD_NUMBER}"
        VITE_API_URL   = 'https://bloodlinker.is-a.dev/api'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '📥 Code checked out from GitHub'
                sh 'pwd && ls -la'
            }
        }

        stage('Build & Push Backend') {
            steps {
                echo '🔨 Building backend Docker image...'
                sh "docker build -t ${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG} ./backend"
                
                echo '🚀 Pushing to Docker Hub...'
                sh "echo \$DOCKERHUB_CRED_PSW | docker login -u \$DOCKERHUB_CRED_USR --password-stdin"
                retry(3) {
                    sh "docker push ${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG}"
                }
                
                sh "docker tag ${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG} ${DOCKERHUB_USER}/bloodlife-backend:latest"
                retry(3) {
                    sh "docker push ${DOCKERHUB_USER}/bloodlife-backend:latest"
                }
            }
        }

        stage('Build & Push Frontend') {
            steps {
                echo '🔨 Building frontend Docker image...'
                sh "docker build -t ${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG} --build-arg VITE_API_URL=${VITE_API_URL} ./frontend"
                
                echo '🚀 Pushing to Docker Hub...'
                retry(3) {
                    sh "docker push ${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG}"
                }
                
                sh "docker tag ${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG} ${DOCKERHUB_USER}/bloodlife-frontend:latest"
                retry(3) {
                    sh "docker push ${DOCKERHUB_USER}/bloodlife-frontend:latest"
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                // Securely load the credentials for this stage
                withCredentials([
                    string(credentialsId: 'bloodlife-mongo-uri', variable: 'MONGO_URI'),
                    string(credentialsId: 'bloodlife-jwt-secret', variable: 'JWT_SECRET')
                ]) {
                    echo '🔐 Generating real secret.yaml from Jenkins credentials...'
                    sh '''
                        cat <<EOF > kubernetes/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: bloodlinker-secrets
  namespace: bloodlinker
type: Opaque
stringData:
  MONGO_URI: "${MONGO_URI}"
  JWT_SECRET: "${JWT_SECRET}"
EOF
                    '''
                    
                    echo '☸️ Applying all Kubernetes manifests...'
                    // This applies Deployments, Services, and the newly generated Secret
                    sh "sudo kubectl apply -f kubernetes/"
                    
                    echo '☸️ Updating Kubernetes deployments with new images...'
                    sh "sudo kubectl set image deployment/backend backend=${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG} -n bloodlinker"
                    sh "sudo kubectl set image deployment/frontend frontend=${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG} -n bloodlinker"
                    
                    echo '🧹 Removing secret.yaml from workspace...'
                    sh "rm kubernetes/secret.yaml"
                }
            }
        }

        stage('Verify Rollout & Health Check') {
            steps {
                echo '🏥 Verifying Kubernetes rollout...'
                sh "sudo kubectl rollout status deployment/backend -n bloodlinker --timeout=90s"
                sh "sudo kubectl rollout status deployment/frontend -n bloodlinker --timeout=90s"
                
                echo '🔍 Testing public API health...'
                sh "sleep 5 && curl -f https://bloodlinker.is-a.dev/api/health || exit 1"
            }
        }
    }

    post {
        success {
            echo '🎉 Deployment successful!'
            echo '🌐 App is live at https://bloodlinker.is-a.dev'
        }
        failure {
            echo '❌ Deployment failed. Check the logs above.'
        }
        always {
            echo '🧹 Cleaning up workspace...'
            sh 'docker image prune -f || true'
        }
    }
}
