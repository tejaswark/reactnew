pipeline {
   agent any
   stages {
       stage('Checkout') {
           steps {
               // Pull code from GitHub
               git branch: 'main', url: 'https://github.com/karriGopichand/web-react.git'
           }
       }
       stage('Hello World') {
           steps {
               echo 'Hello World'
           }
       }
   }
}
