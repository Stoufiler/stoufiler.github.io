# Step-by-Step Guide to Replacing Orange LIVEBOX with UDM PRO SE

With Orange fiber (FTTH), the Livebox does two jobs: it terminates the fiber
(it contains the ONT, the fiber modem) and it routes your network. This guide
replaces it entirely with a UniFi Dream Machine Pro SE (UDM PRO SE).

## How it works

The fiber plugs into a **GPON SFP stick**, a tiny ONT that fits in the SFP+
port of the UDM. For the Orange network to accept it, the stick must present
the identity of your Livebox (serial number, hardware and software versions),
and the UDM must authenticate like the Livebox does (VLAN 832, DHCP options).
All these values are read from your own Livebox in STEP 7.

```text
Before: fiber ── Livebox (ONT + router) ── UDM PRO SE ── your network
After:  fiber ── GPON stick in UDM PRO SE (SFP+ port) ── your network
```

## Before you start

- **Internet only**: this guide covers Internet access. Orange TV and the
  landline phone, which rely on the Livebox, are not covered.
- **Keep the Livebox** connected and working until STEP 7: the values it
  holds are required.
- **Plan an Internet cut** from STEP 8, when the fiber leaves the Livebox,
  to STEP 10.
- **Keep the Livebox afterwards**: it is your way back if anything goes
  wrong (see [Rollback](#rollback)), and Orange expects it back if you end
  your contract.

## What do you need?

- 1 [UDM PRO SE][udm-pro-se]{target=_blank}
- 1 [LEOX GPON STICK LXT-010S-H][leox-gpon]{target=_blank}
- 1 fiber cable that matches your stick: [SC-APC / SC-UPC](https://amzn.to/3lh8xCA){target=_blank}
  or SC-APC / SC-APC (see below)

!!! info
    You can order the GPON by [sending an email](mailto:sales@leolabs.pl) or
    through the [contact page](https://www.leolabs.pl/contact.html){target=_blank}.
    The price is 70 USD net per piece, plus 23% VAT for individuals,
    plus delivery.
    It comes to around 90 EUR for an individual, depending on the exchange rate
    and the delivery destination.

!!! warning "The color of the socket of your GPON decides the cable"
    The fiber wall socket in your house/apartment is always green (SC-APC).
    LEOX sells the GPON with a blue or a green socket, so look at yours:

    - **blue socket** (SC-UPC): SC-APC / SC-UPC cable (green / blue)
    - **green socket** (SC-APC): SC-APC / SC-APC cable (green / green)

    A plug of the other color fits, but the light does not pass.

## STEP 1: Create a configuration network

On the UDM PRO SE:

- Create a new network named `CONF LEOX`
- Uncheck **Auto-Scale Network**
- Set **Host Address** to `192.168.100.2`
- Set **Netmask** to `29` (5 usable IPs)
- Set **DHCP Mode** to `DHCP Server`
- Set **DHCP Range** to:
  - Start: `192.168.100.2`
  - Stop: `192.168.100.6`
- Keep **Allow Internet Access** checked, if your version has it: your computer
  must also reach the Livebox from this network
- Check that the network is not paused

<figure markdown>
  [![Step 1](screenshots/network-configuration.png){: style="width:400px"}](screenshots/network-configuration.png)
</figure>

## STEP 2: Connect the GPON adapter for configuration

!!! warning
    The GPON must be plugged into a LAN port (port 11)

On the UDM PRO SE:

- Set the port profile of the GPON port to the newly created
  network: `CONF LEOX`
- Apply changes

<figure markdown>
[![Step 2](screenshots/port-emplacement.png){: style="width:400px"}](screenshots/port-emplacement.png)
</figure>

## STEP 3: Allow your computer to access the GPON configuration

!!! info inline end
    Because this network has a DHCP server, your computer will
    automatically receive an IP address in the same subnet as the GPON

To communicate with the GPON,
you need to be in the same subnet

On the UDM PRO SE:

- Set the port profile of your computer's port to `CONF LEOX`
- Apply changes

<figure markdown>
[![Step 3](screenshots/computer-vlan-gpon.png){: style="width:400px"}](screenshots/computer-vlan-gpon.png)
</figure>

## STEP 4: Upgrade the GPON to the latest version

- Go to [http://192.168.100.1/upgrade.asp](http://192.168.100.1/upgrade.asp)
- Log in with these credentials:

  - **Username:** `leox`
  - **Password:** `leolabs_7`

- [Download the firmware](firmware/V3.3.4L4rc5)
- Select the firmware file on your computer
- Click on the `Upgrade` button
- Confirm the upgrade
- Do not unplug anything for 5 minutes

!!! warning "If you have already configured the GPON"
    The upgrade only starts if the **HW version** of the GPON is `LXT-010S-H`. In
    [omci_info.asp](http://192.168.100.1/omci_info.asp), write down the current
    value, replace it with `LXT-010S-H`, upgrade, then put the first value back.

<figure markdown>
[![Step 4](screenshots/upgrade-gpon.png){: style="width:400px"}](screenshots/upgrade-gpon.png)
</figure>

!!! info inline end
    There is currently no changelog page on the Leolabs website,
    but they plan to publish one.

## STEP 5: Verify the firmware version

Once the upgrade is done, check the version:

- Go to [http://192.168.100.1/status.asp](http://192.168.100.1/status.asp)
- The firmware version should be `V3.3.4L4rc5`

<figure markdown>
[![Step 5](screenshots/check-version.png){: style="width:400px"}](screenshots/check-version.png)
</figure>

!!! tip "GO-BOX can do STEP 6 and STEP 8 for you"
    From version 0.5.0, run `GO-BOX livebox` (STEP 7) and answer `y` when it
    offers to configure the stick. It shows each change before it writes, gives
    you the settings of STEP 9 while the Internet still works, tells you when to
    move the fiber, and waits until Orange accepts the GPON.

    `GO-BOX stick` tells at any time if Orange accepts the GPON, without
    changing anything.

## STEP 6: Connect to the GPON via telnet

On the UDM PRO SE:

- Install telnet package

```bash
apt update
apt install telnet
```

- Open a telnet connection to the GPON

```bash
telnet 192.168.100.1
Trying 192.168.100.1...
Connected to 192.168.100.1.
Escape character is '^]'.
LXT-010S-H login: leox
Password: leolabs_7
#
```

You are now connected to the GPON. If the connection closes immediately, the GPON
still remembers an interrupted session, and it only accepts one: unplug it for 10
seconds, plug it back in, and wait 2 minutes.

## STEP 7: Get the required information from the Livebox

!!! warning
    Your computer must reach the Livebox (`192.168.1.1` by default) for this
    step: the Livebox still has to be connected and powered on.

I've written a small application, [GO-BOX][go-box]{target=_blank}, that reads
this information from the Livebox. It never changes anything in it.

- [Download GO-BOX][go-box-release]{target=_blank} for your computer and
  extract it
- Open a terminal in the folder that contains GO-BOX and run it:

  - Mac / Linux: `./GO-BOX livebox`
  - Windows: `.\GO-BOX.exe livebox`

- Type the password of the administration page of the Livebox (nothing appears
  while you type, this is normal)

You should get something like this:

```text
✅ Connected to Livebox 5

===== 1. Configure the GPON stick =====
Connect to the stick (telnet 192.168.100.1) and paste these lines:

flash set GPON_SN XXXXXXXXXXXX
flash set PON_VENDOR_ID SMBS

===== 2. Identify the equipment of Orange (OLT) =====
Move the fiber from the box to the stick and wait a minute.
Then run this on the stick:

omcicli mib get 131

Which OltVendorId does it display? (ALCL, HWTC... or Enter if you do not know):
```

GO-BOX now waits for the `OltVendorId`: keep this window open, you will find
the answer in STEP 8.

!!! info
    If your Livebox has another address, add it:
    `./GO-BOX --ip 192.168.1.254 livebox`

## STEP 8: Configure the GPON

- Go back to the GPON configuration (STEP 6)
- Copy/paste the `flash set` lines of the first part of STEP 7
- Move the fiber from the Livebox to the GPON and wait a minute
- Check the GPON state

```bash
> diag gpon get onu-state
# IT SHOULD RETURN O5
gpon get onu-state
ONU state: Operation State(O5)
```

!!! info
    - If you get `Operation State(O1)`, check your cable
    - If you get `Operation State(O5)`, everything is fine and you can continue

Now find the `OltVendorId`:

```bash
> omcicli mib get 131
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
OltG
XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
=================================
EntityId: 0x00
OltVendorId: ALCL
EquipId:
Version:
ToDInfo:
 Sequence number of GEM superframe: 0x0
 Timestamp: secs 0, nanosecs 0
=================================
```

If `OltVendorId` is empty although the state is `O5`, press Enter in the GO-BOX
window and paste all the lines that it gives, including the ones after "Only if
the connection does not work at the end". Then type `reboot` on the GPON, wait
90 seconds and check again. It can stay empty on a connection that works.

Here, the `OltVendorId` is `ALCL` (Alcatel). Type it in the GO-BOX window: it
gives you the last lines to paste on the GPON.

```text
Paste this on the stick:

flash set OMCC_VER 128
flash set HW_HWVER XXXXXXXXXXXX
flash set OMCI_SW_VER1 XXXXXXXXXXXXX
flash set OMCI_SW_VER2 XXXXXXXXXXXXX
flash set OMCI_TM_OPT 0
flash set OMCI_OLT_MODE 1
```

`OMCC_VER` depends on the vendor:

| OltVendorID  | OMCC_VER  |
|:-----------: |:--------: |
| ALCL         | 128       |
| HWTC         | 136       |

!!! success "GPON Configuration is done"

## STEP 9: Configure the UDM PRO SE

!!! info "Make sure you are running `UniFi Network` version 7.4.145 or later"
    The screenshots come from version 7.4.145. Version 11.1 has the same
    settings, grouped under **IPv4 Configuration** and **IPv6 Configuration**.

- Go to UDM PRO SE -> Network -> Settings -> Internet
- Select the second internet source
- Set **Port** to `Port 10 (SFP+)`, where the GPON goes in STEP 10
- Set **Advanced** to `Manual`

<figure markdown>
  [![Step 9.1](screenshots/9.1.png){: style="width:400px"}](screenshots/9.1.png)
</figure>

!!! warning "Fill in everything returned by the third part of GO-BOX"

```text
===== 3. Configure the UDM PRO SE =====
In UniFi Network, open Settings > Internet and choose the connection of the stick.
Set Advanced to Manual, then copy these values:

Name                   : LEOX GPON
VLAN ID                : 832
MAC Address Clone      : XX:XX:XX:XX:XX:XX
IPv4 Connection        : DHCP
DHCP Client Option 60  : sagem
DHCP Client Option 77  : FSVDSL_livebox.Internet.softathome.Livebox5
DHCP Client Option 90  : 00:00:00:00:00:00:00:00:00:00:00:1a:09:00:00:05:58:01:03:41:01:0D:XX:XX:XX:XX...
DHCP CoS               : 6
```

GO-BOX also displays IPv6 settings: leave them for STEP 11.

??? info "UniFi is in French? Here are the names in version 11.1"

    | GO-BOX | UniFi in French |
    | ------ | --------------- |
    | Name | Nom |
    | VLAN ID | ID de VLAN |
    | Advanced: Manual | Avancé : Manuel |
    | MAC Address Clone | Clonage d'adresse MAC |
    | IPv4 Connection | Configuration IPv4, Connexion |
    | DHCP Client Option | Options du client DHCP |
    | DHCP CoS | DHCP CoS |
    | IPv6 Connection | Configuration IPv6, Connexion |

Apply your changes.

Then open the settings of port 10 itself (UniFi Devices -> your UDM -> port 10),
and check that its speed is `Auto`.

You should get something like this for the Internet settings:

<figure markdown>
  [![Step 9.2](screenshots/9.2.png){: style="width:400px"}](screenshots/9.2.png)
</figure>

## STEP 10: Test in production

- Move the GPON from port `11` to port `10`
- Wait a bit
- You should see a public IP address in Network -> Settings -> Internet:

<figure markdown>
  [![Step 10](screenshots/10.png){: style="width:400px"}](screenshots/10.png)
</figure>

!!! success "You are now connected to the Internet without the Orange Livebox"

!!! warning
    If you get a private IP such as `172.16.152.14`, something is misconfigured.
    Check all the steps and try again.

!!! warning "Port 10 is green, but there is no IP address?"
    Set the speed of port 10 to `Auto`. With `GbE`, UniFi turns off the
    auto-negotiation: the port looks fine, but the UDM receives nothing from the
    GPON. The address should arrive in less than a minute after the change.

Once everything works, set the port profile of your computer back to its
usual network, and delete the `CONF LEOX` network.

## STEP 11 (optional): Enable IPv6

!!! info "This step requires UniFi OS 4.4 or later"
    Older versions cannot send the DHCPv6 options that Orange expects.

First make sure that the IPv4 connection of STEP 10 works. Then go back to
Network -> Settings -> Internet, select the `LEOX GPON` connection, and copy the
last values given by GO-BOX in **IPv6 Configuration**:

```text
IPv6 Connection        : DHCPv6
DHCP Client Option 1   : 00:03:00:01:XX:XX:XX:XX:XX:XX
DHCP Client Option 11  : 00000000000000000000001a0900000558010341010DXXXXXXXX...
DHCP Client Option 15  : FSVDSL_livebox.Internet.softathome.Livebox5
DHCP Client Option 16  : 0000040E0005736167656D
DHCPv6 CoS             : 6
Prefix Delegation Size : 56
```

These options have the same content as the ones of IPv4, but another format: do
not copy the IPv4 values instead.

Then give IPv6 to your devices, in Network -> Settings -> Networks -> your
network -> IPv6:

- Set **Interface Type** to `Prefix Delegation`
- Set **Prefix Delegation Interface** to the `LEOX GPON` connection
- Keep **Router Advertisement (RA)** enabled

!!! success
    Check from a computer on this network: <https://test-ipv6.com> should
    report an IPv6 address.

Thanks to [dhcpv6-mod][dhcpv6-mod]{target=_blank}, which documented these
settings.

## Troubleshooting

- **`Operation State(O1)` or no light on the stick**: the fiber is not
  received. Check that each connector has the color of its socket, on the wall
  and on the stick, and that the connectors are clean and fully inserted.
- **Stuck in `O2`, `O3` or `O4`**: the Orange network refuses the stick.
  Check the `GPON_SN`, `HW_HWVER` and `OMCI_SW_VER` values against STEP 7.
- **`O5` but no IP on the UDM**: check VLAN `832`, the cloned MAC address
  and the DHCP options (`60`, `77`, `90`) in the UDM settings.
- **DHCP option `77` starts with `2` or `+`**: remove this character, the
  value must start with `FSVDSL` in UniFi. It is the length of the text: GO-BOX
  displayed the `2` by mistake before version 0.2.0, and the guides for other
  routers often include the `+`.
- **GO-BOX displays an error**: run `./GO-BOX --debug`. It prepares a report
  without your personal data, that you can paste in an
  [issue][go-box-issue]{target=_blank}.

## Rollback

To get back to the Livebox at any time:

1. Unplug the fiber cable from the GPON stick and plug it back into the
   Livebox (or its ONT).
2. On the UDM PRO SE, switch the Internet connection back to the port
   connected to the Livebox.
3. Wait a few minutes for the Livebox to resynchronize.

[udm-pro-se]: https://eu.store.ui.com/products/dream-machine-se
[leox-gpon]: https://www.leolabs.pl/lxt-010s-h.html
[go-box]: https://github.com/Stoufiler/GO-BOX
[go-box-release]: https://github.com/Stoufiler/GO-BOX/releases/latest
[go-box-issue]: https://github.com/Stoufiler/GO-BOX/issues/new/choose
[dhcpv6-mod]: https://github.com/fgero/dhcpv6-mod
