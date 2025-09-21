pipeline {
    agent any
    environment {
        PATH = "/opt/maven/bin:$PATH"
    }
    stages {
        stage('git clone') {
            steps {
                git url: 'https://github.com/kavitha1598/war-web-project.git', branch: 'master'
            }
        }
        stage('build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
  }


