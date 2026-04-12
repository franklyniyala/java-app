pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', 
                url: 'https://github.com/franklyniyala/java-app.git'
            }
        }
        
        stage ('Run SonarCloud Analysis') {
            steps {
                withCredentials([string(credentialsId: 'SONAR_TOKEN', variable: 'SONAR_TOKEN')]) {
                    sh '''
                    mvn clean verify sonar:sonar \
                    -Dsonar.login=$SONAR_TOKEN \
                    -Dsonar.projectKey=frank-org_my-java-app \
                    -Dsonar.organization=frank-org \
                    -Dsonar.host.url=https://sonarcloud.io \
                    '''
                }
            }
        }

        stage('Build Java Application') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Snyk Scan') {
            tools {
                jdk 'jdk17'
                maven 'maven3'
            }
            environment{
                SNYK_TOKEN = credentials('SNYK_TOKEN')
            }
            steps {
                dir("${WORKSPACE}") {
                    sh '''
                        curl -Lo snyk https://static.snyk.io/cli/latest/snyk-linux
                        chmod +x snyk
                        ./snyk auth --auth-type=token $SNYK_TOKEN
                        chmod +x mvnw
                        ./mvnw dependency:tree -DoutputType=dot
                        ./snyk test --all-projects --severity-threshold=medium || true
                    '''
                }
            }
        }


        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ekenefranklyn/my-java-app:v1 .'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'DOCKER_LOGIN',
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD'
                )]) {
                    sh '''
                        echo $PASSWORD | docker login -u $USERNAME --password-stdin
                        '''
                }
            }
        }
        stage('Push Docker Image') {
            steps  {
                    sh '''
                        docker push ekenefranklyn/my-java-app:v1
                    '''
                }
            }
        stage ('Deploy Application') {
            steps {
                sh '''
                    docker stop my-java-app || true
                    docker rm my-java-app || true
                    docker run -d --name my-java-app -p 8081:8080 ekenefranklyn/my-java-app:v1
                    '''
            }
        }

        
    }

        post {
        success {
            echo '✅ Build and Docker image-push successful'
        }
        failure {
            echo '❌ Build failed. Check the logs for details.'
        }
    }
}

    

