# Hardware

My home Proxmox server is a mini PC: small, silent, and cheap to run 24/7.

## Beelink S12 Pro Mini PC

| Component | Details |
| --------- | ------- |
| CPU | Intel N100 (Alder Lake-N), 4 cores / 4 threads, up to 3.4 GHz, 6 W TDP |
| GPU | Intel UHD Graphics (integrated), with Quick Sync Video |
| RAM | 16 GB DDR4 |
| Storage | 2 × 500 GB: one NVMe SSD and one SATA SSD |

## Why this machine

- **Power consumption**: a few watts at idle, which matters for a machine that
  never sleeps.
- **Enough for a homelab**: 4 cores and 16 GB of RAM run several LXC
  containers and a couple of VMs comfortably.
- **Hardware video transcoding**: the integrated GPU encodes and decodes video
  (H.264, HEVC…) with Quick Sync. Passed through to a VM, it handles camera
  streams or media transcoding without loading the CPU. See
  [iGPU passthrough](configuration/iGPU%20passthrough.md).
- **Two disks**: they are mirrored with ZFS during the
  [installation](installation/index.md), so a disk failure does not take the
  server down.

!!! info
    In a mirror, writes go to both disks, so the pair runs at the speed of the
    slower one (the SATA SSD here). Usable capacity is that of one disk:
    500 GB.
