pipeline {
    agent { node { label ''; customWorkspace '/workspace/linkding' } }
    options { skipDefaultCheckout(true); disableConcurrentBuilds() }
    triggers {
        pollSCM('H/2 * * * *')
        // TODO: investigar e configurar a alternativa com webhook.
        // githubPush()
    }
    environment {
        APP_IMAGE = "linkding-app:${BUILD_NUMBER}"
        APP_CONTAINER = "linkding-app-${BUILD_NUMBER}"
        LAB_NETWORK = "linkding-net-${BUILD_NUMBER}"
        TRIVY_IMAGE = 'aquasec/trivy:0.77.0'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'rm -rf reports && mkdir -p reports'
                sh 'git rev-parse HEAD'
            }
        }
        stage('Verify Docker') {
            steps { sh 'docker version' }
        }
        stage('Automated Tests - Pytest') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        mkdir -p reports

                        docker build \
                            -f ci/Dockerfile.tests \
                            -t linkding-tests:local .

                        docker run --rm \
                            -v "$WORKSPACE:/src:ro" \
                            -v "$WORKSPACE/reports:/reports" \
                            linkding-tests:local \
                            sh -c '
                                set -e
                                cp -a /src/. /app/
                                npm ci
                                uv sync --locked
                                mkdir -p data
                                uv run pytest -n 2 \
                                    --junitxml=/reports/pytest.xml
                            '
                    '''
                }
            }
        }
        stage('SCA - Trivy') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        mkdir -p reports
                        docker run --rm \
                            -v "$WORKSPACE:/src:ro" \
                            -w /src \
                            "$TRIVY_IMAGE" fs \
                            --scanners vuln \
                            --severity HIGH,CRITICAL \
                            --format json \
                            --exit-code 1 . \
                            > reports/trivy-sca.json
                    '''
                }
            }
        }
        stage('SAST - Bandit') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        mkdir -p reports

                        docker build \
                            -f ci/Dockerfile.bandit \
                            -t linkding-bandit:local .

                        docker run --rm \
                            -v "$WORKSPACE:/src:ro" \
                            -v "$WORKSPACE/reports:/reports" \
                            linkding-bandit:local \
                            -r bookmarks \
                            -x bookmarks/tests,bookmarks/tests_e2e \
                            -lll -ii \
                            -f json \
                            -o /reports/bandit.json
                    '''
                }
            }
        }
        stage('Configuration and Secret Scan - Trivy') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        mkdir -p reports

                        docker run --rm \
                            -v "$WORKSPACE:/src:ro" \
                            -w /src \
                            "$TRIVY_IMAGE" fs \
                            --scanners misconfig,secret \
                            --severity HIGH,CRITICAL \
                            --format json \
                            --exit-code 1 . \
                            > reports/trivy-config.json
                    '''
                }
            }
        }
        stage('Build application image') {
            steps {
                sh 'docker buildx build --load -f docker/default.Dockerfile --target linkding -t "$APP_IMAGE" .'
            }
        }
        stage('Image scan - Trivy') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        mkdir -p reports
                        docker save "$APP_IMAGE" -o app-image.tar
                        docker run --rm \
                            -v "$WORKSPACE:/src:ro" \
                            -w /src \
                            "$TRIVY_IMAGE" image \
                            --input app-image.tar \
                            --scanners vuln \
                            --severity CRITICAL \
                            --format json \
                            --exit-code 1 \
                            > reports/trivy-image.json
                    '''
                }
            }
            post {
                always {
                    sh 'rm -f app-image.tar'
                }
            }
        }
        stage('Start application') {
            steps {
                sh '''
                    docker network create "$LAB_NETWORK"
                    docker run -d --name "$APP_CONTAINER" --network "$LAB_NETWORK" "$APP_IMAGE"
                    ready=0
                    for attempt in $(seq 1 30); do
                        if docker exec "$APP_CONTAINER" python -c "import urllib.request;\
                            urllib.request.urlopen('http://127.0.0.1:9090/health', timeout=2)"; then
                            ready=1
                            break
                        fi
                        sleep 2
                    done
                    if [ "$ready" -ne 1 ]; then
                        docker logs "$APP_CONTAINER"
                        exit 1
                    fi
                '''
            }
        }
        stage('DAST - ZAP Baseline') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        mkdir -p reports/zap
                        cp ci/zap-rules.tsv reports/zap/zap-rules.tsv
                    '''

                    script {
                        int status = sh(
                            returnStatus: true,
                            script: '''
                                docker run --rm \
                                    --network "$LAB_NETWORK" \
                                    -v "$WORKSPACE/reports/zap:/zap/wrk:rw" \
                                    ghcr.io/zaproxy/zaproxy:stable \
                                    zap-baseline.py \
                                    -t "http://$APP_CONTAINER:9090" \
                                    -m 1 \
                                    -c zap-rules.tsv \
                                    -r zap.html \
                                    -J zap.json
                            '''
                        )

                        if (status > 2 || status < 0) {
                            error("ZAP execution failed: ${status}")
                        }

                        sh '''
                            test -s reports/zap/zap.json
                            test -s reports/zap/zap.html
                        '''

                        if (status == 1) {
                            error('ZAP security gate failed')
                        }

                        if (status == 2) {
                            unstable('ZAP reported security warnings')
                        }
                    } 
                }     
            }
        }            
    }                 
    post {
        always {
            sh 'docker logs "$APP_CONTAINER" 2>/dev/null || true'
            sh 'docker rm -f "$APP_CONTAINER" 2>/dev/null || true'
            sh 'docker network rm "$LAB_NETWORK" 2>/dev/null || true'
            sh 'docker image rm "$APP_IMAGE" 2>/dev/null || true'
            archiveArtifacts artifacts: 'reports/**/*',
                 allowEmptyArchive: true
        }
    }
}
