# Complete Guide to eksctl for Beginners

This guide is written for someone who has used minikube and kubectl before. You'll find many parallels between minikube and eksctl, but also important differences since EKS runs on AWS instead of locally.

## Table of Contents

1. [Understanding the Difference](#1-understanding-the-difference)
2. [Prerequisites](#2-prerequisites)
3. [Configure AWS Credentials](#3-configure-aws-credentials)
4. [Verify eksctl Installation](#4-verify-eksctl-installation)
5. [Create Your First EKS Cluster](#5-create-your-first-eks-cluster)
6. [Configure kubectl for EKS](#6-configure-kubectl-for-eks)
7. [Deploy Applications to EKS](#7-deploy-applications-to-eks)
8. [Common Operations](#8-common-operations)
9. [Clean Up](#9-clean-up)

---

## 1. Understanding the Difference

| Aspect | minikube | eksctl (EKS) |
|--------|----------|--------------|
| **Infrastructure** | Runs locally (VM/Docker) | Runs on AWS cloud |
| **Control Plane** | You manage it | AWS manages it (no head node) |
| **Nodes** | Single node by default | Managed node groups |
| **Cost** | Free (local resources) | Pay per hour for worker nodes |
| **Setup Time** | Minutes | 10-20 minutes |
| **Authentication** | No extra auth needed | AWS IAM authentication |
| ** kubectl** | Works out of the box | Needs kubeconfig update |

### Key Concepts

- **Control Plane**: AWS manages the Kubernetes master nodes. You don't see them.
- **Node Groups**: Groups of EC2 instances that run your workloads
- **VPC**: EKS creates its own Virtual Private Cloud or uses an existing one
- **IAM**: Identity and Access Management for AWS services
- **Fargate**: Serverless option (we'll cover this in an advanced guide)

---

## 2. Prerequisites

Before using eksctl, ensure you have:

### 2.1 AWS Account

- Sign up at [aws.amazon.com](https://aws.amazon.com)
- Note your AWS account ID

### 2.2 AWS CLI (Required)

```bash
# Check if installed
aws --version

# Install if not (Linux/macOS)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### 2.3 kubectl (You Already Have This!)

```bash
# Verify
kubectl version --client

# If not installed, install it
# On Arch Linux
sudo pacman -S kubectl

# Or using curl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

---

## 3. Configure AWS Credentials

This is the most important step. eksctl needs AWS credentials to create resources.

### 3.1 Create IAM User (Recommended)

1. Go to AWS Console → IAM → Users → Add User
2. Username: `eks-admin`
3. Access type: Programmatic access
4. Attach policies:
   - `AmazonEKSClusterPolicy`
   - `AmazonEKSWorkerNodePolicy`
   - `AmazonEKS_CNI_Policy`
   - `AmazonEC2ContainerRegistryReadOnly`
   - Or simply use `AdministratorAccess` (for learning)
5. Save the Access Key ID and Secret Access Key

### 3.2 Configure AWS CLI

```bash
aws configure
```

Enter your credentials:

```
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-east-1
Default output format [None]: json
```

### 2.3 Verify Credentials

```bash
aws sts get-caller-identity
```

You should see something like:

```json
{
    "UserId": "AIDAI23XYZEXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/eks-admin"
}
```

---

## 4. Verify eksctl Installation

Since you installed via AUR, verify it works:

```bash
# Check version
eksctl version

# Get help
eksctl get cluster
```

Expected output shows version number (e.g., `0.192.0`)

---

## 5. Create Your First EKS Cluster

### 5.1 Simple Cluster Creation

This is the simplest way to create a cluster (similar to `minikube start`):

```bash
eksctl create cluster \
  --name initial \
  --region ap-south-1 \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 4
```

**What this does:**
- Creates a new VPC for the cluster
- Sets up the EKS control plane (managed by AWS)
- Creates a node group with 2 t3.medium instances
- Configures all necessary IAM roles and security groups
- Updates your kubeconfig

**Wait time:** 10-15 minutes for first creation

### 5.2 Using Existing VPC (Optional)

If you want to use an existing VPC:

```bash
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --vpc-id vpc-0abcdef1234567890 \
  --subnet-ids subnet-1,subnet-2,subnet-3 \
  --node-type t3.medium \
  --nodes 2
```

### 5.3 Check Cluster Status

```bash
# List cluster
eksctl get cluster

# Describe cluster details
eksctl get cluster --name my-first-cluster --region us-east-1
```

---

## 6. Configure kubectl for EKS

### 6.1 Automatic Configuration

When you create a cluster with eksctl, it automatically updates your kubeconfig:

```bash
# Verify kubeconfig
kubectl config get-contexts
```

You should see something like:
```
CURRENT   NAME                                                   CLUSTER                                                AUTHINFO                                                     NAMESPACE
*         your-username@my-first-cluster.us-east-1.eksctl.io   my-first-cluster.us-east-1.eksctl.io   your-username@my-first-cluster.us-east-1.eksctl.io
```

### 6.2 Manual kubeconfig Update

If you need to update manually:

```bash
# Update kubeconfig
aws eks update-kubeconfig --name my-first-cluster --region us-east-1
```

### 6.3 Verify Connection

```bash
# Check cluster info (like `kubectl cluster-info`)
kubectl cluster-info

# Check nodes (like `kubectl get nodes`)
kubectl get nodes
```

You should see your worker nodes in `Ready` state.

---

## 7. Deploy Applications to EKS

Deploying applications works exactly like minikube! Let's deploy a simple nginx app.

### 7.1 Create a Deployment

```bash
kubectl create deployment nginx --image=nginx
```

Or the explicit way:

```bash
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
EOF
```

### 7.2 Check Deployment Status

```bash
# Get pods
kubectl get pods

# Get deployments
kubectl get deployments

# Get all resources
kubectl get all
```

### 7.3 Create a Service (LoadBalancer)

In EKS, you can create an AWS LoadBalancer automatically:

```bash
kubectl expose deployment nginx --port=80 --type=LoadBalancer
```

Check the service:

```bash
kubectl get services
```

After a minute or two, you'll see an external URL (AWS ELB) in the `EXTERNAL-IP` column.

### 7.4 Access Your Application

```bash
# Get the URL
kubectl get service nginx -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Curl it
curl http://<YOUR-LOADBALANCER-URL>
```

---

## 8. Common Operations

### 8.1 Scaling Nodes

```bash
# Scale node group
eksctl scale nodegroup --cluster=my-first-cluster --nodes=3 --nodes-min=1 --nodes-max=5
```

### 8.2 Adding a New Node Group

```bash
eksctl create nodegroup \
  --cluster=my-first-cluster \
  --region=us-east-1 \
  --name=spot-nodes \
  --node-type=t3.small \
  --nodes=3 \
  --spot
```

### 8.3 SSH into Nodes

```bash
# SSH to a node (for debugging)
eksctl get nodegroup --cluster=my-first-cluster --region=us-east-1
```

You'll need the key pair or use SSM Session Manager.

### 8.4 Updating the Cluster

```bash
# Get available updates
eksctl get cluster --name my-first-cluster --region us-east-1

# Update cluster version
eksctl upgrade cluster --name my-first-cluster --version 1.30
```

### 8.5 Add-ons Management

```bash
# List add-ons
eksctl get addons --cluster my-first-cluster

# Create add-on (e.g., CoreDNS)
eksctl create addon --name coredns --cluster my-first-cluster
```

---

## 9. Clean Up

### 9.1 Delete the Service

```bash
kubectl delete service nginx
```

### 9.2 Delete the Deployment

```bash
kubectl delete deployment nginx
```

### 9.3 Delete the Cluster (Important to avoid charges!)

```bash
# Delete the entire cluster and all resources
eksctl delete cluster --name my-first-cluster --region us-east-1
```

This will:
- Terminate all worker nodes
- Delete the node groups
- Delete the VPC (if created by eksctl)
- Delete the EKS cluster

**Wait time:** 5-10 minutes

---

## Quick Reference Cheat Sheet

```bash
# Create cluster
eksctl create cluster --name <name> --region <region> --node-type t3.medium --nodes 2

# List clusters
eksctl get cluster

# Get cluster details
eksctl get cluster --name <name> --region <region>

# Scale node group
eksctl scale nodegroup --cluster <name> --nodes <count>

# Delete cluster
eksctl delete cluster --name <name> --region <region>

# Update kubeconfig
aws eks update-kubeconfig --name <name> --region <region>

# Standard kubectl commands (same as minikube!)
kubectl get pods
kubectl get services
kubectl get deployments
kubectl get nodes
kubectl create deployment <name> --image=<image>
kubectl expose deployment <name> --port=<port> --type=LoadBalancer
kubectl delete <type> <name>
kubectl apply -f <file.yaml>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- /bin/bash
```

---

## Important Differences from minikube

1. **No `minikube start`/`stop`**: EKS clusters run continuously and cost money
2. **LoadBalancer type**: Use `LoadBalancer` instead of `NodePort` for external access (AWS creates an ALB/NLB)
3. **Storage**: Use AWS EBS, EFS, or RDS for persistent storage
4. **Ingress**: Consider AWS ALB Ingress Controller for HTTP/HTTPS
5. **Monitoring**: Use CloudWatch and AWS X-Ray
6. **Logging**: Enable CloudWatch Logs for cluster and pod logs

---

## What's Next?

Once you're comfortable with the basics:

1. **Deploy a real application**: Try deploying a multi-tier app with a database
2. **Learn about Fargate**: Serverless Kubernetes
3. **Set up Ingress**: Use AWS Application Load Balancer
4. **Add persistent storage**: Use EBS volumes or EFS
5. **Set up monitoring**: CloudWatch, Prometheus, Grafana
6. **Configure secrets**: Use AWS Secrets Manager with Kubernetes

---

## Troubleshooting

### "NoCredentialProviders: no valid providers found"

Your AWS credentials are not configured. Run `aws configure` again.

### "ResourceNotFoundException"

The cluster doesn't exist or is in a different region. Check with `eksctl get cluster`.

### "AccessDeniedException"

Your IAM user doesn't have sufficient permissions. Add the required policies.

### Nodes not joining the cluster

Check node group status and CloudWatch logs for issues.

---

## Additional Resources

- [eksctl Official Documentation](https://eksctl.io/)
- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [AWS CLI Commands Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/index.html)

---

*Last updated: March 2026*
