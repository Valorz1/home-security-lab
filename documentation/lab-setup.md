# Lab Setup

![Network topology](../diagrams/network-topology.png)

## Host

- Windows 11, Oracle VirtualBox 7.2.20
- Host-only network `192.168.56.0/24`, host adapter `192.168.56.1`
- VirtualBox DHCP server `192.168.56.100`, leases `.101` to `.254`

## Virtual machines

| | UbuntuServer | Metasploitable2 |
|---|---|---|
| Role | Server to be hardened | Intentionally vulnerable target |
| OS | Ubuntu Server 26.04.1 LTS, kernel 7.0.0-48 | Metasploitable 2 (32-bit) |
| CPU / RAM | 2 / 2048 MB | 1 / 512 MB |
| Adapter 1 | NAT (updates, temporary) | Host-only |
| Adapter 2 | Host-only | none |
| Lab IP | `192.168.56.102` | `192.168.56.101` |
| Remote access | OpenSSH, user `labadamin` | Console |

Shared clipboard and drag-and-drop are disabled on both VMs.

## Build steps

1. Download the Ubuntu Server ISO and verify its SHA-256 against the publisher's `SHA256SUMS`.
   `ubuntu-26.04.1-live-server-amd64.iso`: `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927`
2. Download and extract Metasploitable 2 (`metasploitable-linux-2.0.0.zip`).
3. Enable the DHCP server on the VirtualBox host-only network.
4. Create UbuntuServer with NAT on adapter 1 and host-only on adapter 2, and install OpenSSH.
5. Create Metasploitable2 from the existing `Metasploitable.vmdk` with a single host-only adapter, set **before first boot**.

## Isolation verification

Run from inside Metasploitable2 ([screenshot](../evidence/lab-setup/metasploitable-isolation.png)):

| Test | Result |
|---|---|
| Routing table | Only `192.168.56.0/24`, no default gateway |
| Ping `8.8.8.8` (internet) | Network is unreachable |
| Ping home router | Network is unreachable |
| Ping UbuntuServer | 3/3 replies (positive control) |

UbuntuServer can reach the internet through NAT, as intended ([baseline output](../evidence/lab-setup/ubuntu-baseline.txt)).

## Limitations

- Metasploitable2 shares the host-only network with the Windows host, so it is isolated from the internet and home network but **not** from the host. Keep it powered off when not in use.
- UbuntuServer is on both networks and has internet access. Do not enable routing or forwarding on it, and do not run anything from Metasploitable2 on it.
- Never change Metasploitable2's adapter to NAT or Bridged.
