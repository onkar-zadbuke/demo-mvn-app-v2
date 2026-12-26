pipeline{

    agent any

    tools{
        maven 'Maven-3.10.3'
        jdk 'Java-21'
    }

    stages{
        stage('Initialize the App'){
            steps{
                
                sh '''
                echo "PATH = $PATH"
                echo "M2_HOME" = "$M2_HOME"
                mvn --version
                '''
            }
        }



        stage('Compile Code'){
            steps{

                sh 'mvn compile'
               
            }

        }
        stage('Build and Package'){
            steps{
                sh 'mvn clean package'
            }
        }
        stage('Run the Application'){
            steps{

                sh 'java -cp target/demomvnappv2-1.0-SNAPSHOT.jar com.demo_mvn_app_v2.io.App'
            }
        }

    }

}