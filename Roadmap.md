
* Fix LBA warnings
  * Fix LBA warnings https://github.com/TheGrandWazoo/freenas-proxmox/issues/203
* Moving disks between storage targets seems to be limited to NIC speeds on the Proxmox host, even when both targets are the same TrueNAS box. Can we route storage traffic directly between hosts instead of using the Proxmox host between them?
* Investigate retiring patch files/sed for a better solution - https://pve.proxmox.com/wiki/Storage_Plugin_Development
  * While this is performed, code should be rewritten so that calls are made via API to the JSON-RPC in order to retire passwordless SSH.