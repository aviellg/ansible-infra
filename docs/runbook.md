# Runbook & Operations

## Day-2 Operations

### Proxmox Python dependency errors

Provisioning runs on the controller using `ansible_playbook_python`. The
inventory's `/usr/bin/python3` setting is for remote Linux hosts; local
provisioning plays must override it as shown in `site.yml` and
`temp_vm_only.yml`.

If provisioning reports `Requires proxmoxer 2.3 or newer`, repair the pipx
environment used by `setup.sh`:

```bash
pipx runpip ansible-core install 'proxmoxer>=2.3,<3' requests
~/.local/bin/ansible-playbook --version
~/.local/bin/ansible-playbook temp_vm_only.yml --syntax-check
~/.local/bin/ansible-playbook temp_vm_only.yml
```

Check the Python executable in `--version` if you installed Ansible through
another environment; install the dependency into that environment instead.
OS bootstrap must connect to the VM over SSH. Using `connection: local` in
that play applies package updates and hardening to the controller.



### Common Commands
- **Dry-run deployment:** `make check`
- **Full infrastructure & apps deploy:** `make deploy`
- **Application updates only:** `make apps`
- **Check node reachability:** `make ping`
- **Edit environment secrets:** `make vault-edit ENV=homelab`
- **Reset service appdata:** `make reset SERVICE=<name>`

### Where Logs Live
- **Docker Container Logs:** `docker logs -f <container_name>`
- **Traefik Access & Error Logs:** Inside Traefik container stdout or configured log files in `DOCKERDIR/traefik/logs`
- **System Auth / Security Logs:** `/var/log/auth.log` or `journalctl -u ssh`

### Configuration Provenance
Generated configuration files contain a provenance header linking back to their Jinja2 source template in `roles/ansible-role-apps/`. Do not edit generated configuration on target hosts directly; edit the template in the repo and run `make apps`.

## Host configuration

See [HOST-CONFIGURATION.md](HOST-CONFIGURATION.md) for environment-wide host settings, static hosts, automatic discovery, and per-host application overrides.
