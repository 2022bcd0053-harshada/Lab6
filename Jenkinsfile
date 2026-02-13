pipeline {
    agent any

    environment {
        BEST_ACCURACY = credentials('best-accuracy')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Python Virtual Environment') {
            steps {
                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
                pip install notebook nbconvert
                '''
            }
        }

        stage('Train Model') {
            steps {
                sh '''
                . venv/bin/activate
                jupyter nbconvert --to notebook --execute mlops_lab6.ipynb
                '''
            }
        }

        stage('Read Accuracy') {
            steps {
                script {
                    def metrics = readJSON file: 'app/artifacts/metrics.json'
                    env.CURRENT_ACCURACY = metrics.accuracy.toString()
                    echo "Current Accuracy: ${env.CURRENT_ACCURACY}"
                }
            }
        }

        stage('Compare Accuracy') {
            steps {
                script {
                    if (env.CURRENT_ACCURACY.toFloat() > env.BEST_ACCURACY.toFloat()) {
                        env.MODEL_IMPROVED = "true"
                        echo "Model improved!"
                    } else {
                        env.MODEL_IMPROVED = "false"
                        echo "Model did not improve."
                    }
                }
            }
        }

        stage('Build Docker Image') {
            when {
                expression { env.MODEL_IMPROVED == "true" }
            }
            steps {
                script {
                    docker.build("2022bcd0053harshada/mlops-lab6:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Push Docker Image') {
            when {
                expression { env.MODEL_IMPROVED == "true" }
            }
            steps {
                script {
                    docker.withRegistry('', 'dockerhub-creds') {
                        docker.image("2022bcd0053harshada/mlops-lab6:${env.BUILD_NUMBER}").push()
                        docker.image("2022bcd0053harshada/mlops-lab6:${env.BUILD_NUMBER}").push("latest")
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'app/artifacts/**', fingerprint: true
        }
    }
}
