# Welcome to the multiplyapp wiki 
This project is created using:

[Java Development Kit (JDK)](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) version 1.8.

[Apache Maven 3.6.3](https://maven.apache.org/)

[Visual Studio Code](https://code.visualstudio.com/) editor

Every push to this repository automatically updates the [Docker Hub repository](https://hub.docker.com/repository/docker/energyuktc/multiplyapp)  
## Project description
This project provides a REST api for multiplying very large integers.

### How to use
Send GET request to http://{hostname}:{port}/multiply

Query parameters:
* operand1 - Negative or positive number
* operand2 - Negative or positive number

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

## Prerequisites for building the project
You need to install [Docker Desktop](https://docs.docker.com/)

### How to build
Clone the project. Go to multiply-app project folder and run:
>docker build --rm -f "Dockerfile" -t energyuktc/multiplyapp:latest "."

To update the image in Docker Hub run: 
>docker push energyuktc/multiplyapp:latest

## Deploy the project in Kubernetes cluster
You need to install Kubernetes command-line tool [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl) in order to run commands against Kubernetes clusters





 