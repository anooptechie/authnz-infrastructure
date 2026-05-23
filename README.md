# authnz-infrastructure

Ansible playbook for provisioning and configuring the [authnz](https://github.com/anooptechie/authnz) Auth Service on a fresh Ubuntu server.

## What it does

A single playbook that takes a blank Ubuntu 22.04 server and turns it into a fully configured production environment:

- Updates the apt cache and installs all system dependencies
- Adds the NodeSource repo and installs Node.js 20
- Installs PM2 globally and configures it to start on reboot
- Installs and starts PostgreSQL and Redis
- Creates a dedicated `deploy` user
- Clones the Auth Service repo and installs dependencies
- Configures Nginx as a reverse proxy to the Node.js process
- Sets up PM2 startup script for process persistence across reboots

## Prerequisites

- Ansible installed on your local machine (`pip3 install ansible`)
- A Ubuntu 22.04 server (AWS EC2 or any VPS)
- SSH key access to the server
- Passwordless sudo for the target user (`echo "deploy ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/deploy`)

## Structure

```
authnz-infrastructure/
├── inventory.ini              # Server inventory
├── playbook.yml               # Main playbook entry point
└── roles/
    └── server/
        └── tasks/
            └── main.yml       # All provisioning tasks
```

## Usage

**1. Update the inventory**

Edit `inventory.ini` with your server's IP and SSH key path:

```ini
[auth_servers]
auth-service-prod ansible_host=<YOUR_SERVER_IP> ansible_user=deploy ansible_ssh_private_key_file=~/.ssh/your-key.pem
```

**2. Test connectivity**

```bash
ansible auth_servers -m ping -i inventory.ini
```

**3. Run the playbook**

```bash
ansible-playbook playbook.yml -i inventory.ini
```

## Idempotency

The playbook is fully idempotent — running it multiple times is safe. Ansible checks the current state of the server before each task and only makes changes when something actually needs updating.

## Infrastructure

- **Provider**: AWS EC2
- **Instance**: t3.small (2 vCPU, 2GB RAM, 20GB gp3)
- **OS**: Ubuntu 22.04 LTS
- **Region**: ap-south-1 (Mumbai)

## Related

- [authnz](https://github.com/anooptechie/authnz) — the Auth Service application