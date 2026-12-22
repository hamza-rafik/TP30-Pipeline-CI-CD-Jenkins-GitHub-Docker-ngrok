pipeline {
    agent any
    tools {
        maven 'maven'
    }
    triggers {
        githubPush()
    }
    stages {
        stage('Git Clone') {
            steps {
                script {
                    checkout([$class: 'GitSCM',
                        branches: [[name: 'main']],
                        userRemoteConfigs: [[url: 'https://github.com/hamza-rafik/TP30-Pipeline-CI-CD-Jenkins-GitHub-Docker-ngrok.git']]
                    ])
                }
            }
        }
        stage('Build') {
            steps {
                dir('POV-JAVA') {
                    bat 'mvn clean install'
                }
            }
        }
        stage('Create Docker Image') {
            steps {
                dir('POV-JAVA') {
                    bat 'docker build -t lachgar/pos .'
                }
            }
        }
        stage('Run') {
            steps {
                script {
                    bat 'docker run --name test-pos -d -p 8585:8282 lachgar/pos'
                }
            }
        }
    }
}
