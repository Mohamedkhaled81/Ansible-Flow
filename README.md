# Ansible Deep Dive

My workspace for an Ansible Deep Dive course: playbooks, roles and notes, organized by topic.

The lab runs on AWS: two Ubuntu EC2 instances (`web` and `db`) managed from my local machine.

## Project structure

```
.
├── ansible.cfg              # Project settings (default inventory, roles path)
├── requirements.txt         # Python packages: ansible, boto3
├── inventory/
│   ├── hosts.example.ini    # Template, committed
│   └── hosts.ini            # Real IPs, git-ignored
├── playbooks/
│   ├── 01-basics/           # Connectivity and first playbooks
│   ├── 02-apache/           # Installing and removing packages and services
│   └── 03-aws/              # AWS modules (run on localhost)
├── roles/                   # Custom roles
└── notes/                   # Course notes
```

Each new topic gets the next numbered folder in `playbooks/`, for example `04-variables/`.

## Setup

### 1. Python environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Inventory

```bash
cp inventory/hosts.example.ini inventory/hosts.ini
```

Replace the placeholders in `hosts.ini` with the EC2 public IPs.

### 3. SSH access

Put the AWS key pair file in `.awsKey/` (git-ignored) and restrict its permissions:

```bash
chmod 400 .awsKey/ansibleKey.pem
```

Copy your own public key to each instance, so Ansible can log in with it:

```bash
ssh-copy-id -f -i ~/.ssh/id_rsa.pub -o "IdentityFile ./.awsKey/ansibleKey.pem" ubuntu@<ec2-public-ip>
```

### 4. AWS credentials

Only needed for the playbooks in `playbooks/03-aws/`:

```bash
aws configure
```

### 5. Check the connection

```bash
ansible all -m ping
```

## Running playbooks

`ansible.cfg` sets the inventory, so `-i` isn't needed:

```bash
ansible-playbook playbooks/01-basics/ping.yml
```

Useful options:

| Option | What it does |
|---|---|
| `--check --diff` | Dry run: shows what would change |
| `--limit web` | Runs on one group or host only |
| `--syntax-check` | Checks the playbook without running it |
| `-v` to `-vvvv` | More output, for debugging |

## Playbooks

| Playbook | Hosts | What it does |
|---|---|---|
| `01-basics/ping.yml` | all | Checks that Ansible can reach every host |
| `02-apache/install-apache.yml` | web | Installs Apache, starts it and enables it at boot |
| `02-apache/remove-apache.yml` | web | Stops Apache and uninstalls it |
| `03-aws/iam-group.yml` | localhost | Creates the `StaffGroup` IAM group |

`03-aws/iam-group.yml` fails on the current AWS account: the organization's service control policy denies `iam:CreateGroup`.

## Secrets

These are git-ignored and must never be committed:

- `.awsKey/` and any `*.pem` or `*.key` file
- `inventory/hosts.ini`
- Vault password files and `.env` files

Encrypt secret variables with Ansible Vault; encrypted files are safe to commit.
