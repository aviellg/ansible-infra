# Proxmox VM role

Provisions Ubuntu cloud-image VMs, configures cloud-init, starts them, and
discovers their address through the guest agent for the current playbook run.

## Optional VLAN tag

Set vm_vlan_tag under an individual host in inventory/hosts.yml, or under
group vars to use the same VLAN for a group. Accepted IDs are 1 through 4094.
Omit it, set it to an empty string, or use null for an untagged interface.

Example host settings:

    prod-app:
      host_provision: true
      vm_vlan_tag: 90

The tag is added to net0 on vmbr0 for both the configuration check and VM
creation. It is a Proxmox NIC access VLAN, not a VM metadata tag. The Proxmox
bridge and upstream network must already support the selected VLAN.

The role's existing VM update behavior is unchanged; this setting is supplied
when provisioning. It does not add a separate live NIC reconfiguration task.
