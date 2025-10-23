# Dev Container for Azure Kubernetes Service (AKS) Development

This devcontainer configuration provides a complete development environment for working with Dockerfiles and deploying to Azure Kubernetes Service.

## Included Tools

- **Docker**: For building and testing Dockerfiles
- **kubectl**: Kubernetes command-line tool for managing clusters
- **Helm**: Kubernetes package manager
- **Azure CLI**: For managing Azure resources and AKS clusters
- **Git**: Version control

## Included VS Code Extensions

- **Docker** (ms-azuretools.vscode-docker): Dockerfile syntax highlighting, IntelliSense, and linting
- **Kubernetes** (ms-kubernetes-tools.vscode-kubernetes-tools): Kubernetes manifest support and cluster management
- **Azure Account** (ms-vscode.azure-account): Azure authentication
- **Azure CLI Tools** (ms-vscode.azurecli): Azure CLI command support
- **YAML** (redhat.vscode-yaml): YAML language support with Kubernetes schemas
- **Azure Resources** (ms-azuretools.vscode-azureresourcegroups): Manage Azure resources

## Getting Started

1. Open this repository in VS Code
2. When prompted, click "Reopen in Container" or run the command "Dev Containers: Reopen in Container"
3. VS Code will build the dev container with all necessary tools and extensions
4. Once the container is ready, you can start developing Dockerfiles and deploying to AKS

## Common Tasks

### Verify Tool Installation
```bash
docker --version
kubectl version --client
helm version
az version
```

### Login to Azure
```bash
az login
```

### Connect to an AKS Cluster
```bash
az aks get-credentials --resource-group <resource-group> --name <cluster-name>
kubectl get nodes
```

### Build a Docker Image
```bash
docker build -t myapp:latest .
```

### Deploy to Kubernetes
```bash
kubectl apply -f deployment.yaml
```
