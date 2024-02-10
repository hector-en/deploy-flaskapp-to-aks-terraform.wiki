# Seamless Flask App Deployment on AKS with Rolling Updates via Terraform and Kubernetes 
## Wiki Description: This wiki entry captures the deployment of a Flask web application onto an Azure Kubernetes Service (AKS) cluster, marking a significant step in our Web-App-DevOps-Project. The process is orchestrated using Terraform for infrastructure as code and Kubernetes for container orchestration, with Bash scripts to automate the rollout.
### Overall Project Structure So Far:
The project structure has evolved to include the following components:
- **Original Web Application**: A Flask-based application that allows users to manage and track orders.
- **Containerization**: The application has been containerized using Docker, ensuring consistent environments across development, testing, and production.
- **Infrastructure as Code (IaC)**: Terraform is used to define networking resources required for the application, adhering to IaC practices.
- **Modular Configuration**: The Terraform configuration is split into two modules: `networking-module` for defining VNet and related resources, and `aks-cluster-module` for AKS-specific configurations. This modular approach enhances isolation, reusability, and flexibility.
- **Automation Scripts**: Bash scripts such as `solution_issue06.sh`, `solution_issue07.sh`, `solution_issue08.sh`, `solution_issue09.sh`, and `solution_issue10.sh` automate the creation of `.tf` files within each module directory, streamlining the setup process.
- **Continuous Integration/Continuous Deployment (CI/CD)**: We are in the process of refining our CI/CD pipeline for automated testing and deployment.

+ ### Recent Developments and Additions:
+ - **Kubernetes Manifests**: Introduced `application-manifest.yaml` to define both the Kubernetes Deployment and Service for the Flask application, facilitating internal communication within the AKS cluster.
+ - **Service Configuration**: Added a new Kubernetes Service manifest to the existing Deployment manifest, setting up `flask-app-service` for internal traffic routing within the AKS cluster.
+ - **Deployment Verification**: Implemented verification steps post-deployment using `kubectl get` commands to ensure all components are operational and configured correctly.
+ - **Testing and Validation**: Conducted thorough functionality testing of the web application through port forwarding, confirming the application's features and performance.

### Automation Process via Bash Scripts:
The automation of the deployment process is orchestrated by the main script `aks-create-cluster.sh`, which utilizes a suite of helper scripts (`azure.sh` and `terraform.sh`) to manage Azure resources, handle Terraform files, and ensure error recovery and state management. These scripts automate the creation and deletion of resources like Service Principals and Key Vaults, check for necessary tool installations, and authenticate with Azure CLI. This comprehensive automation suite facilitates a seamless and automated process for AKS cluster provisioning and management.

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

### Testing and Validation:
The deployment was validated through specific tests represented in the solution code:
- **Rollout Status Check**: Ensured the deployment completed successfully using `check_rollout_status` from `kubernetes.sh`.
- **Pods Verification**: Verified that the pods were up and running using `get_pods_by_selector` from `kubernetes.sh`. These tests confirm the functionality and reliability of the application within the AKS environment.

### Internal and External Access Plans:
For internal distribution, we plan to use Kubernetes services and ingress controllers to expose the application within our network securely. For external access, we will configure secure ingress resources with TLS/SSL certificates and implement authentication controls to maintain security while providing access to users outside our organization.

### Next Steps:
As we progress, we aim to fully automate the AKS cluster lifecycle, enhance security measures, and refine our CI/CD pipeline for increased deployment efficiency. This wiki serves as the foundational documentation for these ongoing improvements. We will continue to document each development phase, ensuring transparency and clarity in our DevOps practices.