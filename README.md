# 🚀 Deploy-to-EKS-Cluster-from-Jenkins-Pipeline  


## :book: Overview of the project

✅ deploy a EKS cluster using eksctl \
✅ Install kubectl and aws-iam-authenticator on a jenkins server \
✅ Create kubeconfig file to connect EKS cluster and add it on jenkins server \
✅ Add AWS credentials on jenkins for AWS account authentication \
✅ Extend and adjust jenkinsfile of the previous CI/CD pipeline to configure connection to EKS cluster


## Technologies Used:
- Kubernetes
- Jenkins
- Linux
- Docker
- AWS EKS

## Deploy a EKS cluster using eksctl from local machine cli 

```bash
$ eksctl create cluster \
$ --name demo-cluster \
$ --version 1.27 \
$ --region eu-central-1 \
$ --nodegroup-name demo-nodes \
$ --node-type t2.micro \
$ --nodes 2 \
$ --nodes-min 1 \
$ --nodes-max 3
```

<img width="393" height="131" alt="image" src="https://github.com/user-attachments/assets/f392fe01-c0a5-4e17-8571-de801505098e" />

- Now that we have created our EKS cluster with a node group we can check the nodes running:

<img width="836" height="71" alt="image" src="https://github.com/user-attachments/assets/ad85588e-073c-4b05-9226-edccc41be299" />

- Once we have our EKS cluster up and running with our nodes available we can work on our jenkins server which was created in a Digital Ocean Droplet:
<img width="1058" height="589" alt="image" src="https://github.com/user-attachments/assets/1cbc928b-94eb-4f7f-a49a-adb04fa29180" />

## Install Kubectl on a jenkins server

-First we need to SSH into our Digital Ocean droplet VM where we have our jenkins-server running
-then we can start by login into our jenkin server via "docker exec" and installing "kubectl" in our server using the curl command-line utility

<img width="705" height="268" alt="image" src="https://github.com/user-attachments/assets/9b2cc873-e3e8-43e2-b4df-5be78a0534f1" />

## Install AWS-IAM-Authenticator on a jenkins server

-Using the curl command line utility download the latest AwS iam authenticator file, change file permission to 755 then install 

<img width="857" height="203" alt="image" src="https://github.com/user-attachments/assets/96c0581f-279c-41df-a649-f33ecaa67730" />

## Create kubeconfig file to connect EKS cluster and add it on jenkins server

- Since we can't create the .kube/config file inside our jenkins server VM because of its running on a lightweight linux image, we need to create the config file in the host vm

<img width="641" height="484" alt="image" src="https://github.com/user-attachments/assets/83787cc6-cf9a-4d5e-bb12-6ca9d424c0ba" />

- Now we need to copy the kube/config file to the jenkins-server container in the home kube/config directory
- we need to log into the jenkins server container and in the home directory create the .kube dir
<img width="417" height="84" alt="image" src="https://github.com/user-attachments/assets/4e8d9554-4f37-4a9d-99f5-341f6bbd392c" />

- now exit and from the host machine copy the config file into the /var/jenkins_home/.kube/ dir  with the following script using docker cp
```bash
$ docker cp config f03dff178402:/var/jenkins_home/.kube/
```

- you can check to make sure the config file is now in the jenkins server containers .kube dir by logging back into the container

## Add AWS credentials on jenkins for AWS account authentication 
- Inside your jenkins-server digital-ocean droplet UI in the browser, we have a multibranch-pipeline for our test java-maven-app

-Here is the repository link clone the repo to your own gitlab account if you wish, the branch for this project is the "deploy-on-k8s":

https://gitlab.com/twn-devops-bootcamp/latest/11-eks/java-maven-app.git

-Now we can add the AWS admin credentials using the information from our local machine, the aws key, and id information is inside our .aws/credentials file

<img width="609" height="396" alt="image" src="https://github.com/user-attachments/assets/1fb60b13-4cbe-4e96-861d-7378619ec070" />

- Now add credentials type Secret text for AWS key ID and access KEY in our Jenkins Server

<img width="468" height="381" alt="image" src="https://github.com/user-attachments/assets/dcc63e4e-43d5-4c52-b4de-ebdeaa4d2337" />

- Repeat the same process for the aws access key 
<img width="461" height="351" alt="image" src="https://github.com/user-attachments/assets/5def53bd-af1c-4c59-901a-6e645974b43a" />

## Adjust Jenkinsfile to configure EKS cluster deployment

-Now we can see that our Jenkinsfile inside our java-maven-app folder has the stages for us to deploy a sample NGINX app to our AWS EKS cluster
-we need the environmental variables from our credentials to allow kubectl to be validated with AWS-IAM-authenticator and make the api calls to deploy the sample NGINX app in our cluster

- Make note of the deploy stage:

<img width="682" height="572" alt="image" src="https://github.com/user-attachments/assets/3f3c89f6-d15a-4c78-8d82-39d876d9c911" />

## Execute jenkins pipeline
-now we can run our pipeline and we have successfully deployed a sample NGINX pod deployment in AWS-eks-cluster through jenkins
<img width="1064" height="508" alt="image" src="https://github.com/user-attachments/assets/c3c136c6-4682-4b61-85dc-4576975973bb" />

- we can confirm our pod is running with kubectl get pod from our local machine thats connected to our AWS eks cluster
<img width="542" height="63" alt="image" src="https://github.com/user-attachments/assets/bffa1271-b533-4555-83c4-580aa0eabbdd" />





