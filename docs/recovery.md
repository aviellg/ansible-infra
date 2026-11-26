# Backup and recovery on another machine

## Scope and recovery kit
Backrest reads the Docker directory at /hostdata and stores encrypted Restic
snapshots on TrueNAS //truenas.lan/appdata, mounted at /repos/appdata.
Application data, service configuration and .env secrets are included.
The VM OS, VPS/NetBird, Ansible controller, and separate NAS data mounts are
not included. PBS is not configured by this solution.
Protect TrueNAS with snapshots and an independent off-site copy.

Keep outside prod-app: repository password, SMB credentials and NAS IP,
Ansible repository and encrypted Vault with decryption password, SSH keys,
exported Backrest config.json, network/DNS configuration, and known-good image
versions/digests. Restic's encryption password differs from the Backrest login.
Never initialize or reset an existing repository during recovery.

## Deploy and configure backups
TrueNAS DNS/share access must work first. From the Ansible controller:
~~~
ansible-playbook apps.yml --limit prod-app --extra-vars '{"apps_enabled_services":["socket-proxy","backrest"]}'
~~~
Open http://SERVER_LAN_IP:9898 from a trusted LAN client. Backrest binds to the
host primary IPv4 address; override listen_address if its LAN interface differs.
Access does not depend on Authentik, Traefik or public DNS. Allow TCP 9898 only
from trusted LAN/VPN clients at the network firewall; do not WAN-forward it.
Docker-published ports can bypass host UFW, so do not rely solely on UFW.
Enable Backrest's own authentication during setup. Do not expose 9898 publicly.

### Preconfigured setup
Ansible now seeds config.json automatically when absent. Existing GUI settings
are preserved. Set these normal YAML Vault variables before deployment:
- vault_apps_backrest_admin_username (default admin).
- vault_apps_backrest_admin_password (at least 12 characters, bcrypt limit 72 bytes).
- vault_apps_backrest_repository_password (existing repository password for restore).
- vault_apps_backrest_repository_guid (64-character ID from restic cat config).

The login password is hashed; the repository password is stored in mode-0600
config.json. Encrypt the entire vault.yml file when ready. Keep repository
credentials outside this VM. Missing credentials fail deployment.

Defaults: daily 03:00 backup, Sunday 04:00 10% data check, Sunday 05:00 prune,
local timezone; retention daily 7/weekly 4/monthly 12. Hooks and exclusions are
generated. Notifications are not configured until notification_hooks is supplied
through the Backrest service override. Missed-backup monitoring is external.

For a genuinely NEW repository only, set the Backrest service override
initialize_repository: true in normal mode and leave repository_guid blank.
Do not enable initialization for recovery. Repository creation happens in
Backrest; it has not been live-tested here.

Use apps_backrest_mode: recovery on a replacement machine. This generates NO
backup plan, disables prune/check schedules, and forbids auto-initialization.
The GUI can browse/index the existing repository and restore to /restore.
Switching modes on an existing installation requires explicit service override
replace_config: true; Ansible stops Backrest and backs up config.json before
replacing it. Replacement overwrites GUI settings. After restoring apps, switch
back to normal mode with explicit replacement to enable schedules again.
Do not restore the previous Backrest config over the running recovery instance.

Run a manual backup and isolated GUI restore drill before relying on schedules.
Verify curl exists in the container and that stopped applications come back
healthy. No successful live backup or recovery has been established.

After host/container interruption, inspect /data/backup-stopped-containers
inside Backrest. Run docker exec backrest /scripts/post-backup.sh to recover
recorded services, then inspect their health. Unresolved state blocks new runs.

## Preferred recovery: Backrest GUI on prod-app2

This path does not require Authentik, Traefik, or the old app server.
The replacement must reach TrueNAS and have SSH access from the controller.
Ansible installs the new host and Backrest; restore selection happens in the GUI.
Keep the failed/original host stopped or isolated during recovery.

1. Add prod-app2 under the appropriate inventory group (homelab), with a new IP,
   correct initial SSH user/key, and the same app directory/domain settings.
   For a pre-created VM use host_provision: false. Copy the old host's service
   list and overrides, including compatible pinned image versions. Keep
   apps_hostname: prod-app2; do not reuse a running host's IP or hostname.
   Do not copy credentials into host settings; group Vault remains the source.

2. Bootstrap OS, security hardening and Docker using the existing site playbook.
   If provisioning a Proxmox VM too, include the provision tag and configure
   its unique VM name/ID, network and host_provision: true.

~~~
ansible-playbook site.yml --limit prod-app2 --tags os,docker
ansible-playbook apps.yml --limit prod-app2 --extra-vars '{"apps_enabled_services":["backrest"],"apps_backrest_mode":"recovery"}'
~~~

The OS play includes ansible-role-setup and devsec OS/SSH hardening.
The Docker play installs the container runtime. The second command runs base
prerequisites, creates networks/SMB mounts, and deploys ONLY Backrest.
Socket-proxy need not run for GUI restore: the Docker hooks belong to backup
plans and must not run during this recovery stage.

3. Open http://NEW_SERVER_LAN_IP:9898 directly from your trusted LAN.
Set a local Backrest administrator. If access is blocked, allow trusted-client
TCP 9898 to the replacement server in OPNsense. Do not add a public NetBird
service or WAN port-forward for it. Native login travels over HTTP, so use
only a trusted LAN or an encrypted VPN; choose HTTPS if remote browser access
is required without a trusted encrypted connection.
The repository /repos/appdata and local login are already configured by Ansible.
Use the supplied Backrest login. NEVER initialize the repository again. Use the GUI's repository snapshot
browse/index operation to find old prod-app snapshots, not just new-instance
history. Do not configure automatic backups or pruning yet.

4. Select a specific known-good snapshot in the GUI and restore the Docker tree
   to /restore. This is a writable staging mount at
   /home/autoadmin/backrest-restore on the new host, independent of /hostdata.
   Check the resulting paths before copying: full snapshot restoration commonly
   places data at /restore/hostdata, but selecting a subtree can change layout.
   Verify representative app data and original numeric owners.

5. Promote the recovered service directories to the live Docker directory.
   Do NOT overwrite the running Backrest appdata/config or appdata/data.
   For a full snapshot restored as hostdata, on the replacement server:

~~~
sudo rsync -aH --numeric-ids --exclude='/backrest/' /home/autoadmin/backrest-restore/hostdata/ /home/autoadmin/docker/
~~~

Adapt paths to the GUI's actual restored layout and apps_docker_dir.
The GUI performs the restore; this one promotion step puts the staged data
where the existing Compose templates expect it. Do not recursively chown the
whole tree. Preserve database owners and reconcile the host app-user UID/GID.
Backrest's previous config can be consulted in staging and imported selectively;
do not replace a running instance's configuration files.

6. Match Vault keys/passwords to the recovered databases and retain compatible
   container versions. Deploy the normal inventory-enabled application list:

~~~
ansible-playbook apps.yml --limit prod-app2
~~~

Do not run reset.yml. Restored accounts and data must survive deployment.
Only after verifying login, data, health and certificates, update local DNS and
the NetBird home-traefik resource if the new server has a different IP.
Disable/isolate old scheduled backups so two instances cannot prune/write the
repository during testing.

7. Explicitly replace the recovery config with normal mode to enable the managed
backup plan, hooks and schedule. Configure independent alerts.
   Run a fresh backup and a GUI file-restore test. Preserve the repository
   password and exported config off-host. Keep the staged data protected until
   recovery is verified; remove it deliberately later because it contains secrets.

Ansible validation has not proven this complete live recovery workflow.
A real isolated prod-app2 restore drill is required before relying on it.

## CLI fallback: restore without Backrest or Authentik
Use another Ubuntu/Debian machine with access to TrueNAS:
~~~
sudo apt-get update
sudo apt-get install restic cifs-utils rsync
sudo mkdir -p /mnt/restic-repo /srv/recovery
sudo chmod 700 /srv/recovery
sudo mount -t cifs //TRUENAS_IP/appdata /mnt/restic-repo -o ro,vers=3.0,username=YOUR_SMB_USER
sudo restic -r /mnt/restic-repo snapshots
sudo restic -r /mnt/restic-repo check
sudo restic -r /mnt/restic-repo ls SNAPSHOT_ID
sudo restic -r /mnt/restic-repo restore SNAPSHOT_ID --target /srv/recovery
~~~
Replace NAS IP/user and snapshot ID. SMB and Restic prompt for their respective
passwords. If the repository uses a subdirectory, adjust its path.
Select a specific snapshot by host/plan/date rather than blindly using latest.
The repository root contains config, data, index, keys and snapshots.
Read-only mounting protects the repository during the drill.

Inspect the restored tree before copying. With source /hostdata it is normally
/srv/recovery/hostdata. Keep staging protected: it contains credentials.
Verify representative files and periodically run restic check --read-data.
For a file-only drill, do not start restored applications.

## Restore applications on a replacement host
1. Use compatible Linux/CPU architecture and sufficient disk. Keep the old host
   stopped/isolated. Record original application UID/GID and image versions.
   Restore compatible images first; do not upgrade during disaster recovery.
   PostgreSQL currently requires major version 16 for its restored database.
2. Recover the controller repository, Vault password and SSH key. Run setup.sh
   and install repository requirements. In inventory/hosts.yml, point prod-app
   ansible_host at the new IP, set host_provision: false for an existing machine,
   and use valid initial ansible_user/key. Preserve Docker directory/domain.
3. Bootstrap only OS/Docker and base prerequisites, without starting apps:
~~~
ansible-playbook site.yml --limit prod-app --tags os,docker
ansible-playbook apps.yml --limit prod-app --tags base
~~~
   Account setup may change SSH user; verify access afterward.
4. On the replacement host restore the selected snapshot to staging using the
   preceding Restic procedure. Ensure applications are stopped and destination
   is empty. After confirming /srv/recovery/hostdata exists:
~~~
sudo mkdir -p /home/autoadmin/docker
sudo rsync -aH --numeric-ids /srv/recovery/hostdata/ /home/autoadmin/docker/
~~~
   Adjust destination if apps_docker_dir differs. Preserve numeric owners.
   Do NOT recursively chown all restored files: PostgreSQL and Authentik use
   application-specific owners. Reconcile changed app-user UID/GID carefully.
5. Review restored image versions, external mounts and Vault secrets.
   Authentik secret key and PostgreSQL credentials must match the restored state.
   Ansible re-renders configuration from Vault.
6. Redeploy normally:
~~~
ansible-playbook apps.yml --limit prod-app
~~~
   Never use reset.yml for recovery: it replaces restored appdata with empty state.
   Restored Authentik/Portainer databases preserve accounts and configuration.
7. Verify container health, permission/database errors, Authentik login/provider,
   Portainer environment visibility, app data, certificates and NAS mounts.
   If IP changes, update local DNS and NetBird home-traefik resource.
   Public DNS stays on the VPS if its address is unchanged.
8. Import Backrest configuration/repository, confirm schedule and alerts, and run
   another backup/restore. Verify the next scheduled run succeeds.

A restore is proven only by starting restored applications on an isolated
replacement host and checking their data. A snapshot or Ansible recap is not proof.
No live backup or replacement-host drill has been confirmed by this documentation.

## Official references
- https://garethgeorge.github.io/backrest/introduction/getting-started
- https://garethgeorge.github.io/backrest/docs/hooks
- https://restic.readthedocs.io/en/stable/050_restore.html

The managed backup excludes /hostdata/backrest entirely. Preserve Backrest
credentials and its Ansible configuration in the independent recovery kit.
The hooks dynamically discover and stop every running container except Backrest,
including Traefik/socket-proxy. Direct Docker-socket access remains available
while these containers stop. Originally running containers restart afterward.
The read-only socket mount still grants full Docker daemon control.
Normal snapshots include ALL Docker-tree folders (including old reset copies)
except /hostdata/backrest. Separately mounted external data is not included.
