<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

## Description

The AreaDeployer project is highly flexible and can be adapted to any application, provided a few setup guidelines are followed. This documentation covers all the necessary steps to configure and deploy your application online seamlessly.

## Table Of Content
- [Create Compatible Azure VM](#create-compatible-azure-vm)
- [CI Integration](#ci-integration)
    - [CI Description](#ci-description)
    - [Update Inventory](#update-inventory)
    - [Upadate Flask Webhook](#update-flask-webhook)
    - [Update App Requirements](#update-app-requirements)
    - [Create Nginx Configuration](#create-nginx-configuration)
- [Deployer Integration](#deployer-integration)
- [HTTPS Support](#https-support)

## Create Compatible Azure VM
To deploy your application online, you first need to create an Azure Virtual Machine, as the deployment process is designed to work specifically with Azure.

To do so, connect to your Azure account, go to the `Virtual Machine` section, and click on `Create` -> `Azure virtual machine`.

On the first page, fill in the following fields:  
- `Resource group`: Create one if you don't already have one, or select the group you want it to belong to.  
- `Virtual machine name`: The name to assign to your virtual machine.  
- `Region`: Choose the Azure region that best suits your application. Note that not all VM sizes are available in all regions.  
- `Image`: Select **Debian 12 "Bookworm" - x64 Gen2**.  
- `VM Architecture`: Select **x64**.  
- `Username`: The username you will use to connect via SSH to your virtual machine.  
- `SSH public key source`: Select **Use existing public key**.  
- `SSH public key`: Provide your SSH public key.  
- `Select inbound ports`: Tick **SSH (22)**, **HTTP (80)** and **HTTPS (443)** if you want to support it.  

---

**Note**  
- All values not mentioned should remain as default.  

---

Once these values are filled, click on `Review + Create` and then `Create`.

For Ansible deployment, you will need to store two pieces of information from your newly created virtual machine:  

- **Username**: The username you specified when creating the machine.  
- **Public IP**: The public IP address of the virtual machine. You can find it by clicking the `Go to resource` button or by accessing your virtual machine settings from the Azure home page.

## CI Integration

### CI Description

This project is designed to fit the Area project's architecture, but you can adapt it to deploy your own application with some modifications. The deployment pipeline uses a Flask server to create a webhook that triggers deployments. If you'd prefer a different technology to manage webhooks, you'll need to update the `ansible/roles/webhooks` configuration to deploy your chosen webhook system on the VM.

When the webhook is triggered, the Flask app executes an Ansible pull to deploy your application using the configurations defined in the `ansible/pull/` folder.

### Update Inventory

To deploy the entire CI/CD pipeline on your VM, you need to provide some mandatory information for Ansible in the ansible/production.yml file:

- **ansible_host**: The public IP address of your VM.
- **ansible_port**: The SSH connection port (default is 22).
- **ansible_ssh_user**: The username created during the VM setup.
- **ansible_ssh_private_key_file**: The path to your private SSH key file.

### Update Flask Webhook
Several Flask server files have been preconfigured to work with the user `ar3m`. If you wish to maintain the current setup, you only need to replace the `ar3m` user with the username of your virtual machine in the following files:

- `ansible/roles/webhook/files/flask.service`
- `ansible/roles/webhook/tasks/main.yml`

Lastly, you will need to edit the `ansible/roles/webhook/files/server.py` file to define how notifications sent to your webhook are handled, depending on the service sending them.

### Update App Requirements

Depending on what you use to run your web application, you may need configuration files such as `.env` files. The configuration in `ansible/roles/app-config/tasks/main.yml` is designed to allow you to copy these files into your VM without needing to push them to your Git repository, for example.

Simply replace the following line:  
`{ src: ../files/back.env, dest: /tmp/, owner: ar3m, group: ar3m, mode: '0644' }`  
with:  
- **`src`**: The file to be copied (located in the `files/` folder).  
- **`dest`**: The destination path in the VM where the file will be copied.  
- **`owner / group`**: The user of your VM.

### Create Nginx Configuration
After starting your application, it will be accessible locally on the VM but not available externally. To make it accessible, you need to configure a reverse proxy using Nginx. 

In a `default.conf` file that you will create on `ansible/roles/nginx/files/` folder, you can write the following proxy configuration:

```nginx
server {
    listen 80;
    # server_name domain.com www.domain.com; (Uncomment and configure if you have a DNS linked to your VM for HTTPS)

    location / {
        proxy_pass http://127.0.0.1:8080/; # Replace 8080 with the port used by your application
        proxy_set_header Host $host; # Forwarded host
        proxy_set_header X-Real-IP $remote_addr; # Client's real IP
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # Proxy forwarding chain
        proxy_set_header X-Forwarded-Proto $scheme; # Protocol (HTTP or HTTPS)
    }
}
```

This reverse proxy configuration will forward requests from port `80` of your VM to the application running on port `8080`.

You can also configure additional `location` blocks to forward traffic to other endpoints, such as a deployment webhook, API documentation, or any other service your application provides.

## Deployer Integration

## HTTPS Support