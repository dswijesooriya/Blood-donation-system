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
                // Log in using the credentials from Jenkins
                sh "echo \$DOCKERHUB_CRED_PSW | docker login -u \$DOCKERHUB_CRED_USR --password-stdin"
                sh "docker push ${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG}"
                
                // Tag it as latest as well so Kubernetes can always find a default
                sh "docker tag ${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG} ${DOCKERHUB_USER}/bloodlife-backend:latest"
                sh "docker push ${DOCKERHUB_USER}/bloodlife-backend:latest"
            }
        }

        // ----------------------------------------------------
        // FRONTEND BUILD & PUSH
        // ----------------------------------------------------
        stage('Build & Push Frontend') {
            steps {
                echo '🔨 Building frontend Docker image...'
                // Pass the VITE_API_URL as a build argument
                sh "docker build -t ${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG} --build-arg VITE_API_URL=${VITE_API_URL} ./frontend"
                
                echo '🚀 Pushing to Docker Hub...'
                sh "docker push ${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG}"
                
                // Tag it as latest
                sh "docker tag ${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG} ${DOCKERHUB_USER}/bloodlife-frontend:latest"
                sh "docker push ${DOCKERHUB_USER}/bloodlife-frontend:latest"
            }
        }

        // ----------------------------------------------------
        // KUBERNETES DEPLOYMENT
        // ----------------------------------------------------
        stage('Deploy to Kubernetes') {
            steps {
                echo '☸️ Updating Kubernetes deployments...'
                
                // Tell Kubernetes to use the new image tags
                sh "sudo kubectl set image deployment/backend backend=${DOCKERHUB_USER}/bloodlife-backend:${IMAGE_TAG} -n bloodlinker"
                sh "sudo kubectl set image deployment/frontend frontend=${DOCKERHUB_USER}/bloodlife-frontend:${IMAGE_TAG} -n bloodlinker"
            }
        }

        // ----------------------------------------------------
        // HEALTH CHECK & VERIFICATION
        // ----------------------------------------------------
        stage('Verify Rollout & Health Check') {
            steps {
                echo '🏥 Verifying Kubernetes rollout...'
                // This blocks the pipeline until the new pods are fully healthy.
                // If the pods crash (e.g. bad code), the pipeline will FAIL here.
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
            // Clean up any old dangling images to save disk space
            sh 'docker image prune -f || true'
        }
    }
}
