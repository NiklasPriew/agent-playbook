# Agent VM Playbook

Ansible playbook to reproduce an OpenClaw agent VM from scratch on Ubuntu 24.04.

## Quick Start

```bash
# 1. Install Ansible on your control machine
pip install ansible

# 2. Copy and fill in your variables
cp host_vars/agent.yml.example host_vars/agent.yml
# Edit host_vars/agent.yml with your secrets/config

# 3. Update inventory
cp inventory.example inventory
# Edit inventory with your host IP

# 4. Run the full playbook
ansible-playbook -i inventory site.yml

# 5. Run specific roles only
ansible-playbook -i inventory site.yml --tags nodejs,openclaw
```

## Roles

| Role | Tag | Description |
|------|-----|-------------|
| **base** | `base` | System packages, passwordless sudo, SSH authorized keys, locale |
| **nodejs** | `nodejs` | Node.js via `n` version manager, npm globals (openclaw, corepack) |
| **openclaw** | `openclaw` | OpenClaw install, config template, systemd user service, workspace |
| **proton-bridge** | `proton-bridge` | Proton Mail Bridge package + systemd user service |
| **tailscale** | `tailscale` | Tailscale install, auth, funnel configuration |
| **docker** | `docker` | Docker CE from official repo |
| **ibkr-gateway** | `ibkr-gateway` | IBKR REST API Docker container + ib-keepalive service |
| **caldav** | `caldav` | CalDAV helper script + Python venv with caldav package |
| **broker** | `broker` | Broker scripts and IB Docker setup |
| **ufw** | `ufw` | UFW firewall rules (currently inactive, placeholder) |

## Role Details

### base
Installs essential packages (build-essential, curl, git, python3, etc.), configures passwordless sudo for the deploy user, and sets up SSH authorized keys.

### nodejs
Installs Node.js using the `n` version manager. Configurable version (default: 24). Installs global npm packages.

### openclaw
Installs OpenClaw globally via npm, templates the config file (secrets via variables), creates the systemd user service, and enables lingering for the user.

### proton-bridge
Installs protonmail-bridge from the official .deb package (you must provide the URL/package), creates the systemd user service. **Note:** Bridge requires initial interactive setup for account login — this can't be fully automated.

### tailscale
Adds the Tailscale apt repository, installs tailscale, and optionally runs `tailscale up` with an auth key. Funnel must be configured manually after initial setup.

### docker
Adds Docker's official apt repository and installs Docker CE. Adds the deploy user to the `docker` group.

### ibkr-gateway
Copies the IBKR Docker setup (Dockerfile, conf.yaml, docker-compose.yml), builds and runs the container on ports 5055-5056. Sets up the ib-keepalive systemd user service.

### caldav
Creates a Python venv and installs the caldav package. Templates the caldav-helper.py script and credentials file.

### broker
Copies broker Python scripts (ib_auth.py, ib_keepalive.py, ib_web.py, executor.py) to the workspace.

### ufw
Installs and configures UFW. Currently set to inactive (matching current state). Enable and add rules via variables.

## Variables

All secrets and configurable values are in `host_vars/agent.yml`. See `host_vars/agent.yml.example` for the full list.

## Requirements

- Ansible 2.15+
- Target: Ubuntu 24.04 (Noble)
- SSH access to target with sudo privileges
