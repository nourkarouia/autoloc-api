pipeline {
    agent any

    tools {
        maven 'M3'
        jdk 'JDK21'
    }

    stages {
        stage('GIT') {
            steps {
                checkout scm
            }
        }

        stage('Tests') {
            steps {
                echo 'Tests unitaires: non introduits pour le moment'
            }
        }

       stage('SonarQube') {
    steps {
        withSonarQubeEnv('SonarQube') {
            sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar -DskipTests -Dsonar.projectKey=autoloc-api -Dsonar.projectName=autoloc-api'
        }
    }
}

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
    }
}
