# Ansible

Ansible playbooks and roles for automating server configuration.

## Requirements

- Python 3.14 (any recent Python 3 should work)
- Ansible 15.1.0 (ansible-core 2.22.1)
- SSH access to the managed hosts

## Setup

Create a virtual environment and install Ansible:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install ansible==15.1.0
```

Check the installation:

```bash
ansible --version
```

If the project uses Galaxy roles or collections, install them with:

```bash
ansible-galaxy install -r requirements.yml
```

## Project layout

The suggested layout is:

```
.
├── ansible.cfg          # Project-wide Ansible settings
├── inventory/
│   ├── hosts.yml        # Managed hosts and groups
│   ├── group_vars/      # Variables per group
│   └── host_vars/       # Variables per host
├── playbooks/           # Playbooks
├── roles/               # Custom roles
└── requirements.yml     # Galaxy roles and collections
```

## Usage

Check that all hosts are reachable:

```bash
ansible all -i inventory/hosts.yml -m ping
```

Run a playbook:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml
```

Do a dry run first to see what would change:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml --check --diff
```

## Secrets

Encrypt sensitive variables with Ansible Vault:

```bash
ansible-vault encrypt inventory/group_vars/all/vault.yml
ansible-playbook -i inventory/hosts.yml playbooks/site.yml --ask-vault-pass
```

Encrypted vault files are safe to commit. Vault password files, SSH keys and `.env` files are listed in `.gitignore` and must never be committed.
