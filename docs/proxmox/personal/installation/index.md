# Installation

This guide installs Proxmox VE on the mini PC described in
[Hardware](../presentation.md), with the system on a ZFS mirror (RAID1) across
both disks.

## Before you start

You need:

- the latest Proxmox VE ISO, from the
  [official download page](https://www.proxmox.com/en/downloads)
- a USB stick of at least 2 GB (it will be erased)
- a screen and a keyboard plugged into the mini PC for the installation
- a network cable connected to your router

Write the ISO to the USB stick with [balenaEtcher](https://etcher.balena.io/),
[Rufus](https://rufus.ie/) (in DD mode) or `dd` on Linux/macOS.

In the BIOS/UEFI of the mini PC:

- enable **Intel VT-x** (virtualization) and **VT-d** (needed later for
  [iGPU passthrough](../configuration/iGPU%20passthrough.md))
- boot from the USB stick

!!! warning
    The installation erases the disks you select.

## Step 1

<figure markdown>
[![Step 1](../screenshots/install_1.png){: style="width:400px"}](../screenshots/install_1.png)
*Select the first entry (Install Proxmox VE)*
</figure>

## Step 2

<figure markdown>
[![Step 2](../screenshots/install_2.png){: style="width:400px"}](../screenshots/install_2.png)
*Accept the End User License Agreement (EULA)*
</figure>

## Step 3

<figure markdown>
[![Step 3](../screenshots/install_3.png){: style="width:400px"}](../screenshots/install_3.png)
*Click on **Options**, choose ZFS (RAID1) and click on **Next***
</figure>

!!! info "Why ZFS RAID1"
    The two disks hold the same data. If one fails, Proxmox keeps running on
    the other until you replace it. ZFS also checks every block it reads
    against a checksum and repairs silent corruption from the healthy copy.

## Step 4

<figure markdown>
[![Step 4](../screenshots/install_4.png){: style="width:400px"}](../screenshots/install_4.png)
*Configure your location and time zone*
</figure>

## Step 5

<figure markdown>
[![Step 5](../screenshots/install_5.png){: style="width:400px"}](../screenshots/install_5.png)
*Set a password and a valid email*
</figure>

The password is the one of the `root` account. The email receives alerts, for
example when a disk of the mirror fails.

## Step 6

<figure markdown>
[![Step 6](../screenshots/install_6.png){: style="width:400px"}](../screenshots/install_6.png)
*Adjust the network configuration to your needs*
</figure>

Give the server a fixed IP address outside the DHCP range of your router (or
reserve it in the router), so its address never changes.

## Step 7

<figure markdown>
[![Step 7](../screenshots/install_7.png){: style="width:400px"}](../screenshots/install_7.png)
*Install Proxmox*
</figure>

## Step 8

<figure markdown>
[![Step 8](../screenshots/install_8.png){: style="width:400px"}](../screenshots/install_8.png)
*Proxmox is installed*
</figure>

Remove the USB stick and let the server reboot.

## After the installation

1. Open `https://<server IP>:8006` in a browser and log in as `root` with
   the password from step 5. Your browser warns about the self-signed
   certificate: this is expected.
2. Without a subscription, switch to the free update repository: in
   **Node > Updates > Repositories**, disable the `enterprise` repositories
   and **Add** the `No-Subscription` one.
3. Update the system: **Node > Updates > Refresh**, then **Upgrade**
   (or `apt update && apt full-upgrade` in the shell).
4. Check the health of the mirror:

    ```shell
    root@pve:~# zpool status rpool
    ```

    Both disks should be `ONLINE`, with no errors.

!!! success
    Proxmox is ready: you can create your first VM or LXC container.
