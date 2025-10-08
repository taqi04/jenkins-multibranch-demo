pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building branch ${env.BRANCH_NAME}"
                sh 'echo Building project...'
            }
        }
        stage('Test') {
            steps {
                echo "Testing branch ${env.BRANCH_NAME}"
                sh 'echo Running tests...'
            }
        }
    }

    post {
        success {
            echo 'Build sukses!'
            sh """
            curl -H "Content-Type: application/json" \
                 -X POST \
                 -d '{"content": "✅ Build sukses di branch ${env.BRANCH_NAME}"}' \
                 https://discord.com/api/webhooks/1425327116953718814/_gr7RhtCDTYVmL8RnI979RrkEBfKDh3UGzf2AQljlMXMOar59eGAnudtuyzNE6q-8Qk7
            """
        }
        failure {
            echo 'Build gagal!'
            sh """
            curl -H "Content-Type: application/json" \
                 -X POST \
                 -d '{"content": "❌ Build gagal di branch ${env.BRANCH_NAME}"}' \
                 https://discord.com/api/webhooks/PASTE_WEBHOOK_URL_DISINI
            """
        }
    }
}
