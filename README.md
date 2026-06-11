<p align="center">
  <img width="500" height="500" src="https://github.com/user-attachments/assets/8c42cbdc-f317-4d2b-a72e-6097a781e043" />
</p>

A Docker image that transforms your host into a Bouygues Telecom BBox, allowing you to bypass the BBox router and use your own hardware with Bouygues fiber (FTTH) in France.

## What it does

- Creates a VLAN 100 interface on the WAN interface
- Applies CoS 6 priority to DHCP traffic (required for stable IP assignment)
- Sends DHCP Option 60 `BYGTELIAD` and optionally Option 125 (device fingerprint)
- Optionally clones the BBox MAC address
- Obtains an IPv4 address and IPv6 prefix delegation (/60)
- Sets up NAT and forwarding between LAN and WAN

## Hardware compatibility

A kernel bug was previously affecting nftables `netdev egress` hooks on VLAN interfaces with certain network drivers, causing the DHCP wildcard address to shift from `0.0.0.0` to `0.0.255.255`, which Bouygues rejects.

**Previously affected drivers:**
- **VirtIO** — Virtual NICs on Proxmox, QEMU, KVM, etc.
- **bcmgenet** — Raspberry Pi 4 and 5 built-in Ethernet

This issue is now **fully resolved** through an eBPF TC egress program that intercepts outgoing DHCP packets and corrects the corrupted source address before transmission. This fix has been thoroughly tested across all environments and is now the **official, stable solution** included in the image.

You can now run this image reliably on:
- ✅ Virtualized environments (Proxmox, QEMU, KVM with VirtIO)
- ✅ Raspberry Pi 4 and 5
- ✅ Bare metal with any network driver
- ✅ Intel E1000/E1000e NICs
- ✅ Any other supported Linux environment with Docker

## Limitations

- **TV not supported** — Bouygues TV requires IGMP Proxy configuration which is not handled by this container
- **VoIP not supported** — Bouygues does not provide SIP credentials to third-party equipment

## Requirements

- A Linux host with Docker installed
- Two network interfaces (LAN and WAN connected to the ONT)
- The MAC address of your BBox (recommended)
- `--privileged` mode and `--network host`

## Usage

> ⚠️ **WARNING:** Before starting, please ensure that the **IP Full-Stack** option is enabled in your customer portal. If it is not, your connection will use **MAP-T** or **CGNAT**, which will prevent this standard DHCP configuration from working properly.

```bash
docker run -d \
  --name bbox \
  --privileged \
  --network host \
  -e BBOX_MAC=xx:xx:xx:xx:xx:xx \
  -e LAN_INTERFACE=eth0 \
  -e WAN_INTERFACE=eth1 \
  -e LAN_SUBNET=192.168.1.0/24 \
  thehecateii/docker-bbox:latest
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BBOX_MAC` | *(empty)* | WAN MAC address of your BBox (label on the back) |
| `LAN_INTERFACE` | `eth0` | LAN-side network interface |
| `WAN_INTERFACE` | `eth1` | WAN-side network interface (connected to the ONT) |
| `LAN_SUBNET` | `192.168.1.0/24` | LAN subnet for NAT masquerading |
| `MTU` | `1500` | MTU for the VLAN interface |
| `BBOX_DEVICE_ID` | *(empty)* | Option 125 sub-option 1 (e.g. `001BBF`) |
| `BBOX_SERIAL` | *(empty)* | Option 125 sub-option 2 (e.g. `124235801379499`) |
| `BBOX_HW_VERSION` | *(empty)* | Option 125 sub-option 3 (e.g. `5330b-r1`) |

`BBOX_DEVICE_ID`, `BBOX_SERIAL` and `BBOX_HW_VERSION` are all required together to include Option 125. If any is missing, Option 125 is omitted. These values can be found by capturing the BBox DHCP traffic before replacing it.

## Build

```bash
docker build -t bbox .
```

## Acknowledgments

- [lafibre.info](https://lafibre.info/) community for their documentation on replacing the BBox
- [Raraph84/docker-livebox](https://github.com/Raraph84/docker-livebox) — original project this is based on
- [Raraph84/dhclient-orange-patched](https://github.com/Raraph84/dhclient-orange-patched) — patched dhclient fixing CoS tagging at socket level
