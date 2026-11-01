# fusionwold
A server for vmware Fusion on MacOS, that listens for Wake On LAN (wol)
packets, and starts or resumes virtual machines.

Fusion does not support Wake On LAN (WOL). This server program interacts with
the Fusion REST API, available when you run the vmware Fusion 'vmrest' server.
It queries Fusion for a list of Virtual Machines and the MAC Addresses of each.
When a WOL "magic" packet is heard on any interface that MacOS has and is up,
the server checks to see if the MAC address contained in it matches any of the
interfaces belonging to the virtual machines. If it does, the server tells
Fusion to turn the machine on.

Encrypted virtual machines are supported. A file called vmpasswd (placed in
/usr/local/etc by default) contains lines with the Virtual Machine ID and the
password. The ID and the Password for any encrypted virtual machines can be
found in the MacOS Keychain. If you specified a password when creating or
encrypting a virtual machine, you should use that password (it might not be
stored in the Keychain). See: https://community.broadcom.com/vmware-cloud-foundation/discussion/location-of-encrypted-vm-password-in-keychain for more details.

