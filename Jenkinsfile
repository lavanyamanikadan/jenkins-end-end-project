pipeline{
      agent{label'Jenkins-agent'}
  tools{
       jdk'java17'
       maven'Maven3'
  }
  stages{
       stage("Cleanup Workspace"){
          steps{
            cleanws{}
          }
    
       }
       
         stage('checkout from SCM'){
           steps{
             git branch:'main',crendatialsid: 'github', url:'https://github.com/lavanyamanikadan/jenkins-end-end-project'
           }
       }         
          stage('Build Applications'){
            steps{
                  sh 'mvn clean package'
            }
          }
         stage('test Application'){
           steps{
               sh 'mvn test'
           }
         }
     }
  }
}
