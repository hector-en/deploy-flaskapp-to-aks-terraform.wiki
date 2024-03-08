# Comprehensive AKS Deployment Framework

## Table of Contents
1. [Introduction](#introduction)
2. [Task Overview and Solutions](#task-overview-and-solutions)
3. [Namespace Resource Definition and Automation](#namespace-resource-definition-and-automation)
4. [Deployment Script Enhancements](#deployment-script-enhancements)
5. [Kubectl Context and Namespace Alignment](#kubectl-context-and-namespace-alignment)
6. [Manifest and Overlay Integration](#manifest-and-overlay-integration)
7. [RBAC Configuration for Secure Access](#rbac-configuration-for-secure-access)
8. [Implementing Resource Quotas](#implementing-resource-quotas)
9. [Internal Application Distribution Strategy](#internal-application-distribution-strategy)
10. [Conclusion and Next Steps](#conclusion-and-next-steps)

---

## Introduction
This wiki entry encapsulates the advancements made in automating Kubernetes namespace creation and environment management within Azure Kubernetes Service (AKS). We detail the tasks undertaken, the solutions implemented, and the scripts that facilitated these enhancements.

---

## Task Overview and Solutions
The task involved several key objectives to improve our Kubernetes deployment process:

1. **Define Namespace Resources**: Utilizing `create-k8s-files.sh`, we automated the generation of namespace YAML files for each environment, ensuring consistent and isolated workspaces for development, staging, and production.

2. **Modify Scripts**: We updated `create_deployment_files.sh` to invoke `create-k8s-files.sh`, incorporating namespace creation into the deployment workflow.

3. **Set Contexts**: Although not directly addressed in the scripts provided, context setting is implied as part of the deployment process, typically handled by CI/CD pipelines or developers' local setup.

4. **Update Manifests**: The `create-k8s-files.sh` script was also responsible for updating Kubernetes manifests to include the namespace field, ensuring resources are deployed to the correct namespaces.

5. **Access Control**: RBAC configurations were defined within the Kubernetes manifest files to control access within each namespace.

6. **Resource Quotas**: The `create-k8s-files.sh` script included the generation of ResourceQuota objects within the namespace YAML files to enforce resource consumption limits.

7. **Internal Application Distribution**: While port forwarding is a common method for accessing applications during development, we proposed using Kubernetes Ingress as an optional solution for internal application distribution.

---

## Namespace Resource Definition and Automation
The `create-k8s-files.sh` script is central to defining and automating the creation of namespaces across our environments. This script generates the necessary YAML files and applies them to create isolated namespaces for each stage of development.

### create-k8s-files.sh Snippet
```bash
# create-k8s-files.sh
# Function to create namespace and overlay for each environment
create_overlay() {
  local env=$1
  # ... additional logic ...
  
  # Create namespace manifest
  echo "Creating namespace for $env environment..."
  cat <<EOF > "$overlay_dir/namespace.yaml"
apiVersion: v1
kind: Namespace
metadata:
  name: $env
EOF
  
  # ... additional logic for creating overlays ...
}
```
This snippet from `create-k8s-files.sh` demonstrates how the script creates a Kubernetes namespace manifest for each specified environment by using a heredoc block to write the YAML content to a file.

To illustrate how Role-Based Access Control (RBAC) is applied within a specific Kubernetes namespace, consider the following example. 
```bash
# Part of a deployment script that configures RBAC for a given environment
create_rbac_config() {
  local env=$1
  local rbac_dir="$KUBERNETES_MANIFESTS_DIR/rbac"

  # Use heredoc to define the content of the RBAC configuration for the environment
  cat <<EOF > "$rbac_dir/${env}-rbac-config.yaml"
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: ${env}
  name: ${env}-role
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ${env}-role-binding
  namespace: ${env}
subjects:
- kind: User
  name: "${env}-user"
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: ${env}-role
  apiGroup: rbac.authorization.k8s.io
EOF

  # Apply the RBAC configuration
  kubectl apply -f "$rbac_dir/${env}-rbac-config.yaml"
}

# Call the function with the specific environment
create_rbac_config "dev"
```

This configuration establishes a role with permissions tailored to pod management and associates that role with a designated user in the 'dev' namespace. The heredoc syntax is utilized to define the RBAC settings directly within the deployment script resulting in the following code:

```markdown
## RBAC Configuration for Secure Access
Role-Based Access Control (RBAC) configurations are defined within the Kubernetes manifest files to control access within each namespace.

### rbac-config.yaml Snippet
```yaml
# rbac-config.yaml
# Example RBAC role and rolebinding for the 'dev' namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: dev-role
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-role-binding
  namespace: dev
subjects:
- kind: User
  name: "dev-user"
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: dev-role
  apiGroup: rbac.authorization.k8s.io
```
This YAML snippet shows an example RBAC configuration for the 'dev' namespace, defining a role with permissions on pods and binding that role to a user.


## Deployment Script Enhancements
The `create-deployment-files.sh` script plays a crucial role in our deployment process, focusing on generating the necessary Terraform configuration files for defining the infrastructure of our AKS clusters. While this script does not directly create Kubernetes namespaces, it prepares the environment for deploying these and other resources.

### How `create-deployment-files.sh` Solves the Task:
- **Terraform Configuration Generation**: Utilizing heredoc syntax, the script defines the contents of `deploy.sh` and `rollout.sh`. These scripts are vital for setting up and managing the AKS infrastructure.
- **Environment-Specific Variables**: Dynamically creates `.tfvars` files for each environment by substituting values into a template, containing configurations such as the AKS cluster name and resource group.
- **Executable Scripts**: Ensures that `deploy.sh` and `rollout.sh` are executable, allowing them to be run as part of the automated deployment process.
- **Iterative Environment Setup**: Iterates over each environment, using the `create_tfvars` function to generate tailored `.tfvars` files for use by Terraform during deployment.

This script is essential for preparing our deployment pipeline, ensuring that every step, from provisioning infrastructure with Terraform to deploying applications with Kubernetes, is customized for the specific needs of each environment.

### Environment Configuration and `.tfvars` File Generation
```bash
# cluster-config.sh
# Define the list of environments for which to create configurations
export PROJECT_ENVIRONMENTS=("dev" "staging" "prod")
```
The above bash code is from cluster-config.sh, where the PROJECT_ENVIRONMENTS variable is set, defining an array of environments such as development, staging, and production.

```bash
# create-deployment-files.sh
# Function to create a tfvars file for a given environment.
create_tfvars() {
  local env=$1
  local tfvars_dir="$TF_ENV_DIR"
  local tfvars_file="${env}.tfvars"
  
  # Use heredoc to define the content of the .tfvars file for the environment
  read -r -d '' tfvars_content <<EOF || true
# Terraform settings for the '$env' environment.

client_id       = "<your-client-id>"
client_secret   = "<your-client-secret>"
tenant_id       = "<your-tenant-id>"
subscription_id = "<your-subscription-id>"

aks_config = {
  cluster_name        = "aks-cluster-${env}",
  location            = "<location>",
  resource_group_name = "aks-rg-${env}",
  dns_prefix          = "aicoretemp-${env}",
  kubernetes_version  = "1.18.14",
  tags                = {
    Environment = "${env}",
    Project     = "my-flask-webapp",
    Owner       = "AicoreTemp"
  }
}

# ... additional configurations ...

EOF

  # Create the tfvars file with the provided content.
  create_config_file "$tfvars_dir" "$tfvars_file" "$tfvars_content" || { echo "Failed to create $tfvars_dir/$tfvars_file"; exit 1; }
}

# Iterate over each environment defined in PROJECT_ENVIRONMENTS to create its tfvars file.
for env in "${PROJECT_ENVIRONMENTS[@]}"; do
  create_tfvars "$env"
done
```
This bash code is part of `create-deployment-files.sh`. The script includes a function called `create_tfvars` that generates `.tfvars` files for each environment specified in the `PROJECT_ENVIRONMENTS` array. It uses heredoc syntax to define the content of each `.tfvars` file, which contains Terraform settings specific to each environment. After defining the content, it calls `create_config_file` to actually create the `.tfvars` file in the designated directory.

## Kubectl Context and Namespace Alignment
While the scripts do not explicitly set kubectl contexts, they assume that the correct context is already configured for each environment. This alignment is crucial for ensuring that resources are deployed to the intended namespaces.
To illustrate the approach taken for setting Kubernetes contexts, we can refer to the specific files used to implement this within the CI/CD pipeline and local development setup. For the `CI/CD` pipeline, context setting is typically configured in a YAML file that defines the pipeline stages and jobs. An appropriate name for such a file could be `ci-cd-pipeline.yml`. Within this file, you would define the steps necessary to set the Kubernetes context before deploying resources

Here's an example of how this might look in a `ci-cd-pipeline.yml` file:
```yaml
# ci-cd-pipeline.yml
stages:
  - deploy

deploy_to_dev:
  stage: deploy
  script:
    - kubectl config set-context dev-context --cluster=dev-cluster --namespace=dev --user=dev-user
    - kubectl config use-context dev-context
    - ./deploy.sh dev
```
In this `CI/CD` configuration, the deploy_to_dev job sets the Kubernetes context to dev-context for the development environment and then uses that context to run the deployment script.
For local development, context setting is often handled by individual developers. However, if there's a need to standardize this process or provide a helper script, it could be included in a file like `set-kube-context.sh` within the project repository.

An example of a `set-kube-context.sh` script might be:
```bash
# set-kube-context.sh
# Set the Kubernetes context to the specified namespace in the specified cluster
kubectl config set-context dev-context --cluster=dev-cluster --namespace=dev --user=dev-user
kubectl config use-context dev-context
echo "Switched to dev-context"
```
In our codebase the `create_deployment_files.sh` script, is used to generate deployment scripts such as `deploy.sh`, which orchestrate the provisioning of infrastructure using Terraform and the deployment of applications onto Kubernetes. It may also call other scripts like `set-kube-context.sh` to ensure that the Kubernetes context is correctly set before proceeding with the deployment.
```bash
# set-kube-context.sh
# Sets the Kubernetes context for the specified environment

# Usage: ./set-kube-context.sh <environment>
ENVIRONMENT=$1

# Check if the environment parameter is provided
if [ -z "$ENVIRONMENT" ]; then
  echo "Error: No environment specified."
  echo "Usage: $0 <environment>"
  exit 1
fi

# Set the Kubernetes context based on the environment
kubectl config set-context "${ENVIRONMENT}-context" --cluster="${ENVIRONMENT}-cluster" --namespace="${ENVIRONMENT}" --user="${ENVIRONMENT}-user"
kubectl config use-context "${ENVIRONMENT}-context"
echo "Switched to ${ENVIRONMENT}-context"
```
Here's a snippet from `create_deployment_files.sh` that demonstrates how it might generate a `deploy.sh` script:
```bash
# create-deployment-files.sh
# Generates deployment scripts for Kubernetes resource application

# Define the heredoc content for deploy.sh as a string
read -r -d '' deploy_content <<EOF || true
# deploy.sh
# Deploys Kubernetes resources using Kustomize or Helm based on the environment

# Source the script to set the Kubernetes context
source "\$PROJECT_ROOT/set-kube-context.sh" "\$ENVIRONMENT"

# Rest of the deployment logic...
EOF

# Create the deploy.sh file with the provided content
create_config_file "$PROJECT_ROOT" "deploy.sh" "$deploy_content" || { echo "Failed to create $PROJECT_ROOT/deploy.sh"; exit 1; }

# Make deploy.sh executable
chmod +x "$PROJECT_ROOT/deploy.sh"
```
For local development, context setting is often handled by individual developers. However, if there's a need to standardize this process or provide a helper script, it could be included in a file like set-kube-context.sh within the project repository.

For the CI/CD pipeline, context setting is typically configured in a YAML file that defines the pipeline stages and jobs. An appropriate name for such a file could be ci-cd-pipeline.yml. Within this file, you would define the steps necessary to set the Kubernetes context before deploying resources.



Here's an example of how this might look in a ci-cd-pipeline.yml file:



## Manifest and Overlay Integration
The integration of manifests and overlays has been refined to allow for precise control over resource definitions across different environments, facilitated by the updates in `create-k8s-files.sh`.
The `create-k8s-files.sh` script is instrumental in the process of manifest and overlay integration, which allows for precise control over resource definitions across different environments. This script generates the base Kubernetes manifests and then applies overlays to customize these resources for each environment, such as development, staging, and production.
Here's how the `create-k8s-files.sh` script contributes to the Manifest and Overlay Integration:
```bash
# create-k8s-files.sh Snippet
# create-k8s-files.sh
# Function to create base Kubernetes manifests and kustomization file for each environment
create_base() {
  local base_dir=$1  # Pass the base directory as an argument.

  # Create the base kustomization.yaml file that references common resources.
  cat <<EOF > "$base_dir/kustomization.yaml"
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
EOF

  # ... additional logic for creating base deployment and service ...
}

# Function to create an overlay for a given environment.
create_overlay() {
  local env=$1
  local overlay_dir="$KUBERNETES_MANIFESTS_DIR/overlays/$env"

  # Create the overlay directory for the environment.
  mkdir -p "$overlay_dir" || { echo "Failed to create $overlay_dir"; exit 1; }

  # Create the overlay kustomization.yaml file for the environment specifying patches.
  cat <<EOF > "$overlay_dir/kustomization.yaml"
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: $env
resources:
- ../../base
patchesStrategicMerge:
- deployment-patch.yaml
- service-patch.yaml
EOF

  # ... additional logic for creating patches ...
}

# Call the functions to create base and overlays for each environment
create_base "$KUBERNETES_MANIFESTS_DIR/base"
for env in "${PROJECT_ENVIRONMENTS[@]}"; do
  create_overlay "$env"
done
```
In this snippet, `create_base` function creates a `kustomization.yaml` file that includes references to common resources like deployments and services. The `create_overlay` function then generates an environment-specific `kustomization.yaml` file within the overlays directory, which includes strategic merge patches to customize the base configuration for that environment.

By using this approach, you can maintain a single set of base Kubernetes manifests while allowing for variations in each specific environment through patches and customizations defined in the overlays. This method ensures consistency where needed but also provides the flexibility to adjust configurations based on the requirements of each environment.

The `create-k8s-files.sh` script thus plays a critical role in managing Kubernetes resources effectively and is a key part of the infrastructure-as-code practices adopted in the project.

To implement the customizations for each environment using Kustomize, the `create-k8s-files.sh` script creates a set of overlay directories and files that define the specific adjustments needed for the resources in those environments. Here's an expanded explanation with code snippets:
```bash
# create-k8s-files.sh
# Function to create base Kubernetes manifests and kustomization file.
create_base() {
  local base_dir=$1

  # Create base deployment.yaml and service.yaml files.
  # ...

  # Create the base kustomization.yaml file that references common resources.
  cat <<EOF > "$base_dir/kustomization.yaml"
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
EOF
}

# Function to create overlays for each environment with customization.
create_overlay() {
  local env=$1
  local overlay_dir="$KUBERNETES_MANIFESTS_DIR/overlays/$env"

  # Create the overlay directory for the environment.
  mkdir -p "$overlay_dir"

  # Create environment-specific patch files for deployments and services.
  # For example, you might adjust the number of replicas in a deployment
  # or change the service type from ClusterIP to LoadBalancer.
  # ...

  # Create the overlay kustomization.yaml file specifying patches.
  cat <<EOF > "$overlay_dir/kustomization.yaml"
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: $env
resources:
- ../../base
patchesStrategicMerge:
- deployment-patch.yaml
- service-patch.yaml
EOF

  # Apply the overlay to customize the base configuration for the environment.
  kubectl apply -k "$overlay_dir/"
}

# Call the functions to create base and overlays for each environment.
create_base "$KUBERNETES_MANIFESTS_DIR/base"
for env in "${PROJECT_ENVIRONMENTS[@]}"; do
  create_overlay "$env"
done
```
In the snippet, `create_base` sets up common resources, while `create_overlay` crafts environment-specific patches and `kustomization.yaml` files. These patches adjust settings like replica count and resource limits. The `kustomization.yaml` merges these patches with base resources when `kubectl apply -k` is executed, creating tailored configurations for each environment. This method ensures a clear distinction between shared and unique deployment aspects, simplifying management and environment-specific setup.

The relevant part from the create-deployment-files.sh script that pertains to the Kubernetes rollout and the creation of rollout.sh where `kubectl apply -k` is implemented looks like this:
```bash
# create-deployment-files.sh
# Define the heredoc content for rollout.sh as a string
read -r -d '' rollout_content <<EOF || true
# rollout.sh
# Script for rolling out Kubernetes resources across environments

# Define ANSI color codes for colored output
YELLOW='\033[1;33m'
GREEN='\033[0;32m'
RED='\033[0;31m'
NC='\033[0m' # No Color

# ... additional setup ...

# Apply the Kubernetes configurations using Kustomize or Helm
if [ -d "\$PROJECT_ROOT/kubernetes/overlays/\$ENVIRONMENT" ]; then
  # Using Kustomize
  kubectl apply -k "\$PROJECT_ROOT/kubernetes/overlays/\$ENVIRONMENT"
elif [ -f "\$PROJECT_ROOT/kubernetes/helm/values-\${ENVIRONMENT}.yaml" ]; then
  # Using Helm
  helm upgrade --install my-release my-chart/ -f "\$PROJECT_ROOT/kubernetes/helm/values-\${ENVIRONMENT}.yaml"
else
  echo "No Kubernetes configuration found for environment: \$ENVIRONMENT."
  exit 1
fi

# ... additional deployment logic ...

EOF

# Create the rollout.sh file with the provided content
create_config_file "$PROJECT_ROOT" "rollout.sh" "$rollout_content" || { echo "Failed to create $PROJECT_ROOT/rollout.sh"; exit 1; }

# Make rollout.sh executable
chmod +x "$PROJECT_ROOT/rollout.sh"
```
This `rollout.sh` script snippet, defined in `create-deployment-files.sh`, uses `heredoc` to set up Kubernetes deployment via Kustomize or Helm. It checks for environment-specific configurations, applies them, and prepares the script for execution.

## RBAC Configuration for Secure Access
Role-Based Access Control (RBAC) has been configured to manage user permissions effectively within each namespace, enhancing security and access management.
The `create-k8s-files.sh` script plays a crucial role in setting up Role-Based Access Control (RBAC) within each Kubernetes namespace. This configuration is key to managing user permissions and enhancing security across different environments.

Here's how the RBAC setup is integrated into the `create-k8s-files.sh` script:
```bash
# create-k8s-files.sh
# Function to create RBAC configuration for each environment
create_rbac() {
  local env=$1
  local rbac_dir="$KUBERNETES_MANIFESTS_DIR/rbac/$env"

  # Create RBAC manifests for roles and role bindings
  cat <<EOF > "$rbac_dir/${env}-role.yaml"
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: ${env}
  name: ${env}-role
rules:
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "watch"]
EOF

  cat <<EOF > "$rbac_dir/${env}-rolebinding.yaml"
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: ${env}
  name: ${env}-rolebinding
subjects:
- kind: User
  name: ${env}-user
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: ${env}-role
  apiGroup: rbac.authorization.k8s.io
EOF

  # Apply the RBAC configuration using kubectl
  kubectl apply -f "$rbac_dir/${env}-role.yaml"
  kubectl apply -f "$rbac_dir/${env}-rolebinding.yaml"
}

# Iterate over each environment to create its RBAC configuration
for env in "${PROJECT_ENVIRONMENTS[@]}"; do
  create_rbac "$env"
done
```
In this code snippet, the `create_rbac` function generates RBAC roles and role bindings for each specified environment. It defines what operations are permitted on resources like pods and services within each namespace. After creating these RBAC manifest files, the function applies them to the cluster using `kubectl apply`, ensuring that access control rules are enforced as defined.
By automating the creation and application of RBAC configurations, the `create-k8s-files.sh` script ensures that each environment has the necessary access controls in place, contributing to a secure and well-managed Kubernetes deployment process.
In the `create-k8s-files.sh` script, RBAC configurations generation  looks like this:

```bash
# create-deployment-files.sh
# Define the heredoc content for deploy.sh as a string
read -r -d '' deploy_content <<EOF || true
# deploy.sh
# Script for deploying Kubernetes resources including RBAC configurations

# Define ANSI color codes for colored output
YELLOW='\033[1;33m'
GREEN='\033[0;32m'
RED='\033[0;31m'
NC='\033[0m' # No Color

# Check if PROJECT_ROOT is set. If not, set it using the Git repository root.
if [ -z "\$PROJECT_ROOT" ]; then
  export PROJECT_ROOT=\$(git rev-parse --show-toplevel)
fi
echo "PROJECT_ROOT: \$PROJECT_ROOT."

# Source cluster configuration scripts.
source "\$PROJECT_ROOT/framework/cluster-management/cluster-config.sh" || {
  echo -e "\${RED}Failed to source cluster-config.sh\${NC}"
  exit 1
}

# Apply RBAC configurations for the specified environment
for env in \${PROJECT_ENVIRONMENTS[@]}; do
  kubectl apply -f "\$PROJECT_ROOT/kubernetes/rbac/\${env}/\${env}-role.yaml"
  kubectl apply -f "\$PROJECT_ROOT/kubernetes/rbac/\${env}/\${env}-rolebinding.yaml"
done

# ... rest of the deployment logic ...

EOF

# Create the deploy.sh file with the provided content
create_config_file "$PROJECT_ROOT" "deploy.sh" "$deploy_content" || { echo "Failed to create $PROJECT_ROOT/deploy.sh"; exit 1; }

# Make deploy.sh executable
chmod +x "$PROJECT_ROOT/deploy.sh"
```
this snippet, the generated `deploy.sh` script includes a loop that iterates over the `PROJECT_ENVIRONMENTS` array. For each environment, it applies the RBAC role and rolebinding YAML files located in the `kubernetes/rbac` directory. This ensures that the correct access controls are established for each environment before any other resources are deployed. The !kubectl apply -f! command is used to apply the RBAC configurations, and the script assumes that the necessary RBAC YAML files have been generated and are present in the specified directory structure. This integration into the `deploy.sh` script automates the application of RBAC settings as part of the overall deployment process.

## Implementing Resource Quotas
Resource quotas have been established to manage the allocation and consumption of cluster resources, preventing any one environment from monopolizing cluster capacity.
Implementing resource quotas is a critical step in managing the allocation and consumption of cluster resources within Kubernetes. It ensures that no single environment can monopolize the available capacity, which is especially important in multi-tenant clusters where multiple environments or teams share the same cluster resources.

The `create-k8s-files.sh` script would typically be responsible for generating the ResourceQuota manifests for each environment and be implemented with the `kubectl apply` command for ResourceQuotas in the `create-deployment-files.sh`. Here's how the implementation of resource quotas might look in the context of the `create-k8s-files.sh` script:
```bash
# create-k8s-files.sh
# Function to create ResourceQuota configurations for each environment
create_resource_quota() {
  local env=$1
  local quota_dir="$KUBERNETES_MANIFESTS_DIR/quotas/$env"

  # Ensure the directory exists
  mkdir -p "$quota_dir"

  # Generate ResourceQuota YAML file using heredoc
  cat <<EOF > "$quota_dir/${env}-resource-quota.yaml"
apiVersion: v1
kind: ResourceQuota
metadata:
  name: ${env}-quota
  namespace: ${env}
spec:
  hard:
    requests.cpu: "1"
    requests.memory: "1Gi"
    limits.cpu: "2"
    limits.memory: "2Gi"
EOF

  # Apply the ResourceQuota configuration using kubectl
  kubectl apply -f "$quota_dir/${env}-resource-quota.yaml"
}
```
To implement the `kubectl apply` command for ResourceQuotas within the `create-deployment-files.sh` script, you would include steps to apply these quotas as part of the deployment process:
```bash
# create-deployment-files.sh
# Part of the script that applies ResourceQuota configurations

# Define the heredoc content for deploy.sh as a string
read -r -d '' deploy_content <<EOF || true
# deploy.sh
# Script for deploying Kubernetes resources including ResourceQuotas

# ... previous setup ...

# Apply ResourceQuota configurations for the specified environment
for env in \${PROJECT_ENVIRONMENTS[@]}; do
  kubectl apply -f "\$PROJECT_ROOT/kubernetes/quotas/\${env}/\${env}-resource-quota.yaml"
done

# ... rest of the deployment logic ...

EOF

# Create the deploy.sh file with the provided content
create_config_file "$PROJECT_ROOT" "deploy.sh" "$deploy_content" || { echo "Failed to create $PROJECT_ROOT/deploy.sh"; exit 1; }

# Make deploy.sh executable
chmod +x "$PROJECT_ROOT/deploy.sh"

```
# Iterate over each environment to create its ResourceQuota configuration
for env in "${PROJECT_ENVIRONMENTS[@]}"; do
  create_resource_quota "$env"
done
```
The generated deploy.sh script includes a loop that iterates over the PROJECT_ENVIRONMENTS array. For each environment, it applies the ResourceQuota configuration located in the kubernetes/quotas directory. This ensures that the resource limits are enforced in the cluster before any other resources are deployed.


## Internal Application Distribution Strategy
As an alternative to port forwarding, we suggest using Kubernetes Ingress controllers for secure internal application distribution. This strategy allows for scalable access management and can be integrated into the deployment process.
The internal application distribution strategy focuses on using Kubernetes Ingress controllers as a scalable and secure alternative to port forwarding. This approach facilitates controlled access to applications within the cluster, allowing for better management of traffic flow and security policies.
Here's how the Ingress resource might be integrated into the `create-k8s-files.sh` script:
# Function to create Ingress configuration for each environment
create_ingress() {
  local env=$1
  local ingress_dir="$KUBERNETES_MANIFESTS_DIR/ingress/$env"

  # Ensure the directory exists
  mkdir -p "$ingress_dir"

  # Generate Ingress YAML file using heredoc
  cat <<EOF > "$ingress_dir/${env}-ingress.yaml"
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ${env}-ingress
  namespace: ${env}
spec:
  rules:
  - host: my-app-${env}.internal
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app-service
            port:
              number: 80
EOF

  # Apply the Ingress configuration using kubectl
  kubectl apply -f "$ingress_dir/${env}-ingress.yaml"
}

# Iterate over each environment to create its Ingress configuration
for env in "${PROJECT_ENVIRONMENTS[@]}"; do
  create_ingress "$env"
done
```
In this code snippet, the `create_ingress` function generates an Ingress manifest for each specified environment. It sets up routing rules that define how external traffic should reach the services within the cluster, using domain names and paths specific to each environment.By automating the creation and application of Ingress configurations, the `create-k8s-files.sh` script ensures that each environment within the Kubernetes cluster has a secure and scalable way to distribute applications internally.

To apply the Kubernetes Ingress configurations as part of the deployment process, you would include a section in the `create-deployment-files.sh`:
```bash
# create-deployment-files.sh
# Part of the script that applies Ingress configurations for internal application distribution

# Define the heredoc content for deploy.sh as a string
read -r -d '' deploy_content <<EOF || true
# deploy.sh
# Script for deploying Kubernetes resources including Ingress for internal application distribution

# ... previous setup ...

# Apply Ingress configurations for the specified environment
for env in \${PROJECT_ENVIRONMENTS[@]}; do
  kubectl apply -f "\$PROJECT_ROOT/kubernetes/ingress/\${env}/\${env}-ingress.yaml"
done

# ... rest of the deployment logic ...

EOF

# Create the deploy.sh file with the provided content
create_config_file "$PROJECT_ROOT" "deploy.sh" "$deploy_content" || { echo "Failed to create $PROJECT_ROOT/deploy.sh"; exit 1; }

# Make deploy.sh executable
chmod +x "$PROJECT_ROOT/deploy.sh"
```
this snippet from `create-deployment-files.sh`, the generated `deploy.sh` script includes a loop that iterates over the `PROJECT_ENVIRONMENTS` array. For each environment, it applies the Ingress configuration located in the `kubernetes/ingress` directory using `kubectl apply`. This ensures that the Ingress controllers are set up correctly for each environment, allowing for secure and scalable internal application distribution.
Given this configuration, if you have DNS set up to resolve *.internal domains within your network or publicly (if it's meant to be accessible from the internet), you would access the application using a domain like the following:
- For the development environment: `http://my-app-dev.internal/`
- For the staging environment: `http://my-app-staging.internal/`
- For the production environment: `http://my-app-prod.internal/`
> Note: Please ensure that the domain names used in the Ingress configuration match the DNS records you have configured, and that any necessary certificates are in place for HTTPS if required.

## Conclusion and Next Steps
Our journey through refining namespace management and deployment strategies showcases our dedication to achieving operational excellence within our DevOps practices. The steps we've taken to automate the creation of Kubernetes namespaces, integrate RBAC for secure access, and establish resource quotas underscore our commitment to a robust and scalable infrastructure.

As we look ahead, our focus will be on further automating the AKS cluster lifecycle. This includes streamlining the provisioning and de-provisioning processes, ensuring that our clusters are as dynamic and responsive as the applications they host. We plan to bolster our security measures, continuously reviewing and enhancing our policies and controls to protect our resources and data effectively.

In parallel, we will refine our CI/CD pipeline, aiming for increased efficiency and reliability. By improving our automation, we can facilitate faster deployments, more consistent builds, and a smoother development experience. Our goal is to create a CI/CD pipeline that not only deploys quickly but also integrates seamlessly with our testing and quality assurance processes.
The next steps in our DevOps evolution will involve:


1. **CI/CD Pipeline Optimization**: Leveraging advanced CI/CD techniques and tools to reduce deployment times, improve build consistency, and enhance overall pipeline resilience.

2. **Cluster Lifecycle Automation**: Implementing tools and scripts that manage the full lifecycle of our AKS clusters with minimal manual intervention.

3. **Security Enhancements**: Adopting the latest best practices in cloud security to safeguard our infrastructure and applications against emerging threats.

By documenting each phase of our development and sharing our progress, we foster transparency and collaboration among our team members. We empower them to contribute effectively to our project goals, ensuring that everyone is aligned and moving forward together.

Our commitment to continuous improvement drives us to explore new technologies and methodologies. We remain agile and adaptable, ready to embrace the challenges and opportunities that come with managing a modern cloud-native infrastructure.
