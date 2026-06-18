pipeline {
  agent any
  
  tools {
    gradle 'Gradle'
    jdk 'JDK'
  }
  stages {
    stage('Checkout') {
    steps {
      git 'https://github.com/roopalimule/gradlelab.git'
    }
    }
    stage('Build') {
    steps {
      sh 'gradle build'
    }
    }
  stage('Run') {
  steps{
    sh 'gradle run'
  }
  }
  }
}


