Pipeline {
  agent way
  tools {
    gradle 'Gradle'
  }
  stages {
    stage('Checkout'){
    steps {
      git ''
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


