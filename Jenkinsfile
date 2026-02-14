pipeline {
    agent any

    environment {
        PORT = "3000"
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo "Code checkout handled by Jenkins SCM configuration"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Application') {
            steps {
                sh 'npm run build || echo "No build step required"'
            }
        }

        stage('Stop Previous App') {
            steps {
                sh 'pkill node || true'
            }
        }

        stage('Start Application') {
            steps {
                sh '''
                nohup npm start > app.log 2>&1 &
                '''
            }
        }
    }

    post {
        success {
            echo "Application deployed successfully!"
        }
        failure {
            echo "Build failed!"
        }
    }
}
