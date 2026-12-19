# Deploying a 2048 Application on Amazon EKS with Fargate and ALB Ingress Controller

## Project Overview

In this project, I deployed a containerized 2048 game application on Amazon Elastic Kubernetes Service (Amazon EKS) using AWS Fargate.

I configured an AWS Load Balancer Controller to integrate Kubernetes Ingress with an Application Load Balancer (ALB). This allows external users to access the application through the ALB endpoint without directly exposing the Kubernetes worker infrastructure.

The project helped me understand how Kubernetes workloads run on AWS Fargate and how AWS networking and load balancing integrate with Kubernetes.


### Modern Application Traffic Flow

```mermaid
flowchart TD
    A(["User / Web Browser"])
    B["Application Load Balancer (ALB)"]
    C["Kubernetes Ingress"]
    D["Kubernetes Service"]
    E["2048 Application Pods"]
    
    subgraph AWS["Amazon Web Services"]
        subgraph EKS["Amazon EKS Cluster"]
            C
            D
            subgraph FARGATE["AWS Fargate"]
                E
            end
        end
        B
    end

    A -->|"HTTP Request"| B
    B -->|"Ingress Routing Rules"| C
    C --> D
    D --> E
    E -->|"Application Response"| A

    L["AWS Load Balancer Controller"]
    I["IAM Role + OIDC"]

    L -. "Manages ALB resources" .-> B
    I -. "Secure AWS permissions" .-> L

    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style C fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    style D fill:#dcfce7,stroke:#16a34a,color:#14532d
    style E fill:#cffafe,stroke:#0891b2,color:#164e63
```

**How the flow works:**

1. The user sends an HTTP request from a web browser.
2. The Application Load Balancer receives the incoming request.
3. Kubernetes Ingress defines how incoming traffic should be routed.
4. The Kubernetes Service provides access to the application pods.
5. The 2048 application pods process the request on AWS Fargate.
6. The response is returned to the user through the load balancer.

The AWS Load Balancer Controller manages the ALB resources, while IAM and OIDC provide secure AWS permissions to the controller.


## AWS Services and Tools Used

| Service / Tool | Purpose |
|---|---|
| Amazon EKS | Managed Kubernetes control plane |
| AWS Fargate | Serverless compute for Kubernetes pods |
| Application Load Balancer (ALB) | Distributes incoming application traffic |
| AWS Load Balancer Controller | Connects Kubernetes Ingress with AWS ALB |
| IAM | Manages permissions for AWS resources |
| IAM OIDC Provider | Enables secure IAM role association with Kubernetes service accounts |
| eksctl | Creates and manages EKS clusters and Fargate profiles |
| kubectl | Deploys and manages Kubernetes resources |
| Helm | Installs and manages the AWS Load Balancer Controller |
| AWS CLI | Interacts with AWS services from the terminal |
| Git and GitHub | Version control and project documentation |

### Key Technologies

- Kubernetes
- Amazon Web Services (AWS)
- Container orchestration
- Infrastructure networking
- Application load balancing
- Identity and Access Management (IAM)


## Implementation Steps

### Step 1: Configure AWS CLI and Kubernetes Tools

Before creating the EKS cluster, I configured the required tools to interact with AWS and Kubernetes.

**Tools required:**
- AWS CLI
- kubectl
- eksctl
- Helm

I verified the AWS CLI configuration:

```bash
aws sts get-caller-identity
```

This command verifies the currently configured AWS identity.

### Step 2: Create an Amazon EKS Cluster

I created an EKS cluster using `eksctl` with Fargate support.

```bash
eksctl create cluster \
  --name demo-cluster \
  --region us-east-1 \
  --fargate
```

**What this command does:**

- Creates an Amazon EKS cluster named `demo-cluster`.
- Uses the `us-east-1` AWS region.
- Enables Fargate support for running Kubernetes workloads.
- Configures the required cluster resources.

### Step 3: Configure kubectl Access

After cluster creation, I updated the local kubeconfig file to communicate with the EKS cluster.

```bash
aws eks update-kubeconfig \
  --name demo-cluster \
  --region us-east-1
```

I verified cluster connectivity:

```bash
kubectl get nodes
```

**Note:** Fargate does not expose traditional EC2 worker nodes in the same way as a managed EC2 node group. Therefore, the node output may differ depending on the cluster configuration.

### Step 4: Create a Fargate Profile

After creating the EKS cluster, I created a dedicated Fargate profile for the `game-2048` namespace.

```bash
eksctl create fargateprofile \
  --cluster demo-cluster \
  --region us-east-1 \
  --name alb-sample-app \
  --namespace game-2048
```

**Why is a Fargate profile required?**

A Fargate profile defines which Kubernetes pods should run on AWS Fargate.

In this configuration:

- `demo-cluster` identifies the EKS cluster.
- `alb-sample-app` is the Fargate profile name.
- `game-2048` is the Kubernetes namespace selected for Fargate scheduling.

With this configuration, pods created in the `game-2048` namespace can be scheduled on AWS Fargate without managing EC2 worker nodes.

### Step 5: Deploy the 2048 Application

I deployed the 2048 application using the Kubernetes manifest provided by the AWS Load Balancer Controller project.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```

The manifest creates the following resources:

- Namespace: `game-2048`
- Deployment: Runs the application pods.
- Service: Exposes the application internally.
- Ingress: Defines external traffic routing rules.

### Step 6: Verify Application Pods

I checked whether the application pods were running successfully.

```bash
kubectl get pods -n game-2048
```

**Reference Output:**

```text
NAME                               READY   STATUS    RESTARTS   AGE
deployment-2048-7bf64bccb7-9td9n   1/1     Running   0          48s
deployment-2048-7bf64bccb7-pthkz   1/1     Running   0          48s
deployment-2048-7bf64bccb7-rjq28   1/1     Running   0          48s
deployment-2048-7bf64bccb7-v8czc   1/1     Running   0          48s
deployment-2048-7bf64bccb7-znrsp   1/1     Running   0          48s
```

**Result:** All five application pods reached the `Running` state, with `1/1` containers ready.

### Step 7: Verify Kubernetes Service and Ingress

**Check Service:**

```bash
kubectl get svc -n game-2048
```

**Reference Output:**

```text
NAME           TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service-2048   NodePort   10.100.16.12   <none>        80:32157/TCP   75s
```

The Service was created successfully with `NodePort` type. External IP was not assigned because external access was intended through the ALB.

**Check Ingress:**

```bash
kubectl get ingress -n game-2048
```

**Reference Output:**

```text
NAME           CLASS   HOSTS   ADDRESS   PORTS   AGE
ingress-2048   alb     *                 80      109s
```

The Ingress resource was created with the `alb` class. Initially, its ADDRESS field was empty because the AWS Load Balancer Controller had not yet provisioned the Application Load Balancer.

The next step was to configure IAM permissions and install the AWS Load Balancer Controller.


### Step 8: Configure IAM OIDC Provider

I associated an IAM OIDC identity provider with the EKS cluster to enable Kubernetes service accounts to assume IAM roles securely.

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster demo-cluster \
  --approve
```

**Purpose:** OIDC establishes trust between the EKS cluster and AWS IAM, allowing Kubernetes workloads to access AWS services using IAM roles.

### Step 9: Create IAM Policy for AWS Load Balancer Controller

I downloaded the IAM policy document required by the AWS Load Balancer Controller.

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
```

Next, I created an IAM policy using the downloaded JSON file.

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

This policy grants the AWS Load Balancer Controller the required permissions to manage AWS load-balancing resources such as Application Load Balancers and their associated configurations.


### Step 10: Create IAM Service Account

I created a Kubernetes service account for the AWS Load Balancer Controller and associated it with an IAM role using `eksctl`.

```bash
eksctl create iamserviceaccount \
  --cluster=demo-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::799675180990:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
```

**Purpose:**

- Creates the `aws-load-balancer-controller` service account in the `kube-system` namespace.
- Creates and associates the IAM role `AmazonEKSLoadBalancerControllerRole`.
- Attaches the previously created `AWSLoadBalancerControllerIAMPolicy`.
- Enables the AWS Load Balancer Controller to manage AWS load-balancing resources securely using IAM Roles for Service Accounts (IRSA).

### Step 11: Install AWS Load Balancer Controller Using Helm

I added the AWS EKS Helm chart repository and updated the repository information.

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
```

I downloaded and extracted Helm version 3.14.0:

```bash
curl -LO https://get.helm.sh/helm-v3.14.0-linux-amd64.tar.gz

tar -xzf helm-v3.14.0-linux-amd64.tar.gz
```

After preparing Helm, I installed the AWS Load Balancer Controller using the following command:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=demo-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=vpc-0a23014eeff8607cf
```

**Configuration explained:**

- `clusterName`: Specifies the EKS cluster.
- `serviceAccount.create=false`: Uses the existing IAM service account.
- `serviceAccount.name`: Specifies the controller service account.
- `region`: Specifies the AWS region.
- `vpcId`: Specifies the VPC associated with the EKS cluster.

The Helm chart deploys the AWS Load Balancer Controller in the `kube-system` namespace.

### Step 12: Verify AWS Load Balancer Controller

After installing the controller using Helm, I verified its Kubernetes deployment.

```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```

**Reference Output:**

```text
NAME                           READY   UP-TO-DATE   AVAILABLE
aws-load-balancer-controller   2/2     2            2
```

**Observation:**

- Both controller replicas were ready.
- Both replicas were successfully updated.
- Both replicas were available.

This confirmed that the AWS Load Balancer Controller was running successfully and was ready to manage Kubernetes Ingress resources.

### Step 13: Verify Ingress and Application Load Balancer

After the AWS Load Balancer Controller became ready, I verified all Ingress resources across the cluster.

```bash
kubectl get ingress -A
```

**Reference Output:**

```text
NAMESPACE   NAME           CLASS   HOSTS   ADDRESS                                                                    PORTS   AGE
game-2048   ingress-2048   alb     *       k8s-game2048-ingress2-bcac0b5b37-340132609.us-east-1.elb.amazonaws.com   80      99m
```

**Observation:**

- The Ingress resource was successfully reconciled by the AWS Load Balancer Controller.
- An Application Load Balancer was provisioned.
- The ALB DNS address appeared in the Ingress `ADDRESS` field.
- HTTP traffic was configured on port `80`.

This confirmed that the ALB integration with Amazon EKS was successfully configured.


## Project Outcome

Successfully deployed the 2048 application on Amazon EKS using AWS Fargate and configured external access through an Application Load Balancer.

The AWS Load Balancer Controller successfully provisioned the ALB and populated the Ingress address with its DNS endpoint.

## Key Learnings

Through this project, I gained practical experience with:

- Creating and managing Amazon EKS clusters using `eksctl`.
- Running Kubernetes workloads on AWS Fargate.
- Configuring Fargate profiles for specific namespaces.
- Deploying applications using Kubernetes manifests.
- Understanding Kubernetes Deployments, Services, and Ingress.
- Configuring IAM OIDC integration and IRSA.
- Creating IAM policies and service accounts.
- Installing AWS Load Balancer Controller using Helm.
- Integrating Kubernetes Ingress with an AWS Application Load Balancer.
- Troubleshooting and verifying Kubernetes workloads.

## Conclusion

This project helped me understand how Kubernetes applications can be deployed on AWS using managed infrastructure, serverless compute, IAM integration, and application load balancing.

## Author

**Vikas Shukla**

- GitHub: [vikasshukla9217](https://github.com/vikasshukla9217)



