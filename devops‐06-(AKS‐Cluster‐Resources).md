# DevOps-06: Define Azure Resources for AKS Cluster in Terraform Configuration

## Overview

This documentation covers the successful completion of the task to define the necessary Azure resources within the `main.tf` configuration file of the `aks-cluster-module`. These resources include the AKS cluster, node pool, and service principal.

The input variables defined in the previous task are used to specify the necessary arguments for these resources. This ensures that our AKS cluster is configured correctly and can interact with other Azure services.

## Prerequisites

Ensure you have Terraform installed on your system to build and run the Terraform configurations. Also, make sure you have the necessary permissions to create and modify files in your project directory.

## Project Information

The script first creates a `main.tf` file in the `aks-cluster-module` directory with the appropriate resource blocks. Each resource block defines an Azure resource that is necessary for provisioning an AKS cluster.

The defined resources include:

- An AKS cluster named according to the `aks_cluster_name` input variable.
- A default node pool with one node of size `Standard_D2_v2`.
- A service principal with the client ID and secret specified by the `service_principal_client_id` and `service_principal_secret` input variables.

Additionally, the script sets the identity type of the AKS cluster to `SystemAssigned` and defines a network profile for the cluster. The subnet ID for the network profile comes from the `worker_node_subnet_id` input variable.

## Code Solution

Here is the shell script code solution that was used to solve this task:

```bash
#!/bin/bash -v

# This script creates a main.tf file in the cluster module directory with the necessary Azure resources for provisioning an AKS cluster.

# Navigate to the cluster module directory
cd path/to/your/cluster-module-directory

# Create the main.tf file
cat << EOF > main.tf
# This resource block creates the AKS cluster.
resource "azurerm_kubernetes_cluster" "aks" {
  # The name, location, and resource group of the AKS cluster come from input variables defined in variables.tf.
  name                = var.aks_cluster_name
  location            = var.cluster_location
  resource_group_name = var.resource_group_name
  dns_prefix          = var.dns_prefix

  default_node_pool {
    name       = "default"
    node_count = 1
    vm_size    = "Standard_D2_v2"
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin     = "azure"
    network_policy     = "calico"
    dns_service_ip     = "10.0.0.10"
    docker_bridge_cidr = "172.17.0.1/16"
    service_cidr       = "10.0.0.0/16"

    # The subnet ID comes from an input variable defined in variables.tf.
    subnet_id = var.worker_node_subnet_id
  }

  # The client_id and client_secret values come from input variables defined in variables.tf.
  service_principal {
    client_id     = var.service_principal_client_id
    client_secret = var.service_principal_secret
  }

  tags = {
    Environment = "Production"
  }
}
EOF

# Print a success message
echo "main.tf has been successfully created with the necessary Azure resources for provisioning an AKS cluster."
```

## Including the New Functionality


To include this new functionality:



1. Navigate to your project directory.

2. Switch to the branch that contains these changes (`devops-06`).

3. Merge this branch into your main branch.

4. Push the changes to your remote repository.


```bash
cd your-project-directory
git checkout devops-06
git checkout main
git merge devops-06
git push origin main
```

## Removing the Feature

If you need to remove this feature in the future, you can delete the `main.tf` file from the `aks-cluster-module` directory. Alternatively, you can use either `git revert` or `git reset --hard` to revert the commit that introduced these changes.


```bash
# revert all devops-06 changes
cd your-project-directory
git revert --no-commit commit_hash..HEAD
git push origin main
```

Or, if you want to reset your current HEAD to the specified commit:


```bash
# reset to pre devops-06 state
cd your-project-directory
git reset --hard commit_hash
git push origin main --force
```

Replace `commit_hash` with the hash of the commit that needs to be reverted or reset to.
```