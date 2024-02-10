# Seamless Flask App Deployment on AKS with Rolling Updates via Terraform and Kubernetes 
## Table of Contents
1. [Description](#description)
2. [Overall Project Structure So Far](#overall-project-structure-so-far)
3. [Recent Developments and Additions](#recent-developments-and-additions)
4. [Automation Process via Bash Scripts](#automation-process-via-bash-scripts)
5. [Deployment Strategy and Application Overview](#deployment-strategy-and-application-overview)
6. [Deployment Manifest Steps](#deployment-manifest-steps)
7. [Testing and Validation](#testing-and-validation)
8. [Internal and External Access Plans](#internal-and-external-access-plans)
9. [Cluster Inclusion and Exclusion](#cluster-inclusion-and-exclusion)
10. [Next Steps](#next-steps)
### Description
This wiki entry outlines the deployment of a Flask web application onto an Azure Kubernetes Service (AKS) cluster, a critical milestone in our Web-App-DevOps-Project. The deployment process leverages Terraform for Infrastructure as Code (IaC) to provision the necessary cloud resources, employs Docker for containerization to package the application, and utilizes Kubernetes for Configuration as Code (CaC) to orchestrate the container deployment. Bash scripts are instrumental in automating these processes, ensuring a seamless integration of IaC and CaC practices for an efficient and automated rollout.

### Overall Project Structure So Far:
The project structure has evolved to include the following components:
- **Original Web Application**: A Flask-based application that allows users to manage and track orders.
- **Containerization**: The application has been containerized using Docker, ensuring consistent environments across development, testing, and production.
- **Infrastructure as Code (IaC)**: Terraform is used to define networking resources required for the application, adhering to IaC practices.
- **Modular Configuration**: The Terraform configuration is split into two modules: `networking-module` for defining VNet and related resources, and `aks-cluster-module` for AKS-specific configurations. This modular approach enhances isolation, reusability, and flexibility.
- **Script-Driven Workflow**:  Core scripts like `aks-create-cluster.sh` and `aks-deploy-cluster.sh` direct the deployment flow, complemented by helper scripts such as `azure.sh` and `terraform.sh` for task-specific automation, alongside solution scripts that streamline Terraform file creation within modules.
- **Continuous Integration/Continuous Deployment (CI/CD)**: We are in the process of refining our CI/CD pipeline for automated testing and deployment.

### Recent Developments and Additions:
- **Script Creation**: Developed `aks-deploy-cluster.sh` to manage the deployment of the Flask application onto the AKS cluster, and `kubernetes.sh` to handle Kubernetes operations.
- **Kubernetes Manifests**: Introduced `application-manifest.yaml` to define both the Kubernetes Deployment and Service for the Flask application, facilitating internal communication within the AKS cluster.
- **Service Configuration**: Added a new Kubernetes Service manifest to the existing Deployment manifest, setting up `flask-app-service` for internal traffic routing within the AKS cluster.
- **Deployment Verification**: Implemented verification steps post-deployment using `kubectl get` commands to ensure all components are operational and configured correctly.
- **Testing and Validation**: Conducted thorough functionality testing of the web application through port forwarding, confirming the application's features and performance.

### Automation Process via Bash Scripts:
The automation of the AKS cluster deployment and application rollout is a sophisticated orchestration involving a collection of Bash scripts, each fulfilling distinct roles within the project's lifecycle. These scripts are integral to the automation framework that facilitates infrastructure provisioning, application deployment, and Kubernetes resource management.

- **Main Orchestration Scripts**:
 - + `aks-create-cluster.sh`: Orchestrates the initial setup and provisioning of the AKS cluster, utilizing Terraform as the Infrastructure as Code (IaC) tool for infrastructure creation.
 - + `aks-deploy-cluster.sh`: Manages the deployment of the Flask application onto the provisioned AKS cluster, employing Kubernetes manifests for configuration and launch, aligning with the Configuration as Code (CaC) practices.

- **Automation Suite Helper Scripts**:
   These scripts contain functions that are sourced by the main orchestration scripts to modularize the automation logic. They provide specific functionalities required during different stages of the deployment process.
  + `terraform.sh`: Provides functions for initializing and applying Terraform configurations, managing the state of the cloud infrastructure as code. It ensures that the AKS cluster and associated networking resources are provisioned following the defined Terraform plans.
  + `azure.sh`: Contains functions for managing Azure-specific resources and handling authentication via Azure CLI. It includes error handling capabilities to manage the Azure service interactions effectively.
  + `kubernetes.sh`: Offers a suite of functions for managing Kubernetes resources. It is used for applying Kubernetes manifests, monitoring rollout status, and retrieving pod information, crucial for the successful deployment and operation of the application within the cluster.

### Deployment Strategy and Application Overview:
The chosen strategy for deployment is Rolling Updates, which aligns with the high availability requirements of our Flask order management system. This approach allows for uninterrupted service as new features are released, adhering to the project's goal of seamless updates. By incrementally updating pods, we ensure that no more than one pod is taken out of service at a time, maintaining the application's responsiveness during the deployment process. The Flask application, containerized via Docker and managed through Terraform-defined networking resources, offers an intuitive interface for tracking business orders.

### Deployment Manifest Steps:
To address the issue of creating a Kubernetes manifest for Flask app deployment on AKS, the following steps were taken:
1. **Script Development**: Authored `aks-deploy-cluster.sh` to manage deployment, sourcing functions from `kubernetes.sh`.
2. **Variable Definitions**: Specified variables for Terraform configurations and Kubernetes manifest paths.
3. **Terraform Outputs Retrieval**: Utilized Terraform to fetch resource group and AKS cluster names.
4. **Kubectl Configuration**: Configured `kubectl` with AKS credentials to communicate with the cluster.
5. **Manifest Application**: Applied the `application-manifest.yaml` to create and manage resources within the AKS cluster.
6. **Deployment Monitoring**: Monitored the rollout status to ensure successful completion.
7. **Pod Verification**: Confirmed that all pods were running as expected by listing them based on specified selectors.

## Testing and Validation:
The deployment's integrity was rigorously confirmed through a series of automated tests and verifications using `kubernetes.sh`:
- **Rollout Status Check**: Utilized `check_rollout_status` to ensure the deployment's successful completion.
- **Pods Verification**: Employed `get_pods_by_selector` to confirm that all pods were operational.
- **Service Accessibility**: Executed `verify_service_status` to check the correct provisioning and functioning of internal services.
- **Application Interaction**: Conducted port forwarding with `start_port_forwarding` and accessed the application using `access_application` to validate end-user interaction within the cluster.
These comprehensive checks, orchestrated by `aks-deploy-cluster.sh` and `kubernetes.sh` scripts, solidify the application's functionality and reliability in the AKS environment.

### Internal and External Access Plans:
For internal distribution, we plan to use Kubernetes services and ingress controllers to expose the application within our network securely. For external access, we will configure secure ingress resources with TLS/SSL certificates and implement authentication controls to maintain security while providing access to users outside our organization.

### Cluster Inclusion and Exclusion

Managing the lifecycle of the AKS and Kubernetes clusters is crucial for maintaining the balance between resource availability and cost efficiency. To include or remove the AKS cluster from the environment:

#### Including the AKS Cluster:
1. **Provisioning**: Use the `aks-create-cluster.sh` script to provision a new AKS cluster. This script will invoke Terraform to create the necessary cloud resources.
2. **Deployment and Configuration**: Execute the `aks-deploy-cluster.sh` script, which handles both the deployment of the Flask application and the application of Kubernetes configurations using `kubectl apply -f application-manifest.yaml`. This sets up the required deployments and services within the newly created AKS cluster, specifically the `flask-app-deployment` and `flask-app-service`.

#### Removing the AKS Cluster:
To safely remove the AKS cluster and clean up the associated resources, follow these steps:

1. **Draining Nodes**: Begin by draining the nodes using `kubectl drain <node-name>`, replacing `<node-name>` with the actual name of the node you wish to drain, such as `aks-nodepool1-12345678-vmss000000`.
2. **Deleting Kubernetes Resources**: Execute the `aks-delete-cluster.sh` script, which contains functions to systematically remove all Kubernetes resources including the `flask-app-deployment` and `flask-app-service`.
3. **Destroying the Cluster with Terraform**: The same `aks-delete-cluster.sh` script will also handle the invocation of `terraform destroy` to de-provision the AKS cluster and its associated resources.
4. **Cleanup Verification**: Ensure that the script performs a final verification check to confirm that all resources have been successfully removed from Azure.

By following these steps and utilizing the provided scripts, you can effectively manage the inclusion and removal of the AKS cluster from your environment without leaving behind any residual resources that could incur costs or affect future deployments.

Always ensure to back up any essential data and confirm that all resources are no longer needed before proceeding with the cluster removal process.

### Next Steps:
As we progress, we aim to fully automate the AKS cluster lifecycle, enhance security measures, and refine our CI/CD pipeline for increased deployment efficiency. This wiki serves as the foundational documentation for these ongoing rollout improvements. We will continue to document each development phase, ensuring transparency and clarity in our DevOps practices.