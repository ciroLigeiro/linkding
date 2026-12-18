pipeline {
    agent { node { label ''; customWorkspace '/workspace/linkding' } }
    options { skipDefaultCheckout(true); disableConcurrentBuilds() }
    triggers {
        pollSCM('H/2 * * * *')
        // TODO: investigar e configurar a alternativa com webhook.
        // githubPush()
    }
    environment { APP_IMAGE = "linkding-app:${BUILD_NUMBER}" }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git rev-parse HEAD'
            }
        }
        stage('Verify Docker') {
            steps { sh 'docker version' }
        }
        stage('SCA - Trivy') {
            steps {
                sh '''
                    docker run --rm -v "$WORKSPACE:/src" -w /src \
                        aquasec/trivy:0.58.2 fs --scanners vuln --exit-code 0 .
                '''
            }
        }
        stage('SAST - Bandit') {
            steps {
                sh 'docker build -f ci/Dockerfile.bandit -t linkding-bandit:local .'
                sh '''
                    docker run --rm -v "$WORKSPACE:/src" \
                        linkding-bandit:local -r bookmarks --exit-zero
                '''
            }
        }
        stage('Build application image') {
            steps { sh 'docker build -f docker/default.Dockerfile --target linkding -t "$APP_IMAGE" .' }
        }
        stage('Image scan - Trivy') {
            steps {
                sh 'docker save "$APP_IMAGE" -o app-image.tar'
                sh '''
                    docker run --rm -v "$WORKSPACE:/src" -w /src \
                        aquasec/trivy:0.58.2 image --input app-image.tar \
                        --scanners vuln --exit-code 0
                '''
            }
            post {
                always { sh 'rm -f app-image.tar' }
            }
        }
    }
    post {
        always {
            sh 'docker image rm "$APP_IMAGE" 2>/dev/null || true'
        }
    }
}
