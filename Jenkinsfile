pipeline {
    agent any
    environment {
        // Déclare la variable VERSION ici pour qu'elle soit accessible partout
        VERSION = "V-4.${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/master']],
                    extensions: [],
                    userRemoteConfigs: [[
                        url: 'https://github.com/SKGE93/HelloWorldMaven.git',
                        credentialsId: 'toto'
                    ]]
                ])
            }
        }
        stage('Build with Maven') {
            steps {
                sh "mvn clean install"
            }
        }
    }
    post {
        success {
            echo "Tu as réussi ton build, mais prends pas la confiance ! Création du Git tag ${VERSION}"
            script {
                // Configuration git
                sh """
                    git config user.email "jenkins@example.com"
                    git config user.name "Jenkins"
                    git tag ${VERSION}
                """
                // Pousse le tag vers le dépôt distant
                withCredentials([usernamePassword(
                    credentialsId: 'toto',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_PASSWORD'
                )]) {
                    sh """
                        git push https://${GIT_USERNAME}:${GIT_PASSWORD}@github.com/SKGE93/HelloWorldMaven.git ${VERSION}
                    """
                }
            }
        }
        failure {
            echo "Bruh, t'as échoué..."
        }
    }
}
