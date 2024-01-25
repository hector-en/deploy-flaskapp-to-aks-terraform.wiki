# DevOps-02: Define Input Variables for Networking Module in Terraform Project

## Overview
This documentation covers the successful completion of the task to define input variables for the `networking-module` in our Terraform project (Issue#6). The project structure was refined by splitting the configuration into two separate modules: `aks-cluster-module` and `networking-module`.

## Prerequisites
Ensure you have Terraform installed on your system to build and run the Terraform configurations. Also, make sure you have the necessary permissions to create and modify files in your project directory.

## Project Information
The approach of splitting the configuration provides several benefits:

1. **Isolation**: Each module is responsible for a specific part of the infrastructure (AKS cluster and networking). This separation of concerns makes the configuration easier to understand and maintain.
2. **Reusability**: Modules can be reused across different environments (dev, staging, production), making the configuration DRY (Don’t Repeat Yourself).
3. **Flexibility**: Modules can be developed and versioned independently. This modularity allows for more flexible configuration and scaling.

The script first creates a `variables.tf` file in each module directory with the appropriate variables. Then, it creates a `main.tf` file that uses these variables to create a resource group. More resources can be added to `main.tf` as needed for the AKS cluster and networking setup.

## Code Solution
Here is the shell script code solution that was used to solve this task:

```bash
# Create variables.tf in aks-cluster-module
cat << EOF > aks-cluster-module/variables.tf
variable "resource_group_name" {
  description = "Represents the Resource Group where AKS cluster resources will be deployed."
  type        = string
  default     = "aks-cluster-rg"
}
EOF

# Create main.tf in aks-cluster-module
cat << EOF > aks-cluster-module/main.tf
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
EOF

# Create variables.tf in networking-module
cat << EOF > networking-module/variables.tf
variable "resource_group_name" {
  description = "Represents the Resource Group where networking resources will be deployed."
  type        = string
  default     = "networking-rg"
}

variable "location" {
  description = "Specifies the Azure region where networking resources will be deployed."
  type        = string
  default     = "UK South"
}

variable "vnet_address_space" {
  description = "Defines the address space for the Virtual Network in the main configuration."
  type        = list(string)
  default     = ["10.10.0.0/16"]
}
EOF

# Create main.tf in networking-module
cat << EOF > networking-module/main.tf
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
EOF
## Including the New Functionality
To include this new functionality, you need to run the shell script in your project directory. This will create the necessary `variables.tf` and `main.tf` files in both the `aks-cluster-module` and `networking-module` directories.

## Removing the Feature
If you need to remove this feature in the future, you can delete the created `variables.tf` and `main.tf` files from the `aks-cluster-module` and `networking-module` directories. Alternatively, you can use either `git revert` or `git reset --hard` to revert the commit that introduced these changes.