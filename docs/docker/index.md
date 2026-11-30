# Overview

Most of my self-hosted services run as Docker containers inside a VM or an
LXC container on [Proxmox](../proxmox/index.md). Each service is described by
a `docker-compose.yml` file, so it can be redeployed in one command.

## Guides

- [Stream a remote camera using Go2RTC and WireGuard](wireguard_go2rtc_nat/index.md):
  watch a camera installed at another location, live, in the Apple Home app,
  through a site-to-site WireGuard tunnel.
