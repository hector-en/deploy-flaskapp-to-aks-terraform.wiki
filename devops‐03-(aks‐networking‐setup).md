# DevOps-03: Define Essential Networking Resources for AKS Cluster

## Overview
This documentation covers the successful completion of the task to define essential networking resources within the `main.tf` configuration file of the `networking-module`. This includes creating a Virtual Network (VNet), two subnets for the control plane and worker nodes, and a Network Security Group (NSG) with two inbound rules.

## Prerequisites
Ensure you have Terraform installed on your system to build and run the Terraform configurations. Also, make sure you have the necessary permissions to create and modify files in your project directory.

## Project Information
The script first appends the necessary resources to the existing `main.tf` file in the `networking-module` directory for an AKS cluster. The resources include:

- A Virtual Network (VNet) named `aks-vnet`.
- Two subnets for the control plane and worker nodes, named `control-plane-subnet` and `worker-node-subnet` respectively.
- A Network Security Group (NSG) named `aks-nsg`.

Within the NSG, two inbound rules are defined:

1. `kube-apiserver-rule`: Allows traffic to the kube-apiserver. This rule should only allow inbound traffic from your public IP address.
2. `ssh-rule`: Allows inbound SSH traffic. This rule should also only allow inbound traffic from your public IP address.

To get the current public IP address, the script uses the `curl` command to send a request to `ifconfig.me`, which returns the public IP address of the machine where the script is run.

## Code Solution
Here is the shell script code solution that was used to solve this task:

```bash
#!/bin/bash

: '
This script appends necessary resources to the existing main.tf file in the networking-module directory for an AKS cluster.

To run this script, follow these steps:

1. Save this script as solution_issue07.sh in the parent directory of networking-module.
2. Give execute permissions to the script: chmod +x solution_issue07.sh
3. Run the script: ./solution_issue07.sh
'

# Get public IP address
public_ip=$(curl -s ifconfig.me)

# Append resources to main.tf in networking-module
cat << EOF >> networking-module/main.tf
resource "azurerm_virtual_network" "vnet" {
  name                = "aks-vnet"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  address_space       = var.vnet_address_space
}

resource "azurerm_subnet" "control_plane_subnet" {
  name                 = "control-plane-subnet"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.10.1.0/24"]
}

resource "azurerm_subnet" "worker_node_subnet" {
  name                 = "worker-node-subnet"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.10.2.0/24"]
}

resource "azurerm_network_security_group" "nsg" {
  name                = "aks-nsg"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  security_rule {
    name                       = "kube-apiserver-rule"
    priority                   = 1001
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "6443" # default port for kube-apiserver
    source_address_prefix      = "$public_ip"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "ssh-rule"
    priority                   = 1002
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = "$public_ip"
    destination_address_prefix = "*"
  }
}
EOF
```
## Including the New Functionality
To include this new functionality:

1. Navigate to your project directory.
2. Switch to the branch that contains these changes (`devops-03`).
3. Merge this branch into your main branch.
4. Push the changes to your remote repository.

```bash
cd your-project-directory
git checkout devops-03
git checkout main
git merge devops-03
git push origin main
```
## Removing the Feature
If you need to remove this feature in the future, you can delete the appended resources from the `main.tf` file in the `networking-module` directory. Alternatively, you can use either `git revert` or `git reset --hard` to revert the commit that introduced these changes.

```bash
# revert all devops-03 changes
cd your-project-directory
git revert --no-commit commit_hash..HEAD
git push origin main
```

Or, if you want to reset your current HEAD to the specified commit:


```bash
# reset to pre devops-03 state
cd your-project-directory
git reset --hard commit_hash
git push origin main --force
```

Replace commit_hash with the hash of the commit that needs to be reverted or reset to.