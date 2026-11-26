# Paperless-ngx

Deploy with the existing apps.yml playbook and apps_enabled_services=["paperless"].

Access https://paperless.<apps_domain> through the external Authentik chain.
Paperless has its own login; Authentik forward authentication is an access gate, not OIDC.
Initial admin credentials are vault_apps_paperless_admin_user and
vault_apps_paperless_admin_password. Bootstrap credentials do not reset an existing user.

All persistent folders live under <apps_docker_dir>/paperless/appdata:
data, consume (temporary import inbox), export, db, and broker.
These are included by the current Backrest Docker directory plan.
Document originals, archives and thumbnails live in the existing workspace SMB
volume at workgroup/documents/paperless (PAPERLESS_MEDIA_ROOT).
This NAS folder is NOT included in the current local Docker Backrest plan; protect
it with NAS backups and restore it together with the corresponding database.
Paperless manages this folder; access through Nextcloud should be read-only. Never mount existing general documents as consume:
successfully consumed documents are removed from that folder.

The pinned Paperless version is 3.3.0, with PostgreSQL 18 and Valkey 9.
Keep the database major version fixed for restore and upgrade planning.
OCR defaults to English. Service overrides can set ocr_language (e.g. eng+heb)
and ocr_languages (e.g. heb, additional language packs to install).

The Nextcloud integration is a separate app. Its API connection requires a route
that does not redirect API-token requests to the Authentik browser login; configure
that integration separately rather than exposing an unauthenticated public API.
For public browser access, add paperless.<apps_domain> to NetBird services as for Nextcloud.
