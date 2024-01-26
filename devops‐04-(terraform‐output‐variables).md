# DevOps-04: Define Output Variables for Terraform Networking Module

## Overview
This documentation covers the successful completion of the task to define output variables within the `outputs.tf` configuration file of the `networking-module`. These output variables enable us to access and utilize information from the networking module when provisioning the AKS cluster module.

Output variables are a crucial part of Terraform modules as they allow data to be shared between modules. In this context, they will be used to share networking configuration details such as subnet IDs, VNet ID, and NSG ID with the AKS cluster module.

## Prerequisites
Ensure you have Terraform installed on your system to build and run the Terraform configurations. Also, make sure you have the necessary permissions to create and modify files in your project directory.

## Project Information
The script first creates an `outputs.tf` file in the `networking-module` directory with the appropriate output variables. The output variables defined include:

- `vnet_id`: Stores the ID of the Virtual Network (VNet). This will be used within the cluster module to connect the cluster to the defined VNet.
- `control_plane_subnet_id`: Holds the ID of the control plane subnet within the VNet. This will be used to specify the subnet where the control plane components of the AKS cluster will be deployed to.
- `worker_node_subnet_id`: Stores the ID of the worker node subnet within the VNet. This will be used to specify the subnet where the worker nodes of the AKS cluster will be deployed to.
- `networking_resource_group_name`: Provides the name of the Azure Resource Group where the networking resources were provisioned. This will be used to ensure the cluster module resources are provisioned within the same resource group.
- `aks_nsg_id`: Stores the ID of the Network Security Group (NSG). This will be used to associate the NSG with the AKS cluster for security rule enforcement and traffic filtering.

## Code Solution
Here is the shell script code solution that was used to solve this task:

```bash
#!/bin/bash -v

: '
This script creates an outputs.tf file in the networking-module directory with the necessary output variables.

The task was to define output variables for the networking-module. These variables will be used to access and utilize information from the networking module when provisioning the AKS cluster module.

The script creates an outputs.tf file with the following output variables:

- vnet_id: Stores the ID of the Virtual Network (VNet). This will be used within the cluster module to connect the cluster to the defined VNet.
- control_plane_subnet_id: Holds the ID of the control plane subnet within the VNet. This will be used to specify the subnet where the control plane components of the AKS cluster will be deployed to.
- worker_node_subnet_id: Stores the ID of the worker node subnet within the VNet. This will be used to specify the subnet where the worker nodes of the AKS cluster will be deployed to.
- networking_resource_group_name: Provides the name of the Azure Resource Group where the networking resources were provisioned. This will be used to ensure the cluster module resources are provisioned within the same resource group.
- aks_nsg_id: Stores the ID of the Network Security Group (NSG). This will be used to associate the NSG with the AKS cluster for security rule enforcement and traffic filtering.

To run this script, follow these steps:

1. Save this script as solution_issue08.sh in the parent directory of networking-module.
2. Give execute permissions to the script: chmod +x solution_issue08.sh
3. Run the script: ./solution_issue08.sh
'

# Create outputs.tf in networking-module
cat << EOF > networking-module/outputs.tf
output "vnet_id" {
  description = "The ID of the Virtual Network"
  value       = azurerm_virtual_network.vnet.id
}

output "control_plane_subnet_id" {
  description = "The ID of the control plane subnet within the VNet"
  value       = azurerm_subnet.control_plane_subnet.id
}

output "worker_node_subnet_id" {
  description = "The ID of the worker node subnet within the VNet"
  value       = azurerm_subnet.worker_node_subnet.id
}

output "networking_resource_group_name" {
  description = "The name of the Azure Resource Group where the networking resources were provisioned"
  value       = azurerm_resource_group.rg.name
}

output "aks_nsg_id" {
  description = "The ID of the Network Security Group (NSG)"
  value       = azurerm_network_security_group.nsg.id
}
EOF
```
## Including the New Functionality
To include this new functionality:

1. Navigate to your project directory.
2. Switch to the branch that contains these changes (`devops`).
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
If you need to remove this feature in the future, you can delete the `outputs.tf` file from the `networking-module` directory. Alternatively, you can use either `git revert` or `git reset --hard` to revert the commit that introduced these changes.

```bash
# revert all devops changes
cd your-project-directory
git revert --no-commit commit_hash..HEAD
git push origin main
```

Or, if you want to reset your current HEAD to the specified commit:


```bash
# reset to pre devops-04 state
cd your-project-directory
git reset --hard commit_hash
git push origin main --force
```

Replace commit_hash with the hash of the commit that needs to be reverted or reset to.