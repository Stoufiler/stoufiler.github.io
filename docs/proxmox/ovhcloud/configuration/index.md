# Network configuration

An OVHcloud dedicated server comes with **one** public IPv4. VMs cannot use
it directly, and an additional IP costs extra and needs a virtual MAC address
generated in the OVHcloud Control Panel.

The alternative, described here, is to build a private network for the VMs
on the host and share the public IP with NAT, like a home router does:

```text
Internet ── public IP ── vmbr0 (host) ── NAT ── vmbr1 10.0.0.1/24
                                                   ├── VM 10.0.0.2
                                                   └── VM 10.0.0.3
```

- VMs reach the Internet through the host (masquerading).
- From the Internet, a VM is reachable only on the ports you forward to it.
- dnsmasq hands out IP addresses and local DNS names to the VMs.

## Give VMs network access without an additional IP

**In a shell on your Proxmox host:**

Edit `/etc/network/interfaces` and add the following at the end of the file:

```text title="/etc/network/interfaces"
auto vmbr1
iface vmbr1 inet static
  address 10.0.0.1/24
  netmask 255.255.255.0
  bridge-ports none
  bridge-stp off
  bridge-fd 0
  post-up echo 1 > /proc/sys/net/ipv4/ip_forward
  post-up iptables -t nat -A POSTROUTING -s '10.0.0.0/24' -o vmbr0 -j MASQUERADE
  post-down iptables -t nat -D POSTROUTING -s '10.0.0.0/24' -o vmbr0 -j MASQUERADE
```

What each part does:

- `vmbr1` is a new bridge, a virtual switch, with no physical port
  (`bridge-ports none`): only VMs plug into it.
- The host takes `10.0.0.1` on it and acts as the gateway of the VMs.
- `ip_forward` lets the host route packets between `vmbr1` and `vmbr0`.
- The `MASQUERADE` rule rewrites the source address of outgoing packets to
  the public IP, and translates the replies back.

Apply the configuration:

```bash
ifreload -a
```

!!! info
    Proxmox uses ifupdown2: `ifreload -a` applies the changes without
    cutting the connection. You can also click on **Apply Configuration**
    in **Node > System > Network**.

You should see the new bridge in **Node > System > Network**:
<figure markdown>
[![New network added](../screenshots/new_network_added.png){: style="width:400px"}](../screenshots/new_network_added.png)
</figure>

With this configuration, select the `vmbr1` bridge when you create a VM.
Until dnsmasq is set up (below), configure the VM manually: an IP in
`10.0.0.0/24`, gateway `10.0.0.1`, and a public DNS server such as `1.1.1.1`.

## NAT port forwarding

To make a service of a VM reachable from the Internet, forward a port of the
public IP to it. Edit `/etc/network/interfaces` again and add these lines to
the `iface vmbr1 inet static` block, adapting the port and destination IP to
your needs:

```text
post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 3389 \
  -j DNAT --to 10.0.0.2:3389
post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 3389 \
  -j DNAT --to 10.0.0.2:3389
```

This example forwards TCP port 3389 (Remote Desktop) to the VM `10.0.0.2`.
Apply with `ifreload -a`, then check the rules:

```bash
iptables -t nat -L -n -v
```

!!! warning
    A forwarded port is open to the whole Internet and gets scanned within
    minutes. Avoid exposing Remote Desktop or SSH this way: prefer a VPN
    such as WireGuard, or at least restrict the source addresses with
    `-s <your IP>` in the rule.

## Add a DHCP and DNS server to your Proxmox Virtual Environment

Setting IPs by hand in every VM gets old fast. dnsmasq is a small server that
does both DHCP (it hands out IP addresses) and DNS (it resolves names).

```bash
apt install dnsmasq -y
```

Edit the configuration file:

```bash
vim /etc/dnsmasq.conf
```

Fill in these values:

```text title="/etc/dnsmasq.conf"
# Upstream DNS server
server=1.1.1.1
# Interface dnsmasq listens on
interface=vmbr1
# Optional local domain
domain=stephang.local
# DHCP range and lease time (example values)
dhcp-range=10.0.0.10,10.0.0.150,1h
# Default gateway handed out to clients
dhcp-option=vmbr1,3,10.0.0.1
# Already present in the file (around line 538): just uncomment it
dhcp-leasefile=/var/lib/misc/dnsmasq.leases
# Optional: reserve an IP for a specific MAC address
dhcp-host=E6:13:98:65:CA:9F,10.0.0.2,SERVER1
dhcp-host=A2:84:14:27:FE:4B,10.0.0.3,SERVER2
```

!!! info
    Reserved addresses (`dhcp-host`) sit outside the DHCP range, so they are
    never handed to another VM. The MAC address of a VM is shown in its
    **Hardware > Network Device**.

Restart the service:

```bash
service dnsmasq restart
```

That's all!
Now, any VM attached to the **vmbr1** network gets network access and an
automatically assigned IP.

To see which VM got which address:

```bash
cat /var/lib/misc/dnsmasq.leases
```

## Bonus: add DNS records available to all clients

dnsmasq makes local DNS records really easy: it serves the entries of the
host's `/etc/hosts` file.

```bash
vim /etc/hosts

10.0.0.2 server1.stephang.local
```

Restart dnsmasq (`service dnsmasq restart`) and every client on **vmbr1**
will resolve this record. Check from a VM:

```bash
nslookup server1.stephang.local
```

## Troubleshooting

- **A VM has no Internet access**: from the VM, `ping 10.0.0.1` tests the
  link to the host, `ping 1.1.1.1` the NAT, and `ping ovhcloud.com` the DNS.
  On the host, `cat /proc/sys/net/ipv4/ip_forward` must print `1`.
- **A VM gets no IP**: check that it is attached to `vmbr1` and that dnsmasq
  runs (`systemctl status dnsmasq`).
- **A forwarded port does not answer**: check the rule with
  `iptables -t nat -L -n -v` (its counters grow when packets arrive), and the
  firewall of the VM itself.
