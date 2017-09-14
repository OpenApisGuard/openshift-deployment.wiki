## Overview
This tutorial will walk you through on how to deploy WAR file from your local machine to Openshift online 3 and setup Tomcat and MySQL services in separate Kubernetes pods
 
## Deploy WAR file to Tomcat docker in Openshift online 3
### Prerequisites:
1. Sign up and login to Openshift online 3
2. Create a project
3. Install oc client locally
4. Login to Openshift online 3 with email and password
* oc login https://api.starter-us-<COAST>-<NUM>.openshift.com:443

### Deployment steps:
1. Create a new Tomcat service <SERVICE_NAME>
* oc new-build jboss-webserver30-tomcat8-openshift --name=<SERVICE_NAME> --binary=true
2. On local macahine
* Create new directories <PROJ_DIR_NAME>/deployments
* Rename helloWorld.war to ROOT.war and put it under <PROJ_DIR_NAME>/deployments/ROOT.war
* cd <PROJ_DIR_NAME>
3. Create docker image 
* oc start-build connect --from-dir=. --follow=true --wait=true
4. Create Openshift application
* oc new-app <SERVICE_NAME>
5. Create a route so that you will have a public URL to access your app
* oc expose service <SERVICE_NAME>
6. After Kubernetes pod is created and Tomcat docker container started, you can view logs or go to online terminal by clicking on the pod image
7. It will take a minute or less for the route (public URL) to be accessible 