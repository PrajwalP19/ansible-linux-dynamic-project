# Ansible Linux Dynamic Automation Project

This project demonstrates production-grade Ansible automation using dynamic AWS inventory, role-based architecture, and remote validation logic.

---

## Key Highlights

- Dynamic AWS EC2 inventory (no hard-coded IP addresses)
- Clean role-based architecture
- Idempotent baseline configuration
- Nginx deployment using Jinja2 templates
- Handlers with safe reload behavior
- Utility server performing remote health checks
- Controlled failure and validation logic
- Fully version-controlled using Git

---

## Architecture Overview

Ansible Control Node

- Web Servers (_web)
  - Common baseline role
  - Nginx installation
  - Dynamic HTML deployment
  - Service reload via handlers

- Utility Server (_utility)
  - Common baseline role
  - Remote validation of web servers

---

## Project Structure

ansible-linux-dynamic-project  
├── ansible.cfg  
├── inventory/  
│   └── aws_ec2.yaml  
├── playbooks/  
│   └── site.yaml  
├── roles/  
│   ├── common/  
│   │   └── tasks/main.yaml  
│   ├── web/  
│   │   ├── tasks/main.yaml  
│   │   ├── templates/index.html.j2  
│   │   └── handlers/main.yaml  
│   └── utility/  
│       └── tasks/main.yaml  
└── README.md  

---

## Roles Explained

### Common Role
Applied to all servers.

- Updates apt cache safely
- Installs baseline packages (curl, vim, git)
- Fully idempotent and reusable

---

### Web Role
Applied only to web servers.

- Installs nginx
- Deploys a dynamic HTML page using Jinja2
- Injects inventory_hostname into web content
- Reloads nginx using handlers (no restart, no downtime)

---

### Utility Role
Applied only to the utility server.

- Acts as a controller and validation node
- Remotely checks nginx status on all web servers
- Uses delegate_to, run_once, and register
- Read-only validation using changed_when: false
- Fails automation if any web server is unhealthy

---

## Automation Flow

1. AWS dynamic inventory discovers EC2 instances using tags
2. Baseline configuration is applied to all servers
3. Web servers are configured with nginx and dynamic content
4. Utility server validates web server health remotely
5. Playbook fails only when a real issue is detected

---

## Ansible Concepts Demonstrated

- Dynamic inventory (AWS EC2)
- Host groups and role separation
- Playbook orchestration
- Jinja2 templates
- Handlers and notifications
- Conditional logic (when)
- Delegation (delegate_to)
- Controlled failure (fail)
- Idempotency and safe re-runs

---

## How to Run

ansible-playbook playbooks/site.yaml

---

## Prerequisites

- Ansible installed on control node
- AWS credentials configured
- EC2 instances tagged correctly
- SSH access configured via ansible.cfg

---

## Why This Project Matters

This project showcases real-world automation practices, including:

- Clear separation of configuration and validation
- Remote health checks instead of local assumptions
- Safe service management using handlers
- Deterministic and explainable automation behavior

---

## Author

Prajwal Patil  
Aspiring DevOps Engineer | Automation & Cloud Enthusiast

