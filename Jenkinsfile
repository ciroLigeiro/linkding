pipeline {
    agent { node { label ''; customWorkspace '/workspace/linkding' } }
    options { skipDefaultCheckout(true); disableConcurrentBuilds() }
    triggers {
        pollSCM('H/2 * * * *')
        // TODO: investigar e configurar a alternativa com webhook.
        // githubPush()
    }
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
    }
}
