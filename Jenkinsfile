// ============================================================
// BloodLife - Jenkins Pipeline (Kubernetes Deployment)
// ============================================================

pipeline {
    agent any

    environment {
        // Read Docker Hub credentials from Jenkins UI
        DOCKERHUB_CRED = credentials('dockerhub-credentials')
        
        // Your Docker Hub Username
        DOCKERHUB_USER = 'dswijesooriya'
        
        // Use the Jenkins Build Number as the image tag (e.g., :1, :2, :3)
        IMAGE_TAG = "${BUILD_NUMBER}"
        
        // The URL the frontend will use to talk to the backend
        VITE_API_URL = 'https://bloodlinker.is-a.dev/api'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '📥 Code checked out from GitHub'
                sh 'pwd && ls -la'
            }
        }

        // ----------------------------------------------------
        // BACKEND BUILD & PUSH
        // ----------------------------------------------------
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

        // ----------------------------------------------------
        // FRONTEND BUILD & PUSH
        // ----------------------------------------------------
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

        // ----------------------------------------------------
        // KUBERNETES DEPLOYMENT
        // ----------------------------------------------------
                stage('Deploy to Kubernetes') {
            steps {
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
                // Because they are all in one folder, this applies namespace, configmap, secret, deployments, and services
                sh "sudo kubectl apply -f kubernetes/"
                
                echo '☸️ Updating Kubernetes deployments with new images...'
                sh "sudo kubectl set image deployment/backend backend=${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG} -n bloodlinker"
                sh "sudo kubectl set image deployment/frontend frontend=${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG} -n bloodlinker"
                
                echo '🧹 Removing secret.yaml from workspace...'
                sh "rm kubernetes/secret.yaml"
            }
        }

        // ----------------------------------------------------
        // HEALTH CHECK & VERIFICATION
        // ----------------------------------------------------
        stage('Verify Rollout & Health Check') {
            steps {
                echo '🏥 Verifying Kubernetes rollout...'
                // This blocks the pipeline until the new pods are fully healthy.
                sh "sudo kubectl rollout status deployment/backend -n bloodlinker --timeout=90s"
                sh "sudo kubectl rollout status deployment/frontend -n bloodlinker --timeout=90s"
                
                echo '🔍 Testing public API health...'
                // Wait a moment for routing, then hit the real public domain
                sh "sleep 5 && curl -f https://bloodlinker.is-a.dev/api/health || exit 1"
            }
        }
    }

    // --------------------------------------------------------
    // POST-ACTIONS
    // --------------------------------------------------------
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
