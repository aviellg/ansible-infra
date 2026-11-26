# Authentik automation

Only Authentik service files are managed. Existing protected apps keep their
Traefik middleware. Portainer uses its own local administrator bootstrap password; OIDC is not configured.

Fresh installations can skip initial setup by filling
vault_apps_authentik_bootstrap_password. The email field is optional.
Blank fields omit bootstrap environment variables and leave manual initial
setup available. Bootstrap does not reset existing administrator credentials.

The existing installation's unset password must be initialized once manually,
or by resetting Authentik data and redeploying with bootstrap credentials.
Resetting Authentik data removes its existing users and configuration.

Deploy with the existing playbook:
    ansible-playbook apps.yml --limit prod-app --skip-tags base --extra-vars '{"apps_enabled_services":["authentik"]}'

The worker discovers config/homelab-proxy.yaml under /blueprints/custom.
The blueprint manages one domain-level provider for apps_domain, its application,
and access bindings for akadmin OR the homelab-apps group.
Create users and assign homelab-apps membership manually in the dashboard.
Group memberships and administrator passwords are not managed by the blueprint.

The blueprint owns the embedded outpost's provider assignments and configuration.
Declare additional provider names in the Authentik service override
extra_outpost_providers rather than assigning them only through the dashboard.
There is no runtime database discovery or migration code.

Domain-level forward auth shares permissions across protected apps.
The Authentik hostname stays without forward-auth middleware to avoid login loops.
Single-quoted .env values preserve literal dollars in secrets.

## Administrator credentials

Application-specific settings in inventory/group_vars/homelab/vault.yml:
- vault_apps_authentik_bootstrap_email and vault_apps_authentik_bootstrap_password
  initialize Authentik's akadmin account.
- vault_apps_portainer_bootstrap_password initializes Portainer's admin account.
  Set at least 12 characters; blank leaves manual initialization available.

vault_apps_username and vault_apps_password beside vault_apps_domainname are
general-purpose reusable values. Applications opt in explicitly; these variables
do not change the OS account vault_apps_admin_user or either bootstrap account.
All values are ordinary YAML; encrypt the entire vault.yml file when ready.
Existing account passwords are not updated by changing bootstrap variables.
Portainer's password file is read-only, mode 0600, in a mode 0700 directory.
These are separate local accounts; OIDC and SSO are not configured by these values.

The proxy blueprint reads vault_apps_authentik_admin_username (default akadmin).
Authentik bootstrap always creates akadmin. To use a different login name, rename
the existing administrator in the Authentik dashboard, set this variable to match,
and redeploy Authentik. The variable does not create or rename users.

Portainer uses its fixed admin username with Compose password-file bootstrap.
Configure vault_apps_portainer_bootstrap_password (at least 12 characters).
No API initialization task or configurable Portainer username is used.
