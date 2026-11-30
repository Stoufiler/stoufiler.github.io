# iGPU passthrough

This guide gives an Ubuntu VM direct access to the Intel integrated GPU (iGPU)
of the Proxmox host. Inside the VM, Docker containers such as Frigate,
Jellyfin or Go2RTC can then use Quick Sync to encode and decode video in
hardware, instead of burning CPU.

Tutorial inspired by
[this one](https://3os.org/infrastructure/proxmox/gpu-passthrough/igpu-passthrough-to-vm/).

## Before you start

- **VT-d** must be enabled in the BIOS/UEFI of the host (see
  [Installation](../installation/index.md)).
- This guide assumes Proxmox boots in UEFI mode from ZFS, as in the
  installation guide: the kernel options then live in `/etc/kernel/cmdline`.
  A host booting with GRUB uses `/etc/default/grub` instead.
- Once passed through, the iGPU belongs to the VM: the host no longer uses it,
  so its local screen stays black after boot. Manage Proxmox from the web
  interface or SSH.

!!! tip "Containers instead of a VM?"
    An LXC container can share the iGPU with the host without passthrough, by
    giving it access to `/dev/dri`. Passthrough to a VM is the right choice
    when the workload must run in a VM, for example Docker in a full Ubuntu.

## Enable IOMMU on the host

The IOMMU lets the host hand a PCI device to a VM safely.

1. Connect to Proxmox with SSH or via the web **Shell**

2. Edit the kernel command line file

    ```shell
    vim /etc/kernel/cmdline
    ```

    Append `quiet intel_iommu=on iommu=pt` to the line.
    You should get something like this:

    ```shell
    root@pve:~# cat /etc/kernel/cmdline
    root=ZFS=rpool/ROOT/pve-1 boot=zfs quiet intel_iommu=on iommu=pt
    ```

    `intel_iommu=on` turns the IOMMU on; `iommu=pt` limits it to the devices
    that are passed through, so the host keeps full performance.

3. Load the VFIO modules at boot: VFIO is the kernel framework that hands
   devices to VMs.

    ```shell
    vim /etc/modules
    ```

    Add these lines to the file:

    ```shell
    vfio
    vfio_iommu_type1
    vfio_pci
    vfio_virqfd
    ```

    You should get something like this:

    ```shell
    root@pve:~# cat /etc/modules
    # /etc/modules: kernel modules to load at boot time.
    #
    # This file contains the names of kernel modules that should be loaded
    # at boot time, one per line. Lines beginning with "#" are ignored.
    # Parameters can be specified after the module name.

    vfio
    vfio_iommu_type1
    vfio_pci
    vfio_virqfd
    ```

    !!! note
        Since kernel 6.2 (Proxmox VE 8), `vfio_virqfd` is built into `vfio`
        and the line can be omitted.

4. Apply the new kernel options to the EFI boot entries

    ```shell
    root@pve:~# proxmox-boot-tool refresh
    Running hook script 'proxmox-auto-removal'..
    Running hook script 'zz-proxmox-boot'..
    Re-executing '/etc/kernel/postinst.d/zz-proxmox-boot' in new private mount namespace..
    Copying and configuring kernels on /dev/disk/by-uuid/5EBA-2B61
        Copying kernel and creating boot-entry for 6.2.16-19-pve
        Copying kernel and creating boot-entry for 6.5.11-4-pve
        Removing old version 6.2.16-3-pve
    Copying and configuring kernels on /dev/disk/by-uuid/5EBA-9A63
        Copying kernel and creating boot-entry for 6.2.16-19-pve
        Copying kernel and creating boot-entry for 6.5.11-4-pve
        Removing old version 6.2.16-3-pve
    ```

    There is one block per disk of the ZFS mirror: both can boot.

    !!! info
        `pve-efiboot-tool` is the former name of `proxmox-boot-tool`
        and still works as an alias.

5. Reboot the host

    ```shell
    root@pve:~# reboot
    ```

6. Verify that IOMMU is enabled

    ```shell hl_lines="4"
    root@pve:~# dmesg | grep -e DMAR -e IOMMU
    [    0.017850] ACPI: DMAR 0x0000000075516000 000088 (v02 INTEL  EDK2 ...)
    [    0.017883] ACPI: Reserving DMAR table memory at [mem 0x75516000-0x75516087]
    [    0.047825] DMAR: IOMMU enabled
    [    0.106238] DMAR: Host address width 39
    ```

    !!! success
        `DMAR: IOMMU enabled` means the host is ready.

## Pass the iGPU to an Ubuntu guest VM

1. Create an Ubuntu VM (mine runs 22.04.3 LTS)

    !!! warning
        The VM must use:

        - BIOS: **OVMF (UEFI)**
        - Machine: **q35**

        These are set when the VM is created and are hard to change afterwards.

2. In **Hardware**, click on **Add > PCI Device**
    <figure markdown>
    [![Add PCI Device](../screenshots/igpu_1.png){: style="width:400px"}](../screenshots/igpu_1.png)
    *Add a new PCI Device*
    </figure>

3. Select **Raw Device** and choose the `Alder Lake-N [UHD Graphics]` device
   (`0000:00:02.0`)
    <figure markdown>
    [![Choose the iGPU device](../screenshots/igpu_2.png){: style="width:400px"}](../screenshots/igpu_2.png)
    *Choose the iGPU device*
    </figure>

4. Tick **Advanced**, then check **All Functions**, **ROM-Bar** and
   **PCI-Express**. Leave **Primary GPU** unchecked.
    <figure markdown>
    [![PCI Device options](../screenshots/igpu_3.png){: style="width:400px"}](../screenshots/igpu_3.png)
    </figure>

5. Edit **Display** and set **Graphic card** to `none`: the VM no longer has
   a virtual screen, so it does not compete with the iGPU. Use SSH from now on.
    <figure markdown>
    [![Disable the VM display](../screenshots/igpu_4.png){: style="width:400px"}](../screenshots/igpu_4.png)
    </figure>

6. Reboot the VM
7. Connect to it through SSH
8. Install the HWE (Hardware Enablement) kernel. The default kernel of Ubuntu
   22.04 is too old to fully support the Alder Lake-N iGPU; the HWE kernel is
   a newer one, still supported by Ubuntu.

    ```shell
    root@ubuntu-docker:/# apt update
    root@ubuntu-docker:/# apt install linux-image-generic-hwe-22.04
    ```

9. Reboot

    ```shell
    root@ubuntu-docker:/# reboot
    ```

10. Check that `renderD128` is present

    ```shell
    root@ubuntu-docker:~# ls /dev/dri
    by-path  card0  renderD128
    ```

    `renderD128` is the device that applications and containers use for
    hardware video.

## Check that hardware acceleration works

Install the VA-API tools and the Intel media driver, then list what the iGPU
can do:

```shell
root@ubuntu-docker:~# apt install vainfo intel-media-va-driver-non-free
root@ubuntu-docker:~# vainfo
```

The output should name the `iHD` driver and list H.264 and HEVC profiles
(`VAProfileH264Main`, `VAProfileHEVCMain`…).

To watch the iGPU at work while a container transcodes a stream:

```shell
root@ubuntu-docker:~# apt install intel-gpu-tools
root@ubuntu-docker:~# intel_gpu_top
```

## Use the iGPU in Docker

Give the container access to the device in its `docker-compose.yml`:

```yaml
services:
  myservice:
    devices:
      - /dev/dri:/dev/dri
```

Then enable hardware acceleration in the application itself (VAAPI or
Quick Sync / QSV, depending on the application).

## Troubleshooting

- **`DMAR: IOMMU enabled` is missing**: check that VT-d is enabled in the
  BIOS, that `/etc/kernel/cmdline` holds a single line, and that you ran
  `proxmox-boot-tool refresh` before rebooting.
- **The VM does not start after adding the PCI device**: check that it uses
  OVMF and q35.
- **`/dev/dri` is empty in the VM**: check that the HWE kernel is the one
  running (`uname -r`).

You're good to go!
