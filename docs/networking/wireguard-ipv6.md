# WireGuard over IPv6 with a UniFi Dream Machine

## Purpose

Make a WireGuard server hosted in Docker (inside a Proxmox LXC container)
reachable over both IPv4 and IPv6 behind a UniFi Dream Machine.

## What you need

- Freebox
- UDM SE
- Proxmox server

## Enable IPv6

### Enable bridge mode on the Freebox

- Go to [Ma Freebox](http://mafreebox.freebox.fr) and select **Bridge** in *Mode
  réseau*

[![Bridge mode](screenshots/bridge-mode.png){: style="width:400px"}](screenshots/bridge-mode.png)

### Enable IPv6 on the UniFi Internet connection

- In [UniFi](https://unifi.ui.com/), enable IPv6 on your Internet connection
  using **SLAAC**

[![Enable IPv6 - 1](screenshots/ipv6_1.png){: style="width:400px"}](screenshots/ipv6_1.png)

[![Enable IPv6 - 2](screenshots/ipv6_2.png){: style="width:400px"}](screenshots/ipv6_2.png)

- Click on **Apply Changes**

### Enable IPv6 for clients on the network

- Go to `Settings -> Networks -> 01-LAN-MGMT`

[![Enable IPv6 - 3](screenshots/ipv6_3.png){: style="width:400px"}](screenshots/ipv6_3.png)

- In the IPv6 tab, select **Manual**, then **SLAAC**

[![Enable IPv6 - 4](screenshots/ipv6_4.png){: style="width:400px"}](screenshots/ipv6_4.png)

## Enable IPv6 on the LXC container

- On your Proxmox server, open the **Network** tab of your container,
  double-click on `net0` and set IPv6 to **DHCP**

[![Container network settings](screenshots/proxmox_1.png){: style="width:400px"}](screenshots/proxmox_1.png)

- Click on **OK**
- Restart the networking service inside the container:

```bash
service networking restart
```

[![Restart networking](screenshots/proxmox_2.png){: style="width:400px"}](screenshots/proxmox_2.png)

- Run `ip a`: you should see your SLAAC IPv6 address

[![SLAAC IPv6 address](screenshots/proxmox_3.png){: style="width:400px"}](screenshots/proxmox_3.png)
