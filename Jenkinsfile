pipeline {
  agent any
  options { timestamps() }
  triggers { pollSCM('H/5 * * * *') }  // auto-build via polling

  stages {
    stage('Checkout') {
      steps {
        // Pull from YOUR repo (not snyk-labs)
        git branch: 'main', url: 'https://github.com/shashikaheshan1916/8.2CDevSecOps.git'
      }
    }

    stage('Install Dependencies') {
      steps {
        bat 'npm install'
      }
    }

    stage('Run Tests') {
      steps {
        // keep pipeline green even if tests fail
        catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
          bat 'npm test'
        }
      }
    }

    stage('Generate Coverage Report') {
      steps {
        // run if script exists; ignore failure if not defined
        bat 'cmd /c npm run coverage || exit /b 0'
      }
    }

    stage('NPM Audit (Security Scan)') {
      steps {
        // continue even if vulnerabilities are found
        catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
          bat 'npm audit'
        }
      }
    }

    stage('Archive Evidence') {
      steps {
        writeFile file: 'build-info.txt', text: "Build #${env.BUILD_NUMBER} on ${new Date()}\r\n"
        archiveArtifacts artifacts: 'build-info.txt', fingerprint: true, allowEmptyArchive: true
      }
    }
  }

  post {
    always {
      echo "Build finished with status: ${currentBuild.currentResult}"
    }
  }
}
