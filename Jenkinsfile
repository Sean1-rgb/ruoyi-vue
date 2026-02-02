pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '1'))
    }

    environment {
        COMPOSE_FILE = 'docker-compose.ruoyi.yml'
    }

    stages {
        stage('检出代码') {
            steps {
                checkout scm
                echo '若依代码检出完成'
            }
        }

        stage('构建并部署') {
            steps {
                script {
                    echo '使用 Docker Compose 构建镜像并启动（内含 Maven/Node 构建）...'
                    sh """
                        docker compose -f ${COMPOSE_FILE} build --no-cache
                        docker compose -f ${COMPOSE_FILE} up -d
                    """
                }
            }
        }
    }

    post {
        success {
            echo '若依部署成功！'
            echo '前端: http://localhost:80'
            echo '后端: http://localhost:8080'
        }
        failure {
            echo '若依部署失败，请查看日志'
        }
        always {
            deleteDir()
        }
    }
}
