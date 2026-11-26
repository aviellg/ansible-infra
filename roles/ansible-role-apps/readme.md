# ansible-role-apps

Deploys containerised applications as one self-contained compose project
per service.

The role contains implementation. The repository root contains
orchestration. There is no repository-level `services/` directory.

## Layout

```
roles/ansible-role-apps/
├── defaults/main.yml         role-owned globals, all prefixed apps_
├── templates/service.env.j2  shared .env renderer
├── tasks/
│   ├── main.yml              base + loop over apps_enabled_services
│   ├── setup_base.yml        networks, SMB volumes, secrets dir, firewall
│   ├── deploy_service.yml    generic. contains no service names
│   └── reset_service.yml     stop, move appdata aside, redeploy clean
└── services/
    ├── traefik/
    ├── authentik/
    ├── nextcloud/
    ├── portainer/
    ├── it-tools/
    ├── socket-proxy/
    ├── cloudflare-ddns/
    ├── backrest/
    ├── n8n/
    ├── kasm/
    ├── gamepanel/
    └── example-service/      reference implementation — copy this
```

## One service = one folder

```
services/<name>/
├── compose.yml.j2   required
├── vars.yml         optional — data, loaded as apps_service_config
├── .env.j2          optional — overrides the shared .env renderer
├── setup.yml        optional — imperative tasks only
└── config/          optional — *.j2 rendered, everything else copied
```

`vars.yml` is data. `setup.yml` is tasks. If something can be expressed as
data, it belongs in `vars.yml`.

## What a host looks like after a deploy

```
{{ apps_docker_dir }}/
├── secrets/                shared secret files
├── traefik/
│   ├── compose.yml
│   ├── .env
│   ├── appdata/acme/acme.json
│   ├── config/             traefik dynamic config -> /rules
│   └── logs/
├── authentik/
│   ├── compose.yml
│   ├── .env
│   └── appdata/{database,redis,media,certs,custom-templates}
└── ...
```

Each service is its own compose project, named after its folder.

## Variables

Everything this role owns is prefixed `apps_`. See `defaults/main.yml`.
Service variables are never global — they are loaded per service into
`apps_service_config`.

| Variable | Purpose |
|---|---|
| `apps_docker_dir` | Root of all service projects |
| `apps_enabled_services` | What runs on this host, in dependency order |
| `apps_domain` | Public domain used in Traefik rules |
| `apps_external_volumes` | Shared SMB volumes: workspace, private, appdata |
| `apps_smb_username` / `apps_smb_password` | CIFS credentials, from vault |
| `apps_reset_service` | Set only by `reset.yml`, never in inventory |

## Adding a service

```bash
cp -r roles/ansible-role-apps/services/example-service \
      roles/ansible-role-apps/services/myapp
```

Edit `vars.yml` and `compose.yml.j2`, then add `myapp` to
`apps_enabled_services` on the host that should run it. No task file is
touched.

## Running

```bash
ansible-playbook apps.yml                     # all hosts
ansible-playbook apps.yml --limit prod-app    # one host
ansible-playbook apps.yml --tags deploy       # skip base setup
ansible-playbook reset.yml -e apps_reset_service=nextcloud
```

## Backups

Backrest driven, not Ansible driven. The role deploys the container, the
read-only mount of the appdata tree, the restic repository on the TrueNAS
`appdata` volume, and the pre/post hook scripts. Schedules and retention
are configured once in the Backrest UI.

The pre-backup hook stops the containers listed in
`services/backrest/vars.yml`, verifies they stopped, and fails the run if
any of them is still up. There is no snapshot of a running database and no
backup that fails quietly.

Restore is the only interactive operation.
