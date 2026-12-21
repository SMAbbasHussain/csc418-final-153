pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        REG_NO         = 'SP23-BSE-153'
        APP_PORT       = '8153'
        IMAGE_NAME     = 'shopcalc-153'
        CONTAINER_NAME = 'shopcalc-153'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('Approve') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: "Approve deployment of ${IMAGE_NAME}:${BUILD_NUMBER} to port ${APP_PORT}?", ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      -p ${APP_PORT}:8080 \
                      -e REG_NO=${REG_NO} \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                """
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    echo "Waiting for shopcalc-153 on port 8153..."
                    for i in $(seq 1 15); do
                        if curl -sf http://localhost:8153/health > /dev/null; then
                            break
                        fi
                        sleep 1
                    done

                    curl -sf http://localhost:8153/
                    RES1=$(curl -sf "http://localhost:8153/score?x=5" | tr -d '[:space:]')
                    RES2=$(curl -sf "http://localhost:8153/score?x=10" | tr -d '[:space:]')
                    echo "score(5) = ${RES1} (expected 20)"
                    echo "score(10) = ${RES2} (expected 30)"

                    if [ "${RES1}" != "20" ] || [ "${RES2}" != "30" ]; then
                        echo "SMOKE TEST FAILED!"
                        exit 1
                    fi
                    echo "SMOKE TEST PASSED!"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -af'
        }
        success {
            echo "PIPELINE SUCCEEDED: ${IMAGE_NAME}:${BUILD_NUMBER} is live on port ${APP_PORT} and passed all smoke tests."
        }
        failure {
            echo "PIPELINE FAILED: Build #${BUILD_NUMBER} failed. Inspect the failed stage and JUnit report."
        }
    }
}