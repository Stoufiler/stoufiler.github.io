# Network configuration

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

Restart the networking service: `service networking restart`

You should see something like this:
<figure markdown>
[![New network added](../screenshots/new_network_added.png){: style="width:400px"}](../screenshots/new_network_added.png)
</figure>

With this configuration, simply select the `vmbr1` network when you create a VM.

## NAT port forwarding

To forward a port, edit `/etc/network/interfaces` again and add these lines
to the `iface vmbr1 inet static` block, adapting the port and destination IP
to your needs:

```text
post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 3389 \
  -j DNAT --to 10.0.0.2:3389
post-down iptables -t nat -D PREROUTING -i vmbr0 -p tcp --dport 3389 \
  -j DNAT --to 10.0.0.2:3389
```

## Add a DHCP and DNS server to your Proxmox Virtual Environment

We will use dnsmasq, a simple and lightweight DHCP/DNS server.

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

Restart the service:

```bash
service dnsmasq restart
```

That's all!
Now, any VM attached to the **vmbr1** network gets network access and an
automatically assigned IP.

## Bonus: add DNS records available to all clients

dnsmasq makes local DNS records really easy: it serves the entries of the
host's `/etc/hosts` file.

```bash
vim /etc/hosts

10.0.0.2 server1.stephang.local
```

Restart dnsmasq (`service dnsmasq restart`) and every client on **vmbr1**
will resolve this record.
