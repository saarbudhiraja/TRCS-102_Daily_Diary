# Day 10: Linux Networking Commands

**Date:** Friday, 3 July 2026

Today we learned the basic networking commands in Linux and then how VirtualBox connects virtual machines to a network. This is needed for the next unit, where Kali and Metasploitable have to talk to each other.

---

## 1. Basic networking terms

| Term | Meaning |
|---|---|
| **IP address** | The address of a machine on a network, like `192.168.1.10` |
| **Subnet mask** | Tells which part of the IP address is the network and which part is the device |
| **Gateway** | The device (usually a router) that connects our network to other networks |
| **Interface** | A network connection of the machine, like `eth0` |
| **Port** | A number that identifies a service on a machine, like 80 for web |
| **Packet** | A small piece of data sent over the network |

---

## 2. Checking the network configuration

### ifconfig

Shows the network interfaces and their IP addresses.

```
ifconfig
```

In the output, `eth0` is the network card of the VM. The `inet` line shows the IP address and the netmask. `lo` is the loopback interface (`127.0.0.1`), which is the machine talking to itself.

If the command is not found, it comes from the `net-tools` package, which can be installed with `sudo apt install net-tools`.

### ip

The newer replacement for ifconfig.

```
ip a
ip route
```

- `ip a` (short for `ip address`) lists the interfaces with their IP addresses.
- `ip route` shows the routing table, including the default gateway.

### hostname

```
hostname
hostname -I
```

The first shows the machine name and the second shows its IP address.

---

## 3. Testing connectivity with ping

`ping` sends small packets to another machine and waits for a reply. It tells us whether the other machine is reachable and how long the trip takes.

```
ping 127.0.0.1
ping -c 4 192.168.1.10
```

On Linux, `ping` keeps running until we press `Ctrl + C`. The option `-c 4` stops after 4 packets.

In the result we look at:

- **packets transmitted and received** to see if any were lost,
- **packet loss** percentage,
- **time** in milliseconds, which is the round trip time.

If all packets get replies, the connection is working. If there is 100 percent loss, either the machine is not reachable, or something (like a firewall or wrong network setting) is blocking the packets.

---

## 4. Checking open ports and connections

### netstat

```
netstat -tuln
```

### ss

The newer replacement for netstat.

```
ss -tuln
```

The options mean:

| Option | Meaning |
|---|---|
| `-t` | TCP connections |
| `-u` | UDP connections |
| `-l` | Only the ports that are listening |
| `-n` | Show numbers instead of names |

This shows which ports are open on our own machine and which services are waiting for connections.

---

## 5. Network modes in VirtualBox

Each VM in VirtualBox has virtual network adapters, and the mode chosen for the adapter decides how the VM can communicate.

| Mode | What it does |
|---|---|
| **NAT** | The VM gets internet access through the host. It is hidden behind the host, so the host and other VMs cannot start a connection to it. This is the default. |
| **NAT Network** | Like NAT, but all VMs on the same NAT network can talk to each other and also reach the internet. |
| **Bridged** | The VM connects directly to the real network like a separate device and gets its own IP from the router. |
| **Host-only** | The VM can talk only to the host and to other host-only VMs. No internet access. |
| **Internal Network** | The VMs on the same internal network can talk only to each other. Even the host cannot reach them. |

A VM with the default NAT mode usually gets an address like `10.0.2.15`.

For our lab, the two VMs must be able to reach each other, so a mode where they share one network will be needed. We will set this up when we install Metasploitable.

---

## Practice

```
ifconfig
ip a
ip route
hostname -I
ping -c 4 127.0.0.1
ping -c 4 8.8.8.8
ss -tuln
```

---

## Summary

Today we learned the basic networking terms and the commands `ifconfig`, `ip`, `hostname`, `ping`, `netstat` and `ss` to check the network settings, test connectivity and see open ports. We also learned the five network modes in VirtualBox: NAT, NAT Network, Bridged, Host-only and Internal Network. Tomorrow we will review and practice all the Linux commands of the first phase.

---

[Previous: Day 9](Day-9.md) | [Back to index](../README.md) | [Next: Day 11](../Week-3/Day-11.md)
