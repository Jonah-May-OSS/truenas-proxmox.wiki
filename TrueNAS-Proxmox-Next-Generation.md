As I try different things of making the ZFS over iSCSI more dynamic to allow for the TrueNAS LunCmd plugin I am always thinking "How do I make this a non-patch based add-in?".

Well under the Storage.pm located at /usr/share/perl5/PVE/Storage/Storage.pm there is a mechanism for adding a "custom" storage plugin. This method was almost the same code that I was writing to patch in the ZFSPlugin.pm.

So I am thinking that I can basically take the ZFSPlugin.pm and copy it to a TrueNAS-ZiSCSI.pm file and make all the changes needed to be just for TrueNAS. The TrueNAS.pm under the LunCmd directory would stay the same.

This would accomplish a package that is just TrueNAS based and "hopefully" not have and patches to the Proxmox VE system files.

More to come.