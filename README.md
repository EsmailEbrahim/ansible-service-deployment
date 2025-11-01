# Ansible Automation for service Deployment
This project automates deployment of service on the remote Ubuntu server (<service_ip>).

## 📦 Requirements
- Ansible >= 2.15 (If not, run: `sudo apt update && sudo apt install ansible -y`)
- SSH access to server as `<server_user>`
- Docker & docker-compose installed on server

## ⚙️ Setup
Clone this repo and adjust the following as needed:
1. `inventory\hosts.ini`:
`<server_ip>` -> Replace with the Target Server IP, for example: 200.100.50.25

2. `playbooks\setup_ssh.yml`:
`<server_user>` -> Replace with the user used on server, for example: esmail
`<user_or_org>` -> Replace with the user or organization on github, for example: EsmailEbrahim
`<service_repo>` -> Replace with the repo name on github, for example: esmail-service

3. `ansible.cfg`:
`<server_user>` -> Replace with the user used on server, for example: esmail

4. `roles\service_deployment\tasks\main.yml`:
`<server_user>` -> Replace with the user used on server, for example: esmail

5. `roles\service_deployment\vars\main.yml`:
`<service_repo_path>` -> Replace with the path of the repo on server, for example: /home/esmail/esmail-service
`<service_repo_branch>` -> Replace with the branch of the repo on server, for example: develop
`<user_or_org>` -> Replace with the user or organization on github, for example: EsmailEbrahim
`<service_repo>` -> Replace with the repo name on github, for example: esmail-service


## Setup SSH
```bash
ansible-playbook playbooks/setup_ssh.yml -k -K
```


## 🚀 Deploy
```bash
ansible-playbook playbooks/deploy.yml
```

## 🔐 Authentication
Ensure the remote server has access to the GitHub repo via SSH or use SSH agent forwarding(See Setup SSH).

---
