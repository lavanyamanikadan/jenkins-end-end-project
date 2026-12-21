pipeline {
    agent any
    tools {
        jdk 'java17'
        maven 'Maven3'
    }
  stages{
        stage("Cleanup Workspace"){
                steps {
                cleanWs()
                }
        }

        stage("Checkout from SCM"){
                steps {
                    git branch: 'main',
						credentialsId: 'github',
						url: 'lavanyamanikadan/jenkins-end-end-project.git'
                }
        }

        stage("Build Application"){
            steps {
                sh "mvn clean package"
            }

       }
        
       stage("Test Application"){
           steps {
                 sh "mvn test"
                 }
	          }	
           }
       }
