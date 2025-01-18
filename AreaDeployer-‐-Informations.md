<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# AreaDeployer Informations
## Table Of Content
- [Description](#description)
- [Technical Stack](#technical-stack)
- [Setup Requirements](#setup-requirements)
- [Contact](#contact)

## Description  

AreaDeployer is a complementary project designed to enhance the **Area** initiative—a web and mobile application for creating action-reaction workflows. This bonus project focuses on automating the deployment process by providing a complete CI/CD pipeline solution.  

The primary goal of AreaDeployer is to enable seamless online deployment of the [AR3M application](https://github.com/mlargeot/Area) on an Azure Virtual Machine (VM). This pipeline supports HTTP deployment, with optional HTTPS support, ensuring flexibility for various hosting requirements.  

Key features of AreaDeployer include:  
- Automated configuration and setup of the deployment environment.  
- Support for continuous integration and delivery workflows.  
- Streamlined deployment of the AR3M application using Ansible.  

Through this project, users gain practical experience in DevOps practices, including CI/CD pipeline creation, infrastructure automation, and deployment strategies for scalable applications.

## Technical Stack  

This project employs a combination of technologies to implement and manage the CI/CD pipeline effectively:  

- **Ansible-Playbook**: Deploys the entire CI/CD pipeline into the Azure virtual machine, setting up the necessary infrastructure and configuration.  
- **Python/Flask**: Runs a lightweight server inside the virtual machine, listening for incoming POST requests on the `/deploy` endpoint. When triggered, it executes `ansible-pull` locally to manage deployment tasks.  
- **Ansible-Pull**: Operates within the virtual machine to clone the Ansible deployment configuration repository and execute it in a local context (`localhost`).  
- **Azure**: Provides the virtual machine that hosts the application and supports the CI/CD processes, ensuring flexibility and reliability.  
- **Nginx**: Acts as a reverse proxy within the virtual machine, managing traffic to the deployed application and serving requests efficiently.  
- **Certbot**: Optionally integrates with Nginx to provide HTTPS support by automating the creation and renewal of SSL/TLS certificates.  

These features combine to provide an automated, flexible, and secure deployment solution tailored to the AR3M application's requirements.

## Setup Requirements
This project is designed to automatically deploy the entire CI/CD pipeline, minimizing the setup requirements. The only prerequisites for installation are:  

1. `Azure Virtual Machine`: A VM running **Debian 12 (Bookworm)**, where the deployment will take place.  
2. `Ansible-Playbook`: Installed on the machine that will configure the VM and set up all necessary files for the CI/CD pipeline and the deployment of your application within the VM.  

Additionally, the documentation provides comprehensive guidance on how to create and modify configuration files to tailor the deployment process to your specific application needs.

## Contact
<table>
    <tbody>
        <tr>
            <td align="center">
                <a href="https://github.com/MaxenceLgt">
                    <img src="https://avatars.githubusercontent.com/u/114743051?v=4?s=100" width="100px;" alt="MaxenceLgt"/>
                    <br />
                    <sub><b>maxence.largeot@epitech.eu</b></sub>
                </a>
            </td>
        </tr>
    </tbody>
</table>

---
Previous Page: [Home](https://github.com/MaxenceLgt/AreaDeployer/wiki/)  
Next Page: [Build & Run](https://github.com/MaxenceLgt/AreaDeployer/wiki/AreaDeployer-%E2%80%90-Build-&-Run)