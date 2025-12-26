pipeline {
    agent any

    tools {
        jdk 'java17'
        maven 'maven3'
    }

    environment {
        SONARQUBE_SERVER = 'sonarqube-server'
        NEXUS_URL = 'http://<pipeline {
    agent any

    tools {
        jdk 'java17'
        maven 'maven3'
    }

    environment {
        SONARQUBE_SERVER = 'sonarqube-server'
        NEXUS_URL = 'http://<172.31.14.124>:8081'
        NEXUS_REPO = 'maven-snapshort'
        ARTIFACT_NAME = 'myapp'
        TOMCAT_HOST = '<TOMCAT_IP>'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/your-repo/project.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    sh """
                    mvn clean verify sonar:sonar \
                    -Dsonar.projectKey=myapp \
                    -Dsonar.qualitygate.wait=true
                    """
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Upload to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh """
                    mvn deploy \
                    -DskipTests \
                    -Dnexus.username=$NEXUS_USER \
                    -Dnexus.password=$NEXUS_PASS
                    """
                }
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sshagent(['tomcat-ssh']) {
                    sh """
                    scp target/${ARTIFACT_NAME}.war \
                    ubuntu@${TOMCAT_HOST}:/var/lib/tomcat9/webapps/
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Deployment Successful 🎉"
        }
        failure {
            echo "Pipeline Failed ❌"
        }
    }
}
>:8081'
        NEXUS_REPO = 'maven-releases'
        ARTIFACT_NAME = 'myapp'
        TOMCAT_HOST = '<TOMCAT_IP>'
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Theertha12345/maven-projects.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    sh """
                    mvn clean verify sonar:sonar \
                    -Dsonar.projectKey=myapp \
                    -Dsonar.qualitygate.wait=true
                    """
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Upload to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh """
                    mvn deploy \
                    -DskipTests \
                    -Dnexus.username=$NEXUS_USER \
                    -Dnexus.password=$NEXUS_PASS
                    """
                }
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sshagent(['tomcat-ssh']) {
                    sh """
                    scp target/${ARTIFACT_NAME}.war \
                    ubuntu@${TOMCAT_HOST}:/var/lib/tomcat9/webapps/
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Deployment Successful 🎉"
        }
        failure {
            echo "Pipeline Failed ❌"
        }
    }
}
