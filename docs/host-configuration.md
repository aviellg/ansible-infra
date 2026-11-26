# Native inventory configuration

All non-secret group defaults, host membership, VM settings, domains, enabled
applications and service overrides are in inventory/hosts.yml. Ansible assigns
them to each host automatically. Host variables override group variables;
dictionary values are replaced by Ansible's default inventory behavior.
Vault files remain in inventory/group_vars/<environment>/vault.yml.
The existing environment names homelab and work are preserved.

Group vars go under all.children.<environment>.vars.
Individual settings go under all.children.<environment>.hosts.<hostname>.
Use apps_enabled_services for ordered service names, apps_domain for the host
domain, and apps_service_overrides.<service> for service vars.yml overrides.
Enable only services with definitions under roles/ansible-role-apps/services.

Connection behavior:
- Provisioning discovers the new VM address through the Proxmox guest agent
  and uses it for the current run while preserving the inventory hostname.
- Fresh apps-only and bootstrap-only runs use the inventory hostname.
- Set ansible_host to an IP or FQDN when the inventory hostname cannot resolve
  from the controller. DHCP availability alone does not provide DNS.
- Setting a VM hostname does not automatically register a DNS record.
- DHCP reservations and DNS records keep hostname access stable.
- host_provision enables provisioning in full runs; apps-only runs never
  perform Proxmox discovery. Existing unmanaged hosts set host_provision: false.

Commands:
    ansible-playbook site.yml --limit homelab
    ansible-playbook apps.yml --limit prod-app
    ansible-playbook temp_vm_only.yml --limit prod-app
    ansible-playbook validate-config.yml
    ansible-playbook validate-apps.yml
    ansible-playbook -i tests/native-inventory.yml validate-config.yml

VM settings use existing role names: vm_name, vm_cores, vm_memory,
vm_disk_size, vm_ip, vm_subnet, vm_gateway, vm_dns, vm_storage_pool.
vm_ip configures the guest's network; ansible_host selects the SSH destination.
Keep credentials as vault references. There is no custom host loader role.

Optional VM VLAN: set vm_vlan_tag: 90 on a host or group. Omit it or set it empty/null for an untagged NIC. Valid VLAN IDs are 14094; the Proxmox bridge and upstream network must support that VLAN.
