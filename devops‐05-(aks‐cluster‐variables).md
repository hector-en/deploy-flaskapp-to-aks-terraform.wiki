# DevOps-05: Define Input Variables for AKS Cluster Module

## Overview

This documentation covers the successful completion of the task to define input variables within the `variables.tf` configuration file of the `aks-cluster-module`. These input variables allow customization of various aspects of the AKS cluster.

Input variables are a crucial part of Terraform modules as they allow data to be shared between modules. In this context, they will be used to share networking configuration details such as subnet IDs, VNet ID, and NSG ID with the AKS cluster module.

## Prerequisites

Ensure you have Terraform installed on your system to build and run the Terraform configurations. Also, make sure you have the necessary permissions to create and modify files in your project directory.

## Project Information

The script first creates a `variables.tf` file in the `aks-cluster-module` directory with the appropriate input variables. The input variables defined include:

- `aks_cluster_name`: Represents the name of the AKS cluster to be created.
- `cluster_location`: Specifies the Azure region where the AKS cluster will be deployed.
- `dns_prefix`: Defines the DNS prefix of the cluster.
- `kubernetes_version`: Specifies the Kubernetes version the cluster will use.
- `service_principal_client_id`: Provides the Client ID for the service principal associated with the cluster.
- `service_principal_secret`: Supplies the Client Secret for the service principal.

Additionally, it includes the output variables from the networking module as input variables for this module:

- `resource_group_name`
- `vnet_id`
- `control_plane_subnet_id`
- `worker_node_subnet_id`
- `aks_nsg_id`

## Code Solution

Here is the shell script code solution that was used to solve this task:

```bash
#!/bin/bash -v

# This script creates a variables.tf file in the cluster module directory with the necessary input variables.
# The task was to define input variables for the AKS cluster module. These variables will allow customization of various aspects of the AKS cluster.
# Instructions to run this script:
# 1. Save this script as solution_issue09.sh in the parent directory of cluster-module-directory.
# 2. Give execute permissions to the script: chmod +x solution_issue09.sh
# 3. Run the script: ./solution_issue09.sh

# Navigate to the cluster module directory
cd aks-cluster-module

# Create the variables.tf file
cat << EOF > variables.tf
# Input variable for the name of the AKS cluster to be created.
# This value will be used when creating the AKS resource in Azure.
variable "aks_cluster_name" {
  description = "The name of the AKS cluster to be created."
  type        = string
}

# Input variable for the Azure region where the AKS cluster will be deployed.
# This value determines the physical location of your AKS cluster.
variable "cluster_location" {
  description = "The Azure region where the AKS cluster will be deployed."
  type        = string
}

# Input variable for the DNS prefix of the cluster.
# This value is used to create a unique fully qualified domain name (FQDN) for the AKS cluster.
variable "dns_prefix" {
  description = "The DNS prefix of the cluster."
  type        = string
}

# Input variable for the Kubernetes version the cluster will use.
# This value determines which version of Kubernetes your AKS cluster will run.
variable "kubernetes_version" {
  description = "The Kubernetes version the cluster will use."
  type        = string
}

# Input variable for the Client ID for the service principal associated with the cluster.
# This value is used for Azure Active Directory authentication when the AKS cluster interacts with other Azure services.
variable "service_principal_client_id" {
  description = "The Client ID for the service principal associated with the cluster."
  type        = string
}

# Input variable for the Client Secret for the service principal.
# This value is used for Azure Active Directory authentication when the AKS cluster interacts with other Azure services.
variable "service_principal_secret" {
  description = "The Client Secret for the service principal."
  type        = string
}

# Input variables from the networking module
# These values are outputs from the networking module and are used to connect the AKS cluster to the correct network resources.

# The name of the Azure Resource Group where the networking resources were provisioned.
variable "resource_group_name" {
  description = "The name of the Azure Resource Group for networking resources."
  type        = string
}

# The ID of the Virtual Network (VNet).
# This value is used to connect the AKS cluster to the VNet.
variable "vnet_id" {
  description = "The ID of the Virtual Network (VNet)."
  type        = string
}

# The ID of the control plane subnet within the VNet.
# This value is used to specify the subnet where the control plane components of the AKS cluster will be deployed.
variable "control_plane_subnet_id" {
  description = "The ID of the control plane subnet within the VNet."
  type        = string
}

# The ID of the worker node subnet within the VNet.
# This value is used to specify the subnet where the worker nodes of the AKS cluster will be deployed.
variable "worker_node_subnet_id" {
  description = "The ID of the worker node subnet within the VNet."
  type        = string
}

# The ID of the Network Security Group (NSG).
# This value is used to associate the NSG with the AKS cluster for security rule enforcement and traffic filtering.
variable "aks_nsg_id" {
  description = "The ID of the Network Security Group (NSG)."
  type        = string
}
EOF

# Print a success message
echo "variables.tf has been successfully created with the necessary input variables."
```

## Including the New Functionality


To include this new functionality:



1. Navigate to your project directory.

2. Switch to the branch that contains these changes (devops-05).

3. Merge this branch into your main branch.

4. Push the changes to your remote repository.


```bash
cd your-project-directory
git checkout devops-05
git checkout main
git merge devops-05
git push origin main
```

## Removing the Feature

If you need to remove this feature in the future, you can delete the `variables.tf` file from the `aks-cluster-module` directory. Alternatively, you can use either `git revert` or `git reset --hard` to revert the commit that introduced these changes.


```bash
# revert all devops-05 changes
cd your-project-directory
git revert --no-commit commit_hash..HEAD
git push origin main
```

Or, if you want to reset your current HEAD to the specified commit:


```bash
# reset to pre devops-05 state
cd your-project-directory
git reset --hard commit_hash
git push origin main --force
```

Replace `commit_hash` with the hash of the commit that needs to be reverted or reset to.