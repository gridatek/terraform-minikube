# Terraform Minikube

Deploy Kubernetes resources to minikube using Terraform for local development.

## Prerequisites

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [Terraform](https://www.terraform.io/downloads)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Quick Start
```bash
# Start minikube
minikube start

# Initialize Terraform
terraform init

# Deploy resources
terraform apply

# Access the service
minikube service nginx-service -n terraform-demo
```

## What's Deployed

- Namespace: `terraform-demo`
- Deployment: nginx with 2 replicas
- Service: NodePort on port 30080

## Clean Up
```bash
terraform destroy
minikube stop
```

## License

MIT
