# Welcome to the multiplyapp wiki 
This project is created using:

[Java Development Kit (JDK)](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) version 1.8.

[Apache Maven 3.6.3](https://maven.apache.org/)

[Visual Studio Code](https://code.visualstudio.com/) editor

The docker image created from this app could be found in [Docker Hub repository](https://hub.docker.com/repository/docker/energyuktc/multiplyapp) . Every push to this repository triggers a new image build.

## Project description
This project provides a REST api for multiplying very large integers.

### How to use
Send GET request to http://{hostname}:{port}/multiply

Query parameters:
* operand1 - Negative or positive number without fractions
* operand2 - Negative or positive number without fractions

If value for operand1 or operand2 is not specified a default value 0 is used.

If multiplication is successful you will receive JSON object in the response body with "result" property containing the result of the operation.

If some of the operands are not in correct format you will receive Http Status 400 and JSON object in the response body with "errorMessage" property containing the error message.

### Example
Request:

GET http://localhost:8080/multiply?operand1=2&operand2=3

Response:

`{
    "result": "6"
}`


Request:

GET http://localhost:8080/multiply?operand1=2&operand2=a

Response:

`{
    "errorMessage": "Illegal format..Please specify correct number values for operand1 and operand2 parameters."
}`

Request:

GET http://localhost:8080/multiply?operand1=2

Response:

`{
    "result": "0"
}`

## Prerequisites for building the project
You need to install [Docker Desktop](https://docs.docker.com/)

### How to build
Clone the project. Go to multiply-app project folder and run:
>docker build --rm -f "Dockerfile" -t energyuktc/multiplyapp:latest "."

To update the image in Docker Hub run: 
>docker push energyuktc/multiplyapp:latest

## Deploy the project in Kubernetes cluster
You need to install Kubernetes command-line tool [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl) in order to run commands against Kubernetes clusters.

### Deployment on a local Kubernetes environment - Minikube
Install Minikube following the [instructions](https://kubernetes.io/docs/tasks/tools/install-minikube/). After that leave the cluster running.
To verify that kubectl communicates correctly with the cluster run 
>kubectl cluster-info

You should receive result similar to this:

> Kubernetes master is running at https://172.17.136.221:8443

> KubeDNS is running at https://172.17.136.221:8443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

> To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.

Go to multiply-app project folder and execute:

>kubectl apply -f deployment.yaml

To verify the deployment run
>kubectl get all

You will receive information about the cluster deployments , services and pods.
After that run the below command in order to make the service accessible from outside:
>minikube service multiplyapp

This command will start the browser, opening {hostname}:{port}. This is the address of the hosted service.
You can verify that the application is running by executing 
>curl "{hostname}:{port}/multiply?operand1=2&operand2=15"

You should receive:

{"result":"30"}

### Deployment on Google Cloud Platform
Follow the instruction to install [Google Cloud CLI](https://cloud.google.com/sdk/docs/) - gcloud

You will need Google Cloud account with billing enabled.Create a new project in Google cloud platform - https://console.cloud.google.com/

When the project is created, open the project dashboard and from navigation menu click on Kubernetes Engine.You will be asked to enable billing for this project.

Click Create Cluster.Select zone us-central1-a. Machine type: n1-standard-1 (2 vCPU, 3.75 GB memory) and click Create.

On your local machine run:

>gcloud init.

When the cluster is ready run:
>gcloud container clusters get-credentials {clusterName} --zone us-central1-a --project {projectId}

>kubectl create clusterrolebinding cluster-admin-binding --clusterrole=cluster-admin --user={useraccount}

In another terminal go to multiply-app project directory.
Execute:
>kubectl config current-context

to ensure that gcp is your current context.

If not execute:

>kubectl config use-context gke_multiply-app-268317_us-central1-a_standard-cluster-2 ( or whatever is the name of GKE context )

To deploy the project to GKE execute:

>kubectl apply -f deployment-gcp.yaml

After that run :
>kubectl get services

Under EXTERNAL-IP, you should see the external IP address of your kubernetes service.
Use it to access the REST Api.

In order to check that the pods are running , execute:

>kubectl get pods

If the pod is not in ready state , wait until the status become Running.







 