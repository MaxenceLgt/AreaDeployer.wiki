<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# Build & Run the Project

## Table of Content
- [Prerequiests](#prerequiests)
    - [Ansible Playbook Installation on Linux](#ansible-playbook-installation-on-linux)
    - [Ansible Playbook Installation on Windows](#ansible-playbook-installation-on-windows)
- [Run the Project](#run-the-project)
    - [VM Setup Informations](#vm-setup-informations)
    - [Preparing Files for Deployment](#preparing-files-for-deployment)
    - [Running the Ansible Playbook](#running-the-ansible-playbook)

## Prerequiests

To build and start the deployer, you will need an Azure virtual machine with the following specifications:

- **Operating System:** Debian 12 Bookworm  
- **Network Access:** SSH, HTTPS, and HTTP

For detailed documentation on prerequisites and instructions for building the virtual machine, refer to the [complete guide](https://github.com/MaxenceLgt/AreaDeployer/wiki/AreaDeployer-%E2%80%90-Project-Integration).

Additionally, you will need `ansible-playbook` to install the automatic deployment configuration. Ensure that `ansible-playbook` is installed on your machine before proceeding.


### Ansible Playbook Installation on Linux

You can install `ansible-playbook` using the following command:
```sh
sudo apt update
sudo apt install ansible ansible-core
```

### Ansible Playbook Installation on Windows

Since Ansible is not natively available on Windows operating systems, you must run the project from an operating system that supports Ansible installation. For more information, refer to the [official documentation](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html#installing-ansible-on-windows).

## Run the Project

### VM Setup Information  

To deploy the entire CI/CD pipeline on your VM, you need to provide some mandatory information for Ansible in the `ansible/production.yml` file:  

- **ansible_host**: The public IP address of your VM.  
- **ansible_port**: The SSH connection port (default is 22).  
- **ansible_ssh_user**: The username created during the VM setup.  
- **ansible_ssh_private_key_file**: The path to your private SSH key file.

### Preparing Files for Deployment  

Depending on how your application works and how it needs to be started, you may need to create specific files to copy to the VM (e.g., environment files, Nginx configuration, etc.).  

For more details, refer to the [Project Configuration Guide](https://github.com/MaxenceLgt/AreaDeployer/wiki/AreaDeployer-%E2%80%90-Project-Integration).  

### Running the Ansible Playbook  

Once the CICD setup and all required application files are prepared for deployment on your Ansible-configured VM, execute the following command:  

```sh  
ansible-playbook -i ansible/production.yml ansible/playbook.yml  
```  

If you need to deploy or redeploy a specific task, such as the Flask server, include the `--tags` flag in your command:  

```sh  
ansible-playbook -i ansible/production.yml ansible/playbook.yml --tags #tag (e.g., hooks)  
```
---
Previous Page: [AreaDeployer Informations](https://github.com/MaxenceLgt/AreaDeployer/wiki/AreaDeployer-%E2%80%90-Informations)  
Next Page: [AreaDeployer Project Integration](https://github.com/MaxenceLgt/AreaDeployer/wiki/AreaDeployer-%E2%80%90-Project-Integration)
