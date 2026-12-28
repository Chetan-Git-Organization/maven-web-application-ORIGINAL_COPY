node
{
 def mvnHome = tool 'Maven-3.10.3'
properties([buildDiscarder(logRotator(artifactDaysToKeepStr: '', artifactNumToKeepStr: '9', daysToKeepStr: '', numToKeepStr: '9')), pipelineTriggers([pollSCM('* * * * *')])])



stage ('git check out code')   
{
git credentialsId: 'f2fbafe2-5e58-4a13-97c0-537d909ae6eb', url: 'https://github.com/Chetan-Git-Organization/maven-web-application-ORIGINAL_COPY.git'
}    



stage ('maven build')
{
sh "${mvnHome}/bin/mvn clean package"
}   


stage ('execute sonar report')
{
sh "${mvnHome}/bin/mvn sonar:sonar"
}   


stage ('upload artifact into nexus repo')
{
sh "${mvnHome}/bin/mvn deploy"
} 



stage ('deploy Application into tomcat')
{
sshagent(credentials: ['TomcatServerPrivateKey'], executable: '') 
{
 sh "scp -o StrictHostKeyChecking=no target/maven-web-application.war tomcat@192.168.50.5:/opt/apache-tomcat-9.0.37/webapps/"   
}
}



stage ('Send Email Notification to StakeHolders') 
{
emailext body: 'build executed success ', subject: 'build result', to: 'chetan.devops9@gmail.com'
 }





} 




