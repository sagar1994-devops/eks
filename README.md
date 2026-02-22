# Amazon EKS Cluster Setup using eksctl

This project demonstrates how to create a Kubernetes cluster using Amazon Elastic Kubernetes Service (EKS), deploy an application, and expose it using a LoadBalancer.

---

## 📌 Prerequisites

Before starting, ensure you have:

- AWS Account
- EC2 Instance (Amazon Linux 2 recommended)
- IAM user with required permissions:
  - AmazonEKSClusterPolicy
  - AmazonEKSWorkerNodePolicy
  - AmazonEC2FullAccess
  - IAMFullAccess
  - AmazonVPCFullAccess

Recommended EC2 configuration:

- Instance type: t3.medium
- Storage: 20 GB
- Security group: Allow SSH (22)

---

## 🛠 Step 1: Install AWS CLI

Check if installed:

```bash
aws --version
````

Install if missing:

```bash
sudo yum install aws-cli -y
```

Verify:

```bash
aws --version
```

---

## 🔐 Step 2: Configure AWS Credentials

Run:

```bash
aws configure
```

Enter:

```text
AWS Access Key ID:
AWS Secret Access Key:
Region: ap-south-1
Output format: json
```

---

## ⚙️ Step 3: Install kubectl

Download kubectl:

```bash
curl -o kubectl https://s3.us-west-2.amazonaws.com/amazon-eks/latest/bin/linux/amd64/kubectl
```

Make executable:

```bash
chmod +x kubectl
```

Move to system path:

```bash
sudo mv kubectl /usr/local/bin/
```

Verify:

```bash
kubectl version --client
```

---

## ⚙️ Step 4: Install eksctl

Download and install eksctl:

```bash
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar xz
```

Move to system path:

```bash
sudo mv eksctl /usr/local/bin
```

Verify:

```bash
eksctl version
```

---

## 🚀 Step 5: Create EKS Cluster

Run:

```bash
eksctl create cluster \
--name mycluster \
--region ap-south-1 \
--node-type t3.medium \
--nodes 2 \
--nodes-min 1 \
--nodes-max 3
```

This will create:

* EKS Control Plane
* Worker Nodes
* VPC and networking
* Load balancer integration

Cluster creation time: 10–15 minutes

---

## ✅ Step 6: Verify Cluster

Check nodes:

```bash
kubectl get nodes
```

Example output:

```text
NAME              STATUS   ROLES    AGE   VERSION
ip-192-168-x-x   Ready    <none>   5m    v1.29
```

---

## 🌐 Step 7: Deploy Application

Create deployment:

```bash
kubectl create deployment nginx --image=nginx --replicas=3
```

Verify pods:

```bash
kubectl get pods
```

---

## 🌍 Step 8: Expose Application

Expose deployment using LoadBalancer:

```bash
kubectl expose deployment nginx \
--port=80 \
--target-port=80 \
--type=LoadBalancer \
--name=nginx-service
```

Check service:

```bash
kubectl get svc
```

Example output:

```text
NAME            TYPE           CLUSTER-IP      EXTERNAL-IP
nginx-service   LoadBalancer   10.100.x.x     a1b2c3d4.elb.amazonaws.com
```

---

## 🌎 Step 9: Access Application

Open in browser:

```
http://<EXTERNAL-IP>
```

You should see:

```
Welcome to nginx!
```

---

## 🏗 Architecture

```
Internet
   ↓
AWS LoadBalancer (ELB)
   ↓
EKS Worker Nodes
   ↓
Kubernetes Service
   ↓
Pods
```

---

## 💰 Cost Consideration

Approximate cost:

* EKS Control Plane: $0.10/hour
* Worker Nodes (t3.medium): ~$0.0416/hour each

Total estimate: $70–$90/month if running continuously.

---

## 🧹 Cleanup (Important)

Delete cluster to avoid charges:

```bash
eksctl delete cluster --name mycluster --region ap-south-1
```

---

## 📚 Useful Commands

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get svc
```

Check nodes:

```bash
kubectl get nodes
```

---

## 🎯 Learning Outcomes

* Create EKS cluster
* Deploy Kubernetes application
* Expose application using LoadBalancer
* Understand Kubernetes networking in AWS

---

## 👨‍💻 Author

Sagar Misal
DevOps Engineer | Kubernetes | AWS | Docker

---
