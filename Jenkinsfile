pipeline {
  agent any
  
  tools {
    gradle 'Gradle'
  }
  stages {
    stage('Checkout'){
    steps {
      git 'https://github.com/roopalimule/gradlelab.git'
    }
    }
    stage('build'){
    steps {
      sh 'gradle build'
    }
    }
  stage('Run'){
  steps{
    sh 'gradle run'
  }
  }
  }
}


