# Liftoff 🚀

Ansible deployment toolkit for the **XTM suite** on Linux hosts:
- [OpenCTI](https://github.com/OpenCTI-Platform/opencti)
- [OpenAEV](https://github.com/OpenAEV-Platform/openaev)
- required connectors/collectors/injectors and infrastructure services

Liftoff is the deployment side of the workflow:
- use **Multipass** for local VM testing
- use **Mars (OVH OpenStack)** for cloud VM provisioning
- deploy the exact same suite with the same playbook

## What it does

1. **Installs Docker** (Engine + Compose plugin) if not already present — supports Debian/Ubuntu and RHEL/CentOS/Rocky/AlmaLinux.
2. **Generates all secrets once**: every UUID (connector IDs, admin tokens), password, and encryption key is created on the Ansible controller using Python 3 — no extra tools needed on the target server. The resulting `.env` file is written once and **never overwritten** on subsequent runs.
3. **Brings up the full stack** with `docker compose up -d`, including OpenCTI, OpenAEV, workers, connectors, collectors, injectors, and all dependencies (Elasticsearch, Redis, RabbitMQ, MinIO, PostgreSQL).

## Requirements

**Controller (your machine):**
- Ansible ≥ 2.14
- Python 3

**Target server:**
- Debian/Ubuntu or RHEL/CentOS/Rocky/AlmaLinux
- SSH access with a user that has `sudo` privileges
- Minimum 16 GB RAM, 4 CPUs, 50 GB disk (Elasticsearch alone needs 4 GB heap)

## Quick start

```bash
# 1. Clone this repo
git clone <repo-url> liftoff && cd liftoff

# 2. Copy and edit the inventory
cp inventory/hosts.yml.example inventory/hosts.yml
vi inventory/hosts.yml   # set your server IP and SSH user

# 3. Optionally configure variables (admin emails, ports, SMTP, etc.)
vi group_vars/all.yml

# 4. Deploy
ansible-playbook -i inventory/hosts.yml site.yml
```

# Deploy only OpenCTI (skips OpenAEV health-wait and agent install)
ansible-playbook -i inventory/hosts.yml site.yml -e xtm_deploy_target=opencti

# Deploy only OpenAEV
ansible-playbook -i inventory/hosts.yml site.yml -e xtm_deploy_target=openaev
```

On first run the playbook generates all secrets and writes `/opt/xtm/.env` on the server. **Re-runs are safe** — Docker installation and secret generation are both skipped if already done.

---

## End-to-end deployment options

Liftoff supports two practical paths:

1. **Multipass path** (local validation on your laptop/workstation)
2. **Mars path** (OVH VM provisioning + deployment)

## Project structure

```
liftoff/
├── site.yml                        # Main playbook
├── inventory/
│   ├── hosts.yml                   # Your inventory (gitignored)
│   └── hosts.yml.example           # Inventory template
├── group_vars/
│   └── all.yml                     # User-configurable variables
└── roles/
    ├── docker/                     # Installs Docker Engine + Compose plugin
    │   ├── tasks/main.yml
    │   └── handlers/main.yml
    └── xtm_deploy/                 # Deploys the XTM stack
        ├── tasks/main.yml
        ├── files/
        │   └── docker-compose.yml  # Stack definition (sourced from xtm-docker — do not edit)
        └── templates/
            ├── env.j2              # .env template (secrets injected at deploy time)
            └── docker-compose.override.yml.j2  # Enterprise Edition licenses (optional)
```

## Configuration (`group_vars/all.yml`)

| Variable | Default | Description |
|---|---|---|
| `xtm_deploy_target` | `both` | Which services to deploy: `both` (full stack), `opencti` (OpenCTI + connectors), or `openaev` (OpenAEV + collectors/injectors) |
| `xtm_deploy_dir` | `/opt/xtm` | Deployment directory on the target server |
| `opencti_host` | server IP | Hostname or IP used in the OpenCTI public URL |
| `opencti_port` | `8080` | Public port for OpenCTI |
| `opencti_admin_email` | `admin@opencti.io` | OpenCTI admin account email |
| `openaev_host` | server IP | Hostname or IP used in the OpenAEV public URL |
| `openaev_port` | `8081` | Public port for OpenAEV |
| `openaev_admin_email` | `admin@openaev.io` | OpenAEV admin account email |
| `openaev_agent_tenant_id` | `2cffad3a-0001-4078-b0e2-ef74274022c3` | Tenant ID used for OpenAEV agent installer URLs |
| `elastic_memory_size` | `4G` | Elasticsearch JVM heap (set to ~50% of RAM) |
| `minio_root_user` | `opencti` | MinIO root username |
| `rabbitmq_user` | `xtmrabbit` | RabbitMQ username |
| `postgres_user` | `xtmpgsql` | PostgreSQL username |
| `smtp_*` | — | Outgoing mail settings (optional) |
| `imap_*` / `openaev_mail_imap_enabled` | `false` | Incoming mail for OpenAEV (optional) |
| `collector_nvd_nist_cve_api_key` | `""` | NVD NIST API key (optional but recommended) |
| `openaev_ee_license` | `$OPENAEV_EE_LICENSE` | OpenAEV Enterprise Edition license (PEM); empty = Community Edition |
| `opencti_ee_license` | `$OPENCTI_EE_LICENSE` | OpenCTI Enterprise Edition license (PEM); empty = Community Edition |
| `xtm_one_enabled` | `$XTM_ONE_ENABLED` or `false` | Deploy XTM One and register OpenCTI / OpenAEV with it |
| `xtm_one_version` | `latest` | `xtmone/platform` and `xtmone/worker` image tag |
| `xtm_one_host` / `xtm_one_port` | server IP / `8090` | XTM One public URL |
| `xtm_one_admin_email` | `openaev_admin_email` | XTM One admin account (same as OpenAEV's, so the users match) |
| `xtm_one_ollama_url` | `$XTM_ONE_OLLAMA_URL` | Ollama server seeded as XTM One's AI provider (empty = none) |
| `xtm_one_ollama_models` | `$XTM_ONE_OLLAMA_MODELS` | Comma-separated Ollama models; the first is the default model |
| `xtm_one_ollama_embedding_model` | `nomic-embed-text` | Embedding model of knowledge bases and memory |
| `xtm_one_external_url` / `xtm_one_external_token` | `$XTM_ONE_EXTERNAL_URL` / `$XTM_ONE_REGISTRATION_TOKEN` | Register this deployment's platforms with an XTM One deployed elsewhere |

All passwords, tokens, UUIDs, and encryption keys are **auto-generated** — do not set them here.

### Enterprise Edition

Both platforms run as Community Edition unless a Filigran license is set. Export the license certificates (PEM) on the controller before deploying; the playbook reads `OPENAEV_EE_LICENSE` and `OPENCTI_EE_LICENSE`:

```bash
export OPENAEV_EE_LICENSE="$(cat openaev.pem)"
export OPENCTI_EE_LICENSE="$(cat opencti.pem)"
just deploy-openaev staticfire inventory/hosts.staticfire.yml   # or any deploy recipe
```

From a dotenv file that holds them under other names (multi-line values in double quotes):

```bash
set -a; . ../.env; set +a
OPENAEV_EE_LICENSE="$OAEV_EE" OPENCTI_EE_LICENSE="$OCTI_EE" just deploy-openaev staticfire inventory/hosts.staticfire.yml
```

The licenses are written to `/opt/xtm/docker-compose.override.yml` (root:docker, `0640`), which Docker Compose layers on the upstream `docker-compose.yml`: `OPENAEV_APPLICATION_LICENSE` for OpenAEV, `APP__ENTERPRISE_EDITION_LICENSE` for OpenCTI. They never go to `.env`, so a license can be added to an existing deployment, renewed or removed (deploy without it) on any re-run; the platform container is recreated with the change. The deploy output shows the edition of each platform.

### XTM One

[XTM One](https://github.com/XTM-One-Platform/xtm-one), the agentic core of the XTM Platform, is deployed in the same Compose project when `XTM_ONE_ENABLED=true`. OpenCTI and OpenAEV register with it on their own (`OPENAEV_XTM_ONE_URL`, `XTM__XTM_ONE_URL` = `http://xtm-one:4000`, with the shared registration token), and XTM One calls them on their service names.

- Services: `xtm-one`, `xtm-one-worker`, `xtm-one-pgsql` (pgvector, which the platforms' PostgreSQL lacks) and `xtm-one-redis` (an LRU cache, kept apart from OpenCTI's Redis); its files go to an `xtm-one-files` bucket in the shared Silo. About 2.5 GB of RAM.
- Its secrets (`XTM_ONE_ADMIN_PASSWORD`, `XTM_ONE_SECRET_KEY`, `XTM_ONE_POSTGRES_PASSWORD`, `XTM_ONE_REGISTRATION_TOKEN`) are generated into `.env`: on the first run, or added to an existing `.env` when XTM One is enabled later, never overwritten.
- Enterprise Edition: XTM One is EE as soon as a connected platform is (an `OPENAEV_EE_LICENSE` is enough). Without an AI provider and EE, only the CTEM command center works.
- Disable it again with `XTM_ONE_ENABLED=false`: the next deploy removes its containers (its volume is kept).
- XTM One in another VM: deploy it where it should run, then point the other deployment at it with its public URL and the `XTM_ONE_REGISTRATION_TOKEN` of its `.env`. XTM One then calls that platform on the public URL it registers with.

  ```bash
  XTM_ONE_EXTERNAL_URL=http://192.168.252.2:8090 \
  XTM_ONE_REGISTRATION_TOKEN="$(multipass exec staticfire -- sudo sed -n 's/^XTM_ONE_REGISTRATION_TOKEN=//p' /opt/xtm/.env)" \
    just deploy-opencti staticfire-cti inventory/hosts.staticfire-cti.yml
  ```

AI provider with Ollama on the Mac hosting a Multipass VM: the VM reaches the Mac's Ollama through a reverse SSH tunnel opened from the Mac (outbound, so it works behind a macOS firewall that blocks incoming connections), bound on the VM's `docker0` address, which the XTM One containers know as `host.docker.internal`:

```bash
# in the VM, once: let ssh -R bind the docker0 address
echo "GatewayPorts clientspecified" | sudo tee /etc/ssh/sshd_config.d/70-xtm-ollama-tunnel.conf && sudo systemctl reload ssh
# on the Mac (keep it running, e.g. as a LaunchAgent with KeepAlive)
ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -R 172.17.0.1:11434:127.0.0.1:11434 ubuntu@<vm-ip>
# a tool-calling model with a context window large enough for agent prompts
printf 'FROM qwen3:30b-a3b\nPARAMETER num_ctx 32768\n' > Modelfile && ollama create qwen3-xtm:30b-a3b -f Modelfile
ollama pull nomic-embed-text

XTM_ONE_ENABLED=true XTM_ONE_OLLAMA_URL=http://host.docker.internal:11434 XTM_ONE_OLLAMA_MODELS=qwen3-xtm:30b-a3b \
  just deploy-openaev staticfire inventory/hosts.staticfire.yml
```

## Accessing the services

After a successful deploy, the stack is available at:

| Service | URL | Notes |
|---|---|---|
| OpenCTI | `http://<host>:8080` | Login with `opencti_admin_email` |
| OpenAEV | `http://<host>:8081` | Login with `openaev_admin_email` |
| RabbitMQ UI | `http://<host>:15672` | Message broker management |
| MinIO | `http://<host>:9000` | Object storage |
| Elasticsearch | `http://<host>:9200` | Search engine |

Generated credentials are stored in `/opt/xtm/.env` on the server.

The deploy installs a session agent on the server itself. The installer endpoint requires the tenant's
installer token (OpenAEV UI, Agents page, or `GET /api/tenants/<tenant-id>/agent/installer/openaev/token`
with the admin token from `/opt/xtm/.env`). Installer commands for other machines are printed at the end
of each deploy and are built from the deployed OpenAEV URL:
- Linux: `curl -s -H "Authorization: Bearer <installer token>" http://<host>:8081/api/tenants/<tenant-id>/agent/installer/openaev/linux/session-user | sh`
- macOS: `curl -s -H "Authorization: Bearer <installer token>" http://<host>:8081/api/tenants/<tenant-id>/agent/installer/openaev/macos/session-user | sh`
- Windows (PowerShell): `iex (iwr -Headers @{Authorization="Bearer <installer token>"} http://<host>:8081/api/tenants/<tenant-id>/agent/installer/openaev/windows/session-user).Content`

---

## Testing locally with Multipass

[Multipass](https://multipass.run) spins up lightweight Ubuntu VMs on macOS (or Linux/Windows) — ideal for testing this playbook without a cloud server.

This project uses direct IP:port access in local testing (no Traefik/Nginx required):
- OpenCTI: `http://<multipass-ip>:8080`
- OpenAEV: `http://<multipass-ip>:8081`

### 1. Install Multipass

```bash
brew install --cask multipass
```

Install `just` for the helper recipes:

```bash
brew install just
```

### 2. Launch a VM

```bash
multipass launch --name xtm-test --cpus 4 --memory 10G --disk 50G lts
```

Using `lts` keeps the VM on the latest Ubuntu LTS image available in Multipass.

> Elasticsearch requires at least 4 GB JVM heap plus overhead. 10 GB total is a safe minimum for the full stack.

### 3. Set up SSH access

Multipass VMs use their own key. The easiest way to connect is via `multipass exec`, but Ansible needs a standard SSH key:

```bash
# Copy your public key into the VM
cat ~/.ssh/id_rsa.pub | multipass exec xtm-test -- bash -c "cat >> ~/.ssh/authorized_keys"

# Get the VM's IP
multipass info xtm-test | grep IPv4
```

### 4. Configure the inventory

```bash
cp inventory/hosts.yml.example inventory/hosts.yml
```

Edit `inventory/hosts.yml`:

```yaml
all:
  children:
    xtm_servers:
      hosts:
        xtm-test:
          ansible_host: <multipass-ip>
          ansible_user: ubuntu
          ansible_ssh_private_key_file: ~/.ssh/id_rsa
```

### 5. Run the playbook

```bash
ansible-playbook -i inventory/hosts.yml site.yml
```

The first run takes several minutes — Docker images are large. Subsequent runs are fast.

### 5b. Run with `just` (recommended)

From the repository root:

```bash
# Create VM (if needed) + deploy full stack
just up

# Deploy only OpenCTI
just deploy-opencti

# Deploy only OpenAEV
just deploy-openaev

# Deploy and save full Ansible output locally
just deploy-output output_file=ansible-output.log

# Fetch remote /opt/xtm/.env to local file
just env-pull env_file=.env.multipass
```

You can override VM name/resources and key paths, for example:

```bash
just up vm_name=xtm-test cpus=4 memory=10G disk=50G
just deploy-output vm_name=xtm-test output_file=ansible-output.log
just env-pull vm_name=xtm-test env_file=.env.multipass
```

### 6. Access the services

Use the Multipass VM IP in your browser:

```text
http://<multipass-ip>:8080   → OpenCTI
http://<multipass-ip>:8081   → OpenAEV
```

Quick connectivity checks from your Mac:

```bash
curl -I http://<multipass-ip>:8080
curl -I http://<multipass-ip>:8081
```

### 7. Useful Multipass commands

```bash
# List instances
multipass list

# Show detailed VM info (including IPv4)
multipass info xtm-test

# Open a shell in the VM
multipass shell xtm-test

# Run one command in the VM
multipass exec xtm-test -- docker ps

# Stop/start/restart VM
multipass stop xtm-test
multipass start xtm-test
multipass restart xtm-test
```

If the VM IP changes after restart, update `ansible_host` in `inventory/hosts.yml` and re-run the playbook.

### 8. Tear down

```bash
multipass delete xtm-test && multipass purge
```

This removes the VM and all its data cleanly.

---

## Using Mars (OVH VM provisioning) with Liftoff

If your VM is created by **mars** on OVH, you can deploy with Liftoff without Multipass:

```bash
# Values can come from mars output
export MARS_VM_NAME=xtm-ovh-test
export MARS_VM_IP=<ovh-vm-public-ip>
export MARS_SSH_USER=ubuntu
export SSH_KEY_FILE=~/.ssh/id_rsa

# Full stack
just deploy-mars

# OpenCTI only
just deploy-mars-opencti

# OpenAEV only
just deploy-mars-openaev
```

Liftoff generates/updates `inventory/hosts.yml` from these values, then runs `ansible-playbook` on that host.

You can also run an end-to-end flow directly from Liftoff (Terraform in Mars, then Ansible deploy):

```bash
# 1) Store the OpenStack password once in macOS Keychain (recommended)
security add-internet-password -U -s auth.cloud.ovh.net -a user-5mzQWAqCxYMR -w '<OPENSTACK_PASSWORD>'

# 2) Keep/adjust Mars + SSH vars as needed
export MARS_VM_NAME=xtm-ovh-test
export MARS_SSH_USER=ubuntu
export SSH_KEY_FILE=~/.ssh/filigran_github_ssh
export MARS_DIR=../mars
export MARS_TFVARS_FILE=secret.tfvars
export MARS_OPENRC=../mars/openrc.sh

just mars-up-and-deploy
```

`mars-up-and-deploy` sources `openrc.sh`, which now resolves `OS_PASSWORD` in this order: existing env var, `OPENSTACK_PASSWORD_CMD`, macOS Keychain, then interactive prompt.
It also waits for SSH on the new OVH VM before launching Ansible.

### Recommended OVH VM size for XTM E2E

Use at least:

- `b3-32` (recommended baseline for stable full-suite end-to-end)


---

## How to get `.env` and login credentials

After deployment, Liftoff writes the runtime config and generated credentials to:

- remote: `/opt/xtm/.env`

Fetch it locally:

```bash
ansible -i inventory/hosts.yml xtm_servers -b \
  -m ansible.builtin.fetch \
  -a "src=/opt/xtm/.env dest=.env.xtm flat=true"
```

Export only login-relevant values:

```bash
set -a
source <(grep -E '^(OPENCTI_EXTERNAL_SCHEME|OPENCTI_HOST|OPENCTI_PORT|OPENCTI_ADMIN_EMAIL|OPENCTI_ADMIN_PASSWORD|OPENAEV_EXTERNAL_SCHEME|OPENAEV_HOST|OPENAEV_PORT|OPENAEV_ADMIN_EMAIL|OPENAEV_ADMIN_PASSWORD)=' .env.xtm)
set +a

export OPENCTI_URL="${OPENCTI_EXTERNAL_SCHEME}://${OPENCTI_HOST}:${OPENCTI_PORT}"
export OPENAEV_URL="${OPENAEV_EXTERNAL_SCHEME}://${OPENAEV_HOST}:${OPENAEV_PORT}"
```

Then log in with:
- OpenCTI: `OPENCTI_URL`, `OPENCTI_ADMIN_EMAIL`, `OPENCTI_ADMIN_PASSWORD`
- OpenAEV: `OPENAEV_URL`, `OPENAEV_ADMIN_EMAIL`, `OPENAEV_ADMIN_PASSWORD`

---

### Syntax check (no VM needed)

```bash
pip install ansible ansible-lint
ansible-playbook --syntax-check -i inventory/hosts.yml site.yml
ansible-lint
```
