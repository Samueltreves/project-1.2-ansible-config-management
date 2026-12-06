# Production-Grade Server Configuration Management with Ansible


Enterprise-grade Infrastructure-as-Code (IaC) and Configuration Management repository designed for automated, idempotent, and zero-touch server provisioning. This project provisions a bare-metal or fresh Ubuntu 22.04 EC2 instance from zero to a hardened production state with Docker, an Nginx reverse proxy, strict firewalling, encrypted secrets, and automated CI/CD testing.


Architecture & Traffic Flow
The infrastructure enforces strict network isolation and defense-in-depth. External traffic is filtered through UFW and terminated at the Nginx reverse proxy, while backend application containers are bound strictly to localhost (127.0.0.1) to prevent Docker iptables UFW-bypass vulnerabilities.




























Plaintext


+-----------------------------------------------------------------------------------+
|                        CI/CD & Control Plane (GitHub Actions)                     |
|                                                                                   |
|   [Push / PR] ---> [Job 1: ansible-lint] ---> [Job 2: Molecule Docker Tests]      |
|                          (Fail-Fast)               (Idempotence & Verify)         |
+-----------------------------------------+-----------------------------------------+
                                          | SSH (Key-Only Auth)
                                          v
+-----------------------------------------------------------------------------------+
|                     Target Ubuntu 22.04 Server (EC2 / Bare-Metal)                 |
|                                                                                   |
|  Internet Traffic                                                                 |
|  (Ports 80 / 443)                                                                 |
|         |                                                                         |
|         v                                                                         |
|  +--------------+      +-------------------------------+      +----------------+  |
|  |     UFW      | ---> |     Nginx Reverse Proxy       | ---> | Docker Backend |  |
|  |   Firewall   |      |  - Security Headers (HSTS,    |      |  Container     |  |
|  | (22, 80, 443)|      |    CSP, X-Frame-Options)      |      | 127.0.0.1:8080 |  |
|  +--------------+      +-------------------------------+      +----------------+  |
|                                                                (Isolated Network) |
+-----------------------------------------------------------------------------------+


Repository Structure
Plaintext


project-1.2-ansible-config-management/
├── .github/
│   └── workflows/
│       └── ansible-ci.yml          # Two-stage Fail-Fast CI pipeline (Lint + Molecule)
├── playbooks/
│   └── site.yml                    # Master orchestration playbook (Roles + Post-Tasks)
├── roles/
│   ├── security/                   # CIS SSH hardening, UFW firewall, unattended-upgrades
│   │   ├── defaults/main.yml
│   │   ├── handlers/main.yml
│   │   └── tasks/main.yml
│   ├── docker/                     # Docker CE engine, daemon.json hardening, user groups
│   │   ├── defaults/main.yml
│   │   ├── handlers/main.yml
│   │   ├── tasks/main.yml
│   │   └── templates/daemon.json.j2
│   └── nginx/                      # Nginx reverse proxy, Jinja2 config, Molecule test suite
│       ├── defaults/main.yml
│       ├── handlers/main.yml
│       ├── molecule/default/       # Isolated Docker convergence, idempotence & Testinfra verify
│       ├── tasks/main.yml
│       └── templates/reverse-proxy.conf.j2
├── ansible.cfg                     # Global Ansible settings, roles path & vault password file
└── .gitignore                      # Excludes .vault_pass, retry files, and local venvs


Key Engineering Highlights
Capability
Implementation Details
Modular Role Architecture
Separation of concerns across security, docker, and nginx roles using FQCN modules (ansible.builtin.*, community.docker.*, ansible.posix.*).
Zero-Trust Host Security
Disables SSH root login and password authentication, configures UFW default-deny inbound policies, and injects strict HTTP security headers (HSTS, CSP, X-Content-Type-Options).
Network Isolation
Binds backend Docker containers exclusively to 127.0.0.1:8080, eliminating direct external exposure via Docker iptables rules.
Secrets Management
Sensitive credentials and environment secrets are encrypted at rest with Ansible Vault (AES-256).
Automated Quality Gates
Local and cloud CI verification via ansible-lint (production profile) and Molecule (create, converge, idempotence check, Testinfra verification, destroy).

Role Variables
Key configurable variables defined in defaults/main.yml across roles:


Role
Variable
Default Value
Description
security
security_ssh_port
22
Listening port for the hardened SSH daemon.
security
security_allowed_ports
[22, 80, 443]
TCP ports permitted through the UFW firewall.
docker
docker_users
["samuelt"]
Non-root users granted Docker daemon access.
docker
docker_network_name
backend_net
Isolated bridge network for backend services.
nginx
nginx_backend_port
8080
Localhost upstream port proxied by Nginx.
nginx
nginx_server_name
_
Server block domain or wildcard listener.

Prerequisites & Quick Start
1. Control Node Setup
Ensure Python 3.12+, Ansible Core, ansible-lint, and Molecule with the Docker driver are installed:


Bash


python3 -m venv ~/.venvs/ansible-molecule
source ~/.venvs/ansible-molecule/bin/activate
pip install ansible-core ansible-lint molecule "molecule-plugins[docker]" docker requests
ansible-galaxy collection install community.general community.docker ansible.posix


2. Configure Ansible Vault
Create a local .vault_pass file (ignored by Git) containing your vault passphrase before running playbooks:


Bash


echo "your-secure-vault-password" > .vault_pass
chmod 600 .vault_pass


3. Run Local Quality & Integration Tests
Execute static analysis across all playbooks and roles, followed by the full Molecule lifecycle test on the nginx role:


Bash


ansible-lint playbooks/ roles/
cd roles/nginx && molecule test


4. Full End-to-End Provisioning
Deploy the complete stack (security, docker, nginx, and the isolated backend container) to a target inventory:


Bash


ansible-playbook -i inventory/staging playbooks/site.yml


To deploy or update only the application container layer without re-running OS hardening:


Bash


ansible-playbook -i inventory/staging playbooks/site.yml --tags deploy_app


CI/CD Pipeline (GitHub Actions)
Every Pull Request targeting main triggers .github/workflows/ansible-ci.yml using a Fail-Fast architecture:


Ansible Lint (lint): Validates YAML syntax, FQCN compliance, variable naming conventions, and production profile rules.
Molecule Role Tests (molecule): Runs only if lint succeeds (needs: lint). Spins up a clean Ubuntu container, applies the role, verifies changed=0 idempotence, runs automated verification assertions, and tears down the environment. 