# DevOps-02: Initialize Terraform Project and Create Networking Module for AKS Cluster

## Terraform Project Information (aks-terraform)

The project name is `aks-terraform`. It contains two modules: `networking-module` and `aks-cluster-module`. The `networking-module` is responsible for provisioning all necessary Azure Networking Services required for the AKS cluster.

## Terraform Project Creation and Build

This documentation covers the creation and build of a Terraform project for our application, encapsulating all necessary dependencies and configuration settings. This process enables consistent application packaging and simplifies deployment.

## Prerequisites

Ensure you have Terraform installed on your system to build and run the Terraform configurations.

## Terraform Instructions

### Project Initialization

The Terraform project is initialized using the `terraform init` command in the root directory of the project.

### Module Creation

Two directories are created for the two modules: `networking-module` and `aks-cluster-module`.

### Networking Module Definition

The `networking-module` is defined in a `main.tf` file inside the `networking-module` directory. This file contains the necessary resources for setting up Azure Networking Services.

### Applying the Configuration

The configuration is applied using the `terraform apply` command, which creates the network resources in Azure.

## Including the Feature

To include this new functionality:

1. Navigate to your project directory.
2. Switch to the branch that contains these changes (`devops-02`).
3. Merge this branch into your main branch.
4. Push the changes to your remote repository.

```bash
cd your-project-directory
git checkout devops-02
git checkout main
git merge devops-02
git push origin main
```

## Removing the Feature


If you need to remove this feature in the future, you can use either `git revert` or `git reset --hard`. Here's how to do it:



1. Navigate to your project directory.

2. Revert the commit that introduced these changes.

3. Push the changes to your remote repository.


```bash
# revert all devops-02 changes
cd your-project-directory
git revert --no-commit commit_hash..HEAD
git push origin main
```

Or, if you want to reset your current HEAD to the specified commit:

```bash
# reset to pre devops-02 state
cd your-project-directory
git reset --hard commit_hash
git push origin main --force
```

Replace commit_hash with the hash of the commit that needs to be reverted or reset to.