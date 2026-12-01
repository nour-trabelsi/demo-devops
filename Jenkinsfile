pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE = 'beestore'
        TAG   = "${BUILD_NUMBER}"
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B verify' // tests + rapport JaCoCo
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarCloud') {
            environment {
                SONAR_TOKEN = credentials('SONAR_TOKEN')
            }
            steps {
                sh '''
                    mvn -B sonar:sonar \
                      -Dsonar.host.url=https://sonarcloud.io \
                      -Dsonar.organization=nour-trabelsi \
                      -Dsonar.projectKey=nour-trabelsi_demo-devops
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -f Dockerfile.multistage -t $IMAGE:$TAG .'
            }
        }

        stage('Docker Push') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_TOKEN'
                )]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker tag $IMAGE:$TAG $DH_USER/$IMAGE:jenkins-$TAG
                        docker push $DH_USER/$IMAGE:jenkins-$TAG
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline terminé avec succès'
        }
        failure {
            echo "Pipeline en échec : ouvrez le journal de l'étape en rouge"
        }
    }
}