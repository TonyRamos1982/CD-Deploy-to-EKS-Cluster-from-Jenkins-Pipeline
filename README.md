# 🚀 CD-Deploy-to-EKS-Cluster-from-Jenkins-Pipeline  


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

## Overview of the Boutique Microservices Application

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
