## DevOps-08: Define Main Project Configuration for AKS Cluster Provisioning in Terraform

This documentation covers the successful completion of the task to define the main project configuration for provisioning an AKS cluster. This involves creating a `main.tf` configuration file in the main project directory (`aks-terraform`), defining the Azure provider block for authentication, creating input variables for `client_id` and `client_secret` in a `variables.tf` file, creating equivalent environment variables, initializing and applying the Terraform project configuration to create the AKS cluster, and testing its functionality.

The solution includes two scripts:

1. `azure.sh`: This script contains functions for creating and deleting Azure resources. The `create_azure_resources` function checks if the AKS cluster and Key Vault exist, and creates them using the `create_keyvault_and_store_secrets` function if they don't. The `delete_azure_resources` function deletes the AKS cluster and Key Vault.

2. `create_aks_cluster.sh`: This script sources functions from `azure.sh` to check if the AKS cluster and Key Vault exist, and creates them if they don't. It also asks the user if they're happy with the created modules and if the AKS cluster information is correct. If the user answers "rename", it deletes the AKS cluster and Key Vault and asks the user for their desired values.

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
If you need to remove this feature in the future, you can delete the main.tf and variables.tf files from the aks-terraform directory. Alternatively, you can use either git revert or git reset --hard to revert the commit that introduced these changes.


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
```bash

Replace commit_hash with the hash of the commit that needs to be reverted or reset to.