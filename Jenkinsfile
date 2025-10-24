pipeline {
  agent any
  stages {
    stage('stage1') {
      parallel {
        stage('stage1') {
          steps {
            sh 'pwd > /tmp/workdir'
          }
        }

        stage('job12') {
          steps {
            sh '''date > /tmp/date
'''
          }
        }

      }
    }

    stage('stage2') {
      steps {
        sh 'cat /tmp/date /tmp/workdir'
      }
    }

    stage('final') {
      steps {
        sh 'echo "done"'
      }
    }

  }
}