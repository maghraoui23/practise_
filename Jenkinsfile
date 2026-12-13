pipeline {
  agent any
  environment {
  IMAGE = 'maghraoui/practise'   // use your namespace/repo
  TAG   = "${env.BUILD_NUMBER}" // easy, unique tag per run
}

  stages {
    stage('checkout') {
      steps {
        git branch: 'main', credentialsId: 'github_crid', poll: false,
        url: 'https://github.com/maghraoui23/practise_'
      }
    }
    stage('build') {
      steps {
        sh 'docker build -t "$IMAGE:$TAG" -t "$IMAGE:latest" .'
      }
    }
    stage('push') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'docker_jenkins',
                passwordVariable: 'DOCKERHUB_PASSWD',
                usernameVariable: 'DOCKERHUB_USER'
            )
        ]) {
            sh '''
                echo "$DOCKERHUB_PASSWD" | docker login -u "$DOCKERHUB_USER" --password-stdin
            '''
        }

        sh 'docker push "$IMAGE:$TAG"'
        sh 'docker push "$IMAGE:latest"'
    }
}
    stage('deploy') {
      steps {
        sh 'docker pull "$IMAGE:$TAG"'
        sh 'docker rm -f cwvj-flask || true'
        sh 'docker run -d --name cwvj-flask -p 5000:5000 "$IMAGE:$TAG"'
        sh '''
      cat > deploy-info-$BUILD_NUMBER.txt <<EOF
build: $BUILD_NUMBER
image: $IMAGE:$TAG
commit: ${GIT_COMMIT}
branch: $GIT_BRANCH
time: $(date -u +"%Y-%m-%dT%H:%M:%SZ")
url: $BUILD_URL
EOF
    '''

    archiveArtifacts artifacts: "deploy-info-${BUILD_NUMBER}.txt", fingerprint: true
      }
    }
    stage('test') {
      steps {
        sh 'sleep 2; curl -s http://localhost:5000 || true'
      }
    }
    stage('cleanup') {
      steps {
        cleanWs()
      }
    }
     
  }
 

  post {
  success { echo "Build ${env.BUILD_NUMBER} succeeded" }
  failure { echo "Build ${env.BUILD_NUMBER} failed" }
  always  { echo "Build ${env.BUILD_NUMBER} finished" }
}
}
