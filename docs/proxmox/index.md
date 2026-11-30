# Overview

[Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment/overview)
is an open-source virtualization platform: it runs virtual machines (KVM) and
lightweight containers (LXC) and manages them from a web interface.

I run it in two places:

## OVHcloud dedicated server

A rented server in a datacenter, with a single public IP.

- [Installation](ovhcloud/installation/index.md): install Proxmox from the
  OVHcloud Control Panel in a few clicks.
- [Configuration](ovhcloud/configuration/index.md): give VMs Internet access
  through NAT, forward ports to them, and hand out IPs and local DNS names
  with dnsmasq.

## Personal server at home

A low-power mini PC that hosts my home services.

- [Presentation](personal/presentation.md): the hardware and why I chose it.
- [Installation](personal/installation/index.md): install Proxmox from a USB
  stick on a ZFS mirror.
- [iGPU passthrough](personal/configuration/iGPU%20passthrough.md): give a VM
  the Intel integrated GPU for hardware video encoding and decoding.
