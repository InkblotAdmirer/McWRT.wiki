This repository is branched from Chadster766/McWRT and is intended to add security updates for features I use.  These are:

DDNS (and thus curl allowing https)
OpenVPN (and thus OpenSSL)
Dropbear

The changes introduced may not be desirable for general audiences.  Current known limitations:

- curl "menu picks" from make menuconfig aren't working -- thus .config is manually adjusted (and included in the repository
- note that to take advantage of curl a certificate is required in /etc/ssl/certs.  see
        http://wiki.openwrt.org/doc/howto/ddns.client
- ipset is required to clear warnings on firewall start/restart.  Patches from this package were not being applied to the compiled kernel code, so they were added to the kernel patches
- note that curl and ipset packages must be removed from feeds as they are now included in package folder, and due to the kernel changes from ipset patch it may not be wise to deselect them

OpenVPN - I start this from /etc/rc.local with command "openvpn --config /etc/config/ovpn/{server config}.ovpn".  Thus I didn't pay too much attention to flags in Config.
- note that openvpn and openvpn-easy-rsa were also removed from feeds and included in package folder

Dropbear - updated from openwrt package repository.  Startup methods have changed, thus the original init script was left intact)

Tests
- DDNS https fetches working
- VPN connections working with server/client configs that were modified from pre-existing working solutions (windows client to windows client, which is now windows client to openwrt client)
- SSH connections to router work, including port forwarding through tunnels.  Other features untested.
