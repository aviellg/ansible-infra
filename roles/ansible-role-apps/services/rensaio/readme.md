# Rensaiō

Uses the existing per-service Ansible deployment framework. The image is pinned
by digest to the version exercised in the isolated manga lab.

- Configuration/database: `{{ apps_docker_dir }}/rensaio/appdata`, local.
- Manga: existing TrueNAS `workgroup/Manga`, mounted as `/series` through the
  `workspace` external volume's `Manga` subpath. The running application does
  not receive the whole workgroup share.
- Identity: actual app administrator UID (1001 on prod-app); service-only GID1000
  is explicitly approved to match the existing CIFS group mapping. Shared volume
  options and NAS ACLs are unchanged. Local appdata remains owned by the app UID.
- Web: `https://rensaio.<apps_domain>` through existing Traefik,
  `chain-internal-authentik@file`. No public VPS/NetBird/DNS changes are included.
- Host port 9833 binds loopback only, for local verification—not unauthenticated
  LAN/public access. Existing Authentik gating is not native Rensaiō OIDC SSO.
- Initial language: English; contribution disabled for a fresh install.
- Memory limit: 2 GiB, configurable through `apps_service_overrides.rensaio`.

## Scoped deployment

```sh
ansible-playbook deploy-service.yml --limit prod-app -e service_name=rensaio
```

This uses `deploy_service.yml` directly and does NOT provision VMs, bootstrap
hosts, install Docker, reconcile firewall/networks, or redefine SMB volumes.
The existing `workspace` volume and `t3_proxy` network must already exist.
A short-lived, network-disabled helper mounts the existing NAS volume, creates
only `Manga` if absent, and checks write/read access as the app UID. It is removed
afterward. Never create manga under an unmounted Docker-volume host `_data` path.
The configured Docker/Compose versions must support volume subpaths.

The normal inventory-driven `apps.yml`/`site.yml` workflows also include Rensaiō
when enabled, but those workflows have broader existing infrastructure actions.
No lab library, custom curator, Suwayomi, Komga or SourceMerge is imported.

## First use and updates

Complete Rensaiō's own initial setup and select English provider subscriptions.
Its multi-provider semantics are not a promise of perfect failover/gap repair.
Keep configuration local; do not put its SQLite database on SMB. Its upstream
entrypoint changes `/config` permissions internally; keep the enclosing service
project private. Change the pinned image only after deliberate validation.
Downloaded NAS media needs independent backup coverage. Existing local-appdata
backup configuration is not modified by this service definition.
