# TrueNAS-first native boot order

Configured through `configure-truenas-boot-order.yml`, not the general provisioning/site playbooks.

| VM | Name | Autostart | Startup |
|---|---|---|---|
|102|TRUENAS|preserved enabled|order=1,up=180|
|100|prod-app|preserved enabled|order=2,up=30|
|101|prod-hermes|preserved enabled|order=3,up=30|
|103|manga-lab-01|preserved disabled|unchanged/unset|

On automatic host startup: TrueNAS first, wait180seconds, prod-app, wait30seconds, prod-hermes. Native managed shutdown reverses that order, keeping TrueNAS last. No running guest was stopped/restarted for this configuration; no cold-boot acceptance is claimed.

IMPORTANT: this is a timer, not NAS/pool/SMB readiness gating. If NAS startup takes longer than180seconds, dependent guests can still start before the share is ready. No hookscript or alternate boot orchestrator was installed. SMB TCP445 current reachability was separately verified, not proof of future boot readiness.

Read-only plan:
`ansible-playbook configure-truenas-boot-order.yml --limit prod-hermes -e boot_evidence_dir=/home/aviel/.cache/hermes/truenas-boot-order/plan`

Apply only under task authorization:
`ansible-playbook configure-truenas-boot-order.yml --limit prod-hermes -e boot_apply=true -e boot_evidence_dir=/home/aviel/.cache/hermes/truenas-boot-order/apply`

Execution is controller-local despite inventory host prod-hermes; API updates contain only startup + fresh digest. Complete current/effective/pending/power baselines and readbacks reject unrelated changes. Existing startup down timeouts/follower up values and all onboot flags are preserved. Run the eight unit tests at `tests/truenas-boot-order/test_truenas_boot.py` before modifying policy.

For future VMs: do not enable autostart or run broad provisioning just to set order. Review identity/dependencies, extend boot_expected and explicitly assign unique order>=4; order1 reserved for NAS. The playbook intentionally rejects unexpected guests/HA/pending changes. No lab VM autostart enablement implied.

Before rollback, obtain approval and restore only original startup fields using fresh API digests; original100/101 startup absent,102 order=2. Never alter boot-disk order/onboot or replay stale digests.
