pipeline{
  agent any

  stages{
    stage("build"){
      steps{
        echo 'buliding the application...'
      }
    }

    stage("test"){
      steps{
        echo 'testing the application...'
        error 'force failure'
      }
    }

    stage("deploy"){
      steps{
        echo 'deploying the application...'
      }
    }
  }
  post{
    always{
      echo 'executed always...'
    }
    success{
      echo 'executed on success...'
    }
    failure{
      echo 'executed on failure...'
    }
  }
}
