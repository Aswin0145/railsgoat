pipeline {
  agent any
  stages {
    stage('prerequisites check') {
      steps {
        sh '''
        echo "--- Checking Python & Pip Readiness ---"
        python3 --version
        pip3 --version
        echo "--- Checking VENV Readiness ---"
        # This will fail the build immediately if venv is missing
        python3 -m venv --help > /dev/null && echo "venv module is present"
        echo "--- Checking Docker Readiness ---"
        docker ps
        '''
      }
    }
    stage('install essential for boman') {
      steps {
        sh '''
        python3 -m venv /opt/boman-env
        . /opt/boman-env/bin/activate
        pip install --no-cache-dir --upgrade boman-cli
        which boman-cli
        '''
      }
    }
    stage('Bomanai QA') {
      steps {
        sh '''
          pip install --no-cache-dir --upgrade boman-cli
          boman-cli -a run -at bf4f903c-7d61-4be0-afe9-9c2a5dfaed38 -ct 41bb9111-e57f-43d9-aa15-8c2e751ddb36 -std True -nrm True
        '''
      }
    }
  }
}
