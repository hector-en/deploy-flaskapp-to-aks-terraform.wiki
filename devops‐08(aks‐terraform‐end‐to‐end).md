## DevOps-08:Full Automation of AKS Cluster Deployment with Terraform and Azure CLI
##  Description:
This wiki entry encapsulates the resolution of a complex deployment process for an Azure Kubernetes Service (AKS) cluster. The challenge presented in issue #12 was to automate the entire lifecycle of an AKS cluster, which included provisioning infrastructure, managing secrets, handling errors gracefully, and ensuring that all operations could be conducted securely and idempotently.

Leveraging Terraform's infrastructure as code capabilities, combined with Azure CLI for resource management and Azure Key Vault for secrets storage, we crafted a solution that addresses these requirements. This approach not only streamlines the deployment process but also fortifies it against common pitfalls such as configuration drift and exposure of sensitive data.

he solution is composed of Terraform configurations and helper scripts that automate the deployment process while addressing potential errors and security concerns:

1. **Terraform Configuration Files:**
   - `variables.tf`: Defines input variables for configuring the AKS cluster.
   - `main.tf`: Contains resource definitions for creating the AKS cluster, leveraging Azure provider capabilities.
   - `outputs.tf`: Specifies output variables to export essential information post-deployment.

2. **Azure CLI Scripting (`azure.sh`):**
   - Manages Azure resources and includes error handling to capture any issues during execution.

3. **Key Vault Integration:**
   - Handles sensitive credentials, ensuring they are securely stored in Azure Key Vault and accessed only when needed.

4. **Orchestration Script (`aks-create-cluster.sh`):**
   - Serves as the main script to orchestrate the deployment, calling upon other scripts and Terraform commands.

5. **Helper Scripts:**
   - Additional scripts like `functions.sh` and `terraform.sh` provide environment setup, tool installation checks, and Terraform state management.

#### variables.tf - Input Variable Definitions

```hcl
variable "client_id" {
  description = "The Azure Service Principal Client ID used for authentication"
}

variable "client_secret" {
  description = "The Azure Service Principal Client Secret used for authentication"
}

# ... other variable declarations ...
```

#### main.tf - AKS Cluster Resource Definition with Azure Provider
```hcl
provider "azurerm" {
  features {} # Required by the AzureRM provider
}

resource "azurerm_kubernetes_cluster" "aks" {
  name                = var.aks_cluster_name # Name of the AKS cluster
  location            = var.cluster_location # Azure region for the AKS cluster
  resource_group_name = azurerm_resource_group.rg.name # Resource group for the AKS cluster
  dns_prefix          = var.dns_prefix # DNS prefix for the AKS cluster

  default_node_pool {
    name       = "default" # Default node pool name
    node_count = var.node_count # Number of nodes in the node pool
    vm_size    = var.node_vm_size # VM size for the nodes
  }

  identity {
    type = "SystemAssigned" # Type of identity used for the AKS cluster
  }

  network_profile {
    network_plugin = "kubenet" # Network plugin used by the AKS cluster
  }
  
  # Fetching service principal credentials from Azure Key Vault
  service_principal {
    client_id     = data.azurerm_key_vault_secret.client_id.value
    client_secret = data.azurerm_key_vault_secret.client_secret.value
  }

  # Additional configurations can be added here i.e. variables for error handling 
  
  # Error handling using provisioner to log any issues during creation (not implemeted, only as an example)
  provisioner "local-exec" {
    command = "echo 'An error occurred while creating the AKS cluster.'"
    when    = "create_error"
  }
}
```
#### output.tf - Defining Output Variables for an AKS Cluster
```hcl
# Output variable for the AKS cluster name
# This can be used to display the cluster name after Terraform finishes applying changes.
output "aks_cluster_name" {
  description = "The name of the AKS cluster."
  # The value attribute specifies that the output should take the name of the AKS cluster resource.
  value       = azurerm_kubernetes_cluster.aks.name
}

# Output variable for the AKS cluster ID
# This unique identifier can be useful for integrating with other services or scripts.
output "aks_cluster_id" {
  description = "The unique identifier for the AKS cluster."
  value       = azurerm_kubernetes_cluster.aks.id
}
# ... additional output variables ...
```
#### azure.sh - Azure CLI Operations with Error Handling
```hcl
# Function to create a resource group if it doesn't exist
function create_resource_group() {
  echo "Creating Resource Group..."
  az group create --name $1 --location $2 || { echo "Error: Failed to create resource group"; exit 1; }
}

# Function to create an AKS cluster with specified parameters
function create_aks_cluster() {
  echo "Creating AKS Cluster..."
  az aks create --name $1 --resource-group $2 --generate-ssh-keys || { echo "Error: Failed to create AKS cluster"; exit 1; }
}

# ... other functions for resource management ...
```

#### aks-create-cluster.sh - Main Orchestration Script
```bash
#!/bin/bash
source azure.sh
source functions.sh
source terraform.sh

# Check if Azure CLI is logged in before proceeding
check_azure_cli_login

# Create a resource group specifically for the AKS cluster
create_resource_group "myResourceGroup" "EastUS"

# Initialize Terraform and apply the configuration to create the AKS cluster
initialize_terraform
apply_terraform_configuration "myAKSCluster"

# Verify the deployment by checking the availability of the AKS nodes
verify_cluster "myAKSCluster"

# ... additional script logic ...
```

## Including the Feature:


To include this feature in the devops repository, follow these steps:


```bash
# Navigate to your project directory
cd aks-terraform

# Switch to the branch containing the changes
git checkout devops

# Merge the branch into the main branch
git checkout main
git merge devops

# Push the changes to the remote repository
git push origin main
```

Removing the Feature:


If it becomes necessary to remove this feature, you can either revert the changes using Git or destroy the resources using Terraform:


```bash
# Revert the specific commit introducing the feature
git revert <commit-hash>

# Force-push if necessary (with caution)
git push origin main --force
```

Alternatively, to deprovision the infrastructure:


```bash
# Destroy the resources managed by Terraform
terraform destroy -auto-approve
```

Replace <commit-hash> with the actual hash of the commit labeled "devops (aks-provisioning): Completed AKS cluster provision."