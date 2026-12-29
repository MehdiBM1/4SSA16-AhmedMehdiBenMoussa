pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'JAVA_HOME'
    }

    environment {
        SONAR_HOST_URL = 'http://192.168.33.10:9000'
    }

    stages {
        stage('GIT') {
            steps {
                echo "1. Récupérer le code source depuis GitHub..."
                git branch: 'main', url: 'https://github.com/MehdiBM1/4SSA16-AhmedMehdiBenMoussa.git'
            }
        }

        stage('Clean') {
            steps {
                echo "2. Compiler le projet avec Maven..."
                dir('backend') {
                    sh 'mvn clean'
                }
            }
        }

        stage('Build') {
            steps {
                echo "2. Compiler le projet avec Maven..."
                dir('backend') {
                    sh 'mvn compile'
                }
            }
        }

        stage('Tests') {
            steps {
                echo "3. Exécuter les tests unitaires..."
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }

        stage('SonarQube') {
            steps {
                echo "4. Lancer l'analyse avec SonarQube..."
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=mon-projet-spring'
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                echo "5. Vérifier le résultat du Quality Gate..."
                timeout(time: 3, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                echo "6. Construire le livrable..."
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline terminé avec succès !'
        }
        failure {
            echo '❌ Le pipeline a échoué. Vérifiez les logs.'
        }
    }
}
