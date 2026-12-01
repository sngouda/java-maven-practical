pipeline{
   agent any

     stages{
       stage("checkout"){

          steps{
            echo "Source code checkout completed"
}
}

     stage ("Verify Environment"){
       steps{
         sh 'java -version'
         sh 'git --version'
         sh 'mvn -version'
}
}

     stage("Build"){
       steps{
           sh 'mvn clean compile'
}
}

     stage("test"){
       steps{
         sh 'mvn test'
}
}

     stage("package"){
       steps{
         sh 'mvn package -DskipTests'
}
}
     

 }

post{
   success{
     echo ("CI pipeline completed successfully")
    }

    failure{
      echo " CI pipeline failed"
    }

    always{
       echo "Pipeline execution finished"
     }
}
}
