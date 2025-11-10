# AWS-Based-Banking-Application
This is microservice Banking Application deployed on AWS Cloud :
Here is a detailed stepwise process to create a net banking application with a login service running on Kubernetes (Amazon EKS) in AWS, using Terraform for infrastructure provisioning and a CI/CD pipeline for deployment automation:

***

### Stepwise Process for Net Banking App on AWS Kubernetes with Terraform and CI/CD

#### 1. **Pre-requisites**
- AWS CLI installed and configured
- Terraform CLI installed
- kubectl CLI installed
- Docker installed (for containerizing the app)
- GitHub account for source code and CI/CD integration

***

#### 2. **Application Development**
- Develop the net banking application including a login microservice (Node.js, Python, Java, etc.)
- Containerize the application using Docker; create `Dockerfile` for the login service
- Push the application image to a container registry (e.g., Amazon ECR)

***

#### 3. **Terraform Setup for Infrastructure**

- Create main Terraform configuration files (`main.tf`, `variables.tf`, `outputs.tf`)

##### a. **Create VPC and Networking**
- Define a custom VPC with public/private subnets, internet gateway, NAT gateways, route tables, and security groups.

##### b. **Provision Amazon EKS Cluster**
- Use the `terraform-aws-modules/eks/aws` module to provision an EKS cluster with:
  - Node groups (worker nodes)
  - IAM roles for EKS cluster and node groups
  - Enable Kubernetes addons needed (e.g., CoreDNS, kube-proxy)

##### c. **Provision Backend Services**
- Create an RDS instance (Postgres/MySQL) for the banking data storage with required security groups.
- Configure necessary IAM roles for secure access.

***

#### 4. **Terraform Code for Kubernetes Resources**

- Define Kubernetes manifests (deployment, service, configmap) for the login service inside Terraform using `kubernetes` provider or Helm charts.
- Example includes:
  - Deployment with container image from ECR
  - Service type LoadBalancer to expose login API
  - ConfigMap or Secret for DB connection strings and environment variables

***

#### 5. **CI/CD Pipeline Setup**

##### a. **Source Control**
- Push all Terraform files and Kubernetes manifests to a GitHub repository.

##### b. **GitHub Actions Workflow**
- Create a `workflow.yaml` to:
  - Trigger on pushes to the main branch
  - Authenticate with AWS via IAM roles or credentials (using OIDC or GitHub Secrets)
  - Build and push the Docker image to ECR
  - Run `terraform init`, `terraform plan`, `terraform apply` for infrastructure provisioning
  - Use `kubectl` to deploy application manifests to the EKS cluster

##### c. **Pipeline Stages**
- Checkout code
- Login to AWS/ECR
- Build and push container image
- Terraform plan and apply infrastructure changes
- Kubernetes rollout of the updated login service

***

#### 6. **Testing and Validation**
- After pipeline completion, test the login service by accessing the LoadBalancer DNS.
- Ensure secure connectivity to RDS.
- Validate Kubernetes pod and service status.

***

#### 7. **Monitoring, Logging and Scaling**
- Integrate CloudWatch or Prometheus for cluster and application metrics.
- Define auto-scaling policies on EKS node groups.
- Set alerts based on application health and resource utilization.

***

#### 8. **Cleanup and Maintenance**
- Define scripts or separate Terraform projects to destroy resources when no longer needed.
- Maintain modules and pipeline for continuous updates and improvements.

***

This stepwise process covers infrastructure provisioning, app deployment on Kubernetes, and automating the entire workflow via CI/CD using Terraform and GitHub Actions, specifically tailored for a net banking login service on AWS.

The architecture diagram you have can be referenced to visualize these steps clearly.

If needed, more granular Terraform code snippets and CI/CD workflow examples can be provided for each step.
