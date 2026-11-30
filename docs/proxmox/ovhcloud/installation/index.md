# Installation on OVHcloud

OVHcloud installs Proxmox VE on its dedicated servers from a ready-made
template: there is no ISO to upload and no console to use.

## Before you start

You need:

- an OVHcloud account
- an SSH key registered in the Control Panel, to log in to the server once it
  is installed

!!! warning
    Installing an OS erases all the data on the server.

## Install Proxmox

- Order a dedicated server on the
  [OVHcloud website](https://www.ovhcloud.com/fr/bare-metal/).
  An Eco server works too.

- Install Proxmox from the OVHcloud Control Panel
  or through the [API](https://api.ovh.com/console/#/dedicated/server)

[![Step 1](1.png){: style="width:400px"}](1.png)

[![Step 2](2.png){: style="width:400px"}](2.png)

[![Step 3](3.png){: style="width:400px"}](3.png)

!!! warning
    Don't forget to select your SSH key!

[![Step 4](4.png){: style="width:400px"}](4.png)

- Click on **Confirm**

The installation takes around 10 minutes.
You will receive an email when it's done.

!!! success
    **Your Proxmox server is now installed!**

## First login

1. Connect with SSH using your key: `ssh root@<server IP>`
2. Set a password for `root` with `passwd`: the web interface asks for it.
3. Open `https://<server IP>:8006` and log in as `root`, realm
   **Linux PAM standard authentication**.

!!! warning "Secure the server"
    The web interface and SSH face the Internet. Use a strong password,
    enable two-factor authentication (**Datacenter > Permissions > Two
    Factor**), and restrict access with the Proxmox firewall or the
    OVHcloud network firewall.

## Next step

The server has a single public IP. To give your VMs Internet access and
reach them from outside, follow [Network configuration](../configuration/index.md).
