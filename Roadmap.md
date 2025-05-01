* Add install instructions for nightly builds
* Port install instructions and SSH key guide to wiki to simplify readme
* Port roadmap to wiki
* Port wiki to new fork and build it out
* Tie testing/GA packages to GitHub releases instead of hard-coded versions in packer yaml
  * Update static references in the packer YAML
  * Update static references in the control files
* Fix LBA warnings
  * Fix LBA warnings https://github.com/TheGrandWazoo/freenas-proxmox/issues/203
* Update the documentation - <i>In Progress</i>.
  * Restructure the main README.md for better readability. 
  * Add some screenshots.
* Fix Max Lun Limit issue.
  * https://github.com/TheGrandWazoo/freenas-proxmox/issues/150
* Fix automated builds - <i>In Progress</i>.
  * General Releases
  * Alpha/Nightly Releases
* Autoinstall the SSH keys.
  * Tech spike to see if it is even doable.
* Hashicorp Vault integration.
  * Pull in secrets from a Hashicorp Vault service.  
  * Tech spike to see if it is even doable.