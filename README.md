# ProxMox on a Laptop
How I setup ProxMox on my laptops.

This based on this guide
https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_12_Bookworme

1. Download the latest Debian stable.
2. At tasksel, (the step in the install where it asks what components you want) enable ssh server and gnome.
3. Post install remove the packages you don't want/need (the userland stuff)
4. Follow the instructions on the link above. Note: since I used Debian 13.1, I needed to change any reference to `bookworm` to `trixie`
5. Setup NAT for wireless card
