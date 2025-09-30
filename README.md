# ProxMox on a Laptop
How I setup ProxMox on my laptops.

Warning: I wouldn't suggest this approach unless you're rather comfortable with Debian and ProxMox. This is not for everyone.

This based on this guide
https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie

High level overview:
1. Download the latest Debian stable.
2. At `tasksel`, (the step in the install where it asks what components you want) unselect everything. Optional: enable ssh server.
3. Post install run `sudo apt install gnome-core` (installs the bare minimum needed for a graphics enviornment)
4. Then follow the instructions on the link above.

NOTE: after following the guide and doing a reboot, at this point... my wifi card could no longer reliably connect to the network.
I am using an EDIMax usb wifi adapter dongle... and things are good to go.


Networking:
This is where things can get super complex... your network needs may differ from mine.
I need fully isolated network zones and sometimes I need to use the same IP ranges in different virtualized enviornments. This means that I must:

1. NAT wireless network access
2. Do L3 routing isolation

configuration of vmbr0 (bridged wifi adapter) in /etc/network/interfaces
```
auto vmbr0
iface vmbr0 inet static
  address 10.254.0.1/16
  gateway 10.254.0.254
  bridge-ports [USB WIFI ADAPTER]
  bridge-stp off
  bridge-fd 0
  metric 800
```

Other changes:
Have system power off when laptop lid is closed (there's trigger buttons on my laptop that get hit and cause the system to wake up)
change /etc/systemd/logind.conf and uncomment and change this line
`HandleLidSwitch=poweroff`

