# DevOps-08: Define Main Project Configuration for AKS Cluster Provisioning in Terraform

## Overview
This documentation covers the successful completion of the task to define the main project configuration for provisioning an AKS cluster. This involves creating a `main.tf` configuration file in the main project directory (`aks-terraform`), defining the Azure provider block for authentication, creating input variables for `client_id` and `client_secret` in a `variables.tf` file, creating equivalent environment variables, initializing and applying the Terraform project configuration to create the AKS cluster, and testing its functionality.

## Prerequisites
Ensure you have Terraform installed on your system to build and run the Terraform configurations. Also, make sure you have the necessary permissions to create and modify files in your project directory.

## Project Information
The solution includes three scripts:

1. `create_aks_cluster.sh`: This script creates necessary `variables.tf` and `main.tf` files in the main project directory: `aks-terraform`, defines input variables, creates equivalent environment variables, initializes and applies the Terraform project configuration to create the AKS cluster, and tests its functionality.

2. `create_azure_resources.sh`: This script checks if the necessary Azure resources (resource group, service principal, and Key Vault) exist, and creates them if they don't. It then stores the `client_id` and `client_secret` of the service principal as secrets in the Key Vault.

3. `cleanup_azure_resources.sh`: This script deletes the AKS cluster and Key Vault created by `create_azure_resources.sh` and `create_aks_cluster.sh`.

## Including the New Functionality
To include this new functionality:

1. Navigate to your project directory.
2. Switch to the branch that contains these changes (`devops-08`).
3. Merge this branch into your main branch.
4. Push the changes to your remote repository.

```bash
cd your-project-directory
git checkout devops-08
git checkout main
git merge devops-08
git push origin main
```

## Removing the Feature
If you need to remove this feature in the future, you can delete the `main.tf` and `variables.tf` files from the `aks-terraform` directory. Alternatively, you can use either `git revert` or `git reset --hard` to revert the commit that introduced these changes.


```bash
# revert all devops-08 changes
cd your-project-directory
git revert --no-commit commit_hash..HEAD
git push origin main
```

Or, if you want to reset your current HEAD to the specified commit:


```bash
# reset to pre devops-08 state
cd your-project-directory
git reset --hard commit_hash
git push origin main --force
```

Replace commit_hash with the hash of the commit that needs to be reverted or reset to.