# Ansible Nexus Deployment

An Ansible playbook that installs and starts Sonatype Nexus Repository on a
remote Debian/Ubuntu-style server.

## What it does

The playbook:

1. Updates the APT package cache and installs OpenJDK 8 and `net-tools`.
2. Downloads the Nexus archive specified by `nexus_download_url`, extracts it
   under `/opt`, and names the installation directory `/opt/nexus`.
3. Creates a `nexus` group and user and assigns ownership of the Nexus
   installation and `/opt/sonatype-work`.
4. Configures Nexus to run as the `nexus` user, starts it, and waits for port
   `8081` to become available.
5. Prints the running Nexus processes and listening ports.

## Requirements

- Ansible installed on the control machine.
- A Debian/Ubuntu-style target with APT and the `openjdk-8-jre-headless`
  package available.
- SSH access to the target as `root` (or update the playbook to use privilege
  escalation).
- Python 3 installed on the target at the path configured in the inventory.

## Configure

The `hosts` inventory is intentionally excluded from Git because it contains
machine-specific server and SSH details. Create it locally in the project
directory, for example:

```ini
[webserver]
your-server-address

[webserver:vars]
ansible_user=root
ansible_ssh_private_key_file=~/.ssh/your-private-key
ansible_python_interpreter=/usr/bin/python3
```

`ansible.cfg` sets `hosts` as the default inventory for this project.

Update `my-vars.yaml` as needed. The playbook uses `nexus_download_url` to
choose the Nexus archive to install.

## Run

From the project directory:

```bash
ansible-playbook --syntax-check deploy-nexus.yaml
ansible-playbook deploy-nexus.yaml
```

After deployment, Nexus should be reachable at
`http://your-server-address:8081` if the server firewall and network rules allow
that port.

## Security notes

- Keep the inventory, SSH private key, and any credentials out of version
  control. The local `hosts` file is ignored by `.gitignore`.
- `ansible.cfg` currently disables SSH host-key checking. For production use,
  consider enabling host-key verification and validating the target host key.
- Restrict access to Nexus port `8081` according to your network and firewall
  policies.
