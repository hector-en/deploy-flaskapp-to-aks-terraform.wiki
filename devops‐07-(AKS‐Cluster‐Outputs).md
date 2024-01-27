# DevOps-07: Define Output Variables for AKS Cluster Module in Terraform Configuration

## Overview

This documentation covers the successful completion of the task to define output variables within the `outputs.tf` configuration file of the `aks-cluster-module`. These output variables capture essential information about the provisioned AKS cluster.

The output variables defined include:

- `aks_cluster_name`: Stores the name of the provisioned cluster.
- `aks_cluster_id`: Stores the ID of the cluster.
- `aks_kubeconfig`: Captures the Kubernetes configuration file of the cluster. This file is essential for interacting with and managing the AKS cluster using kubectl.

## Prerequisites

Ensure you have Terraform installed on your system to build and run the Terraform configurations. Also, make sure you have the necessary permissions to create and modify files in your project directory.

## Project Information

The script first creates an `outputs.tf` file in the `aks-cluster-module` directory with the appropriate output variables. Each output variable captures a specific piece of information about the provisioned AKS cluster.

The defined output variables include:

- `aks_cluster_name`: An output variable that stores the name of the provisioned AKS cluster. The value for this variable comes from the `azurerm_kubernetes_cluster` resource defined in `main.tf`.
- `aks_cluster_id`: An output variable that stores the ID of the provisioned AKS cluster. The value for this variable also comes from the `azurerm_kubernetes_cluster` resource defined in `main.tf`.
- `aks_kubeconfig`: An output variable that captures the Kubernetes configuration file of the provisioned AKS cluster. The value for this variable comes from the `azurerm_kubernetes_cluster` resource defined in `main.tf`.

## Code Solution

Here is the shell script code solution that was used to solve this task:

```bash
#!/bin/bash -v

# This script creates an outputs.tf file in the cluster module directory with the necessary output variables.

# Navigate to the cluster module directory
cd path/to/your/cluster-module-directory

# Create the outputs.tf file
cat << EOF > outputs.tf
# Output variable that stores the name of the provisioned AKS cluster.
# The value comes from main.tf.
output "aks_cluster_name" {
  description = "The name of the provisioned AKS cluster."
  value       = azurerm_kubernetes_cluster.aks.name
}

# Output variable that stores the ID of the provisioned AKS cluster.
# The value comes from main.tf.
output "aks_cluster_id" {
  description = "The ID of the provisioned AKS cluster."
  value       = azurerm_kubernetes_cluster.aks.id
}

# Output variable that captures the Kubernetes configuration file of the provisioned AKS cluster.
# The value comes from main.tf.
output "aks_kubeconfig" {
  description = "The Kubernetes configuration file of the provisioned AKS cluster."
  value       = azurerm_kubernetes_cluster.aks.kube_config_raw
  sensitive   = true
}
EOF

# Print a success message
echo "outputs.tf has been successfully created with the necessary output variables."
```
## Including the New Functionality


To include this new functionality:



1. Navigate to your project directory.

2. Switch to the branch that contains these changes (devops).

3. Merge this branch into your main branch.

4. Push the changes to your remote repository.


```bash
cd your-project-directory
git checkout devops
git checkout main
git merge devops
git push origin main
```

## Removing the Feature


If you need to remove this feature in the future, you can delete the `outputs.tf` file from the `aks-cluster-module` directory. Alternatively, you can use either `git revert` or `git reset --hard` to revert the commit that introduced these changes.


```bash
# revert all devops-07 changes
cd your-project-directory
git revert --no-commit commit_hash..HEAD
git push origin main
```

Or, if you want to reset your current HEAD to the specified commit:


```bash
# reset to pre devops-07 state
cd your-project-directory
git reset --hard commit_hash
git push origin main --force
```

Replace `commit_hash` with the hash of the commit that needs to be reverted or reset to.
