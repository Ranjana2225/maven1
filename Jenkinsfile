pipeline{
  agent any
  tools{
    maven 'Maven'
  }
  stages{
    stage('Checkout'){
      steps{
      git 'https://github.com/Ranjana2225/maven1.git'
    }
  }
  stage('Build'){
    steps{
      sh 'mvn compile'
    }
  }
  stage('Test'){
    steps{
      sh 'mvn test'
    }
  }
  stage('Package'){
    steps{
      sh 'mvn package'
    }
  }
}
}
  
