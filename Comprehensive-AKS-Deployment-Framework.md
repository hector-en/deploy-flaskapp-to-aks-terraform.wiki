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



## Manifest and Overlay Integration
The integration of manifests and overlays has been refined to allow for precise control over resource definitions across different environments, facilitated by the updates in create-k8s-files.sh.



## RBAC Configuration for Secure Access
Role-Based Access Control (RBAC) has been configured to manage user permissions effectively within each namespace, enhancing security and access management.



## Implementing Resource Quotas
Resource quotas have been established to manage the allocation and consumption of cluster resources, preventing any one environment from monopolizing cluster capacity.



## Internal Application Distribution Strategy
As an alternative to port forwarding, we suggest using Kubernetes Ingress controllers for secure internal application distribution. This strategy allows for scalable access management and can be integrated into the deployment process.



## Conclusion and Next Steps
Our enhancements in namespace management and deployment strategies reflect our commitment to operational excellence in DevOps. Moving forward, we aim to further automate the AKS cluster lifecycle, enhance security measures, and refine our CI/CD pipeline for increased efficiency and reliability.



By documenting each development phase, we maintain transparency and clarity in our DevOps practices, empowering our team members to contribute effectively to our project goals.

This Markdown file is structured to serve as a GitHub wiki page, detailing the improvements and methodologies used in managing Kubernetes namespaces and deployments within your AKS infrastructure.