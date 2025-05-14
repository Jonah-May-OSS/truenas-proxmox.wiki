## Pre-Requisite: Configure passwordless root login to TrueNAS on Proxmox nodes
You will need to configure the SSH connector for listing the ZFS Pools because this is currently being done in a Proxmox module (ZFSPoolPlugin.pm). To configure this please follow the steps at https://pve.proxmox.com/wiki/Storage:_ZFS_over_iSCSI that have to do with SSH between Proxmox VE and TrueNAS. The code segment should start out mkdir /etc/pve/priv/zfs.

* Remember to follow the instructions mentioned above for the SSH keys.
* Refresh the Proxmox GUI in your browser to load the new Javascript code.

## Step 1: Add package repository
### Select at least one option based on your preference. Can be combined.

<details><summary>Option A: For stable releases <b>(Recommended)</b></summary>

 ### truenas-proxmox repo - Currently follows the 3.0 branch.

 1. Select one of the following GPG Key locations based on your preference.

 ```bash
 # Preferred - based on documentation. Copy and paste to bash command line:
 keyring_location=/usr/share/keyrings/jonah-may-oss-truenas-proxmox-keyring.gpg
 ```

 ```bash
 # Alternative - If you wish to continue with the old ways.  Copy and paste to bash command line:
 keyring_location=/etc/apt/trusted.gpg.d/jonah-may-oss-truenas-proxmox.gpg
 ```

 2. Copy and paste to bash command line to load the GPG key to the location selected above:
 ```bash
 curl -1sLf 'https://dl.cloudsmith.io/public/jonah-may-oss/truenas-proxmox/gpg.7E6C3EBFF19F8651.key' |  gpg --dearmor >> ${keyring_location}
 ```

 3. Copy and paste the following code to bash command line to create '/etc/apt/sources.list.d/jonah-may-oss-repo.list'
 ```bash
 cat << EOF > /etc/apt/sources.list.d/jonah-may-oss-repo.list
 # Source: Jonah May OSS
 # Site: https://cloudsmith.io
 # Repository: Jonah May OSS / truenas-proxmox
 # Description: TrueNAS plugin for Proxmox VE - Production
 deb [signed-by=${keyring_location}] https://dl.cloudsmith.io/public/jonah-may-oss/truenas-proxmox/deb/debian any-version main

 EOF
 ```

</details>

<details><summary>Option B: For beta releases</summary>
 
 1. Select one of the following GPG Key locations based on your preference.

 ```bash
 # Preferred - based on documentation. Copy and paste to bash command line:
 keyring_location=/usr/share/keyrings/jonah-may-oss-truenas-proxmox-testing-keyring.gpg
 ```

 ```bash
 # Alternative - If you wish to continue with the old ways.  Copy and paste to bash command line:
 keyring_location=/etc/apt/trusted.gpg.d/jonah-may-oss-truenas-proxmox-testing.gpg
 ```

 2. Copy and paste to bash command line to load the GPG key to the location selected above:
 ```bash
 curl -1sLf 'https://dl.cloudsmith.io/public/jonah-may-oss/truenas-proxmox-testing/gpg.02DA93FB91DEBFD9.key' |  gpg --dearmor >> ${keyring_location}
 ```

 3. Copy and paste the following code to bash command line to create '/etc/apt/sources.list.d/jonah-may-oss-repo.list'
 ```bash
 cat << EOF > /etc/apt/sources.list.d/jonah-may-oss-repo.list
 # Source: Jonah May OSS
 # Site: https://cloudsmith.io
 # Repository: Jonah May OSS / truenas-proxmox-testing
 # Description: TrueNAS plugin for Proxmox VE - Testing
 deb [signed-by=${keyring_location}] https://dl.cloudsmith.io/public/jonah-may-oss/truenas-proxmox-testing/deb/debian any-version main

 EOF
 ```

</details>

<details><summary>Option C: For nightly releases</summary>
 
 1. Select one of the following GPG Key locations based on your preference.

 ```bash
 # Preferred - based on documentation. Copy and paste to bash command line:
 keyring_location=/usr/share/keyrings/jonah-may-oss-truenas-proxmox-snapshots-keyring.gpg
 ```

 ```bash
 # Alternative - If you wish to continue with the old ways.  Copy and paste to bash command line:
 keyring_location=/etc/apt/trusted.gpg.d/jonah-may-oss-truenas-proxmox-snapshots.gpg
 ```

 2. Copy and paste to bash command line to load the GPG key to the location selected above:
 ```bash
 curl -1sLf 'https://dl.cloudsmith.io/public/jonah-may-oss/truenas-proxmox-snapshots/gpg.652A052F8CD3B4F0.key' |  gpg --dearmor >> ${keyring_location}
 ```

 3. Copy and paste the following code to bash command line to create '/etc/apt/sources.list.d/jonah-may-oss-repo.list'
 ```bash
 cat << EOF > /etc/apt/sources.list.d/jonah-may-oss-repo.list
 # Source: Jonah May OSS
 # Site: https://cloudsmith.io
 # Repository: Jonah May OSS / truenas-proxmox-snapshots
 # Description: TrueNAS plugin for Proxmox VE - Snapshots
 deb [signed-by=${keyring_location}] https://dl.cloudsmith.io/public/jonah-may-oss/truenas-proxmox-snapshots/deb/debian any-version main

 EOF
 ```

</details>

## (Optional) Step 2: Migrating from freenas-proxmox

1. Remove freenas-proxmox on each node
```
 apt remove freenas-proxmox
```

2. Edit the cluster storage config on a host with
```
 nano /etc/pve/storage.cfg
```

3. Find the storage entry, for example
```
 zfs: HDD01
        blocksize 16k
        iscsiprovider freenas
        pool HDD01
        portal 192.168.5.21
        target iqn.2005-10.org.freenas.ctl:proxmox01
        content images
        nowritecache 0
        sparse 0
```

4. Change iscsiprovider entry from `freenas` to `truenas`

5. Exit out of nano, saving the changes

6. Restart the Proxmox services on each host
```
 systemctl restart pve-cluster pvedaemon pveproxy
```

## Step 3: Install truenas-proxmox package

Issue the following to install the package:
 ```bash
 apt update
 apt install truenas-proxmox
 ```

## Step 4: Maintenance

Do upgrades via apt at the command line or the Proxmox Update subsystem; the package will automatically issue all commands to patch the files.
  ```bash
  apt update
  apt [full|dist]-upgrade
  ```

## Step 5: Attaching storage

1. Reload the Proxmox UI
2. Browse to Datacenter -> Storage
3. Select Add -> ZFS over iSCSI

![image](https://github.com/user-attachments/assets/408051c4-5be5-4ab0-a0b2-d56002aab282)

4. Specify a name for the storage
5. Set the IP or DNS name of the TrueNAS server under Portal
6. Fill in the name of the storage pool under Pool
7. Set the block size. Defaults to 4k but likely is 16k as this is the TrueNAS ZVOL default.
8. Fill in the iSCSI target name under target. Ex. `iqn.2005-10.org.freenas.ctl:proxmox01`
9. Select "TrueNAS" for iSCSI Provider.
10. Click Add.

![image](https://github.com/user-attachments/assets/52ff9845-460c-46da-bd6e-4a7ea506110b)


