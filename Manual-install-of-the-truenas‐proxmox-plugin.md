Please be aware that this plugin uses the TrueNAS APIs and NOT the ssh/scp interface like the other plugins use, but...

You will still need to configure the SSH connector for listing the ZFS Pools because this is currently being done in a Proxmox module (ZFSPoolPlugin.pm). To configure this please follow the steps at https://pve.proxmox.com/wiki/Storage:_ZFS_over_iSCSI that have to do with SSH between Proxmox VE and TrueNAS. The code segment should start out `mkdir /etc/pve/priv/zfs`.

I am currently in development to remove this dependency from the ZFSPoolPlugin.pm so it is done in the TrueNAS.pm.

Install the perl REST Client and git packages from the repository.

```
apt-get install librest-client-perl git
```

Issue the following (You can be in any directory you'd like but I use /root)

```
git clone https://github.com/Jonah-May-OSS/truenas-proxmox.git
cd truenas-proxmox
```

If you want to use the current development branch (default) then issue...

```
git checkout develop
```

If you want to use the current stable branch then issue...

```
git checkout 1.0
```

Next issue the following commands to patch the needed files for the TrueNAS Interface

```
patch -b /usr/share/pve-manager/js/pvemanagerlib.js < pve-manager/js/pvemanagerlib.js.patch
patch -b /usr/share/perl5/PVE/Storage/ZFSPlugin.pm < perl5/PVE/Storage/ZFSPlugin.pm.patch
patch -b /usr/share/pve-docs/api-viewer/apidoc.js < pve-docs/api-viewer/apidoc.js.patch
```

Use the following command to copy the needed file for the TrueNAS connector.

```
cp perl5/PVE/Storage/LunCmd/FreeNAS.pm /usr/share/perl5/PVE/Storage/LunCmd/TrueNAS.pm
```

Execute the following at a console command prompt to active the above

```
systemctl restart pvedaemon
systemctl restart pveproxy
systemctl restart pvestatd
```

Remember to follow the instructions mentioned above for the SSH keys.

Refresh the Proxmox GUI in your browser to load the new Javascript code.

Add your new TrueNAS ZFS-over-iSCSI storage using the TrueNAS-API.

Thanks for your support.