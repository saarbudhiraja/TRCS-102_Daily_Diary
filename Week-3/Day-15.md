# Day 15: Verifying the Network Configuration

**Date:** Friday, 10 July 2026

Yesterday we put both VMs on one network. Today we checked the network configuration carefully before testing communication, and noted down all the details we will need later.

---

## 1. Why verify first?

If a lab machine has a wrong address or the wrong network, every test later will fail and it will be hard to find the reason. So the trainer said we should always check the configuration first and write it down.

---

## 2. Collecting the details

### On Kali Linux

```
ip a
ip route
```

or with ifconfig:

```
ifconfig
```

### On Metasploitable

```
ifconfig
route -n
```

(`route -n` shows the routing table and the gateway on the older system.)

### What to look for

| Detail | Where to find it | Meaning |
|---|---|---|
| **Interface name** | First word of each block (`eth0`, `eth1`) | The network card being used |
| **IP address** | `inet` line | Address of this machine |
| **Subnet mask / CIDR** | `netmask` or `/24` after the IP | Shows which addresses are on the same network |
| **Gateway** | `ip route` line starting with `default` | The router for traffic leaving the network (may not exist in host-only mode) |

### Reading the subnet mask

A mask of `255.255.255.0` (written as `/24`) means that the first three numbers of the IP are the network and the last number is the device. So `192.168.56.101` and `192.168.56.102` are on the same network.

---

## 3. Our lab notes

We made a small table of the lab details.

| Machine | Interface | IP address | Subnet mask | Network mode |
|---|---|---|---|---|
| Kali Linux | eth0 | 192.168.56.101 | 255.255.255.0 | Host-only |
| Metasploitable | eth0 | 192.168.56.102 | 255.255.255.0 | Host-only |

---

## 4. Checking for IP conflicts

An IP conflict happens when two devices have the same address, which causes connection problems. We checked that:

- Kali and Metasploitable have different addresses,
- neither of them has the same address as the Windows host.

The host's address on the host-only network can be seen in the Windows command prompt with `ipconfig`, under the VirtualBox Host-Only adapter.

```
ipconfig
```

The usual addresses on that network are the host at `.1`, and the VMs get other numbers, so conflicts are not expected when DHCP is used.

---

## 5. Quick local checks

Each machine can also test its own network card by pinging itself.

```
ping -c 2 127.0.0.1
ping -c 2 192.168.56.101
```

If these work, the network card inside that machine is fine. Testing the connection between the two machines is done in the next days.

---

## Summary

Today we verified the IP address, subnet mask, interface name and gateway of both VMs, noted them in a table, and checked that there are no IP conflicts with each other or with the host. With the lab configuration confirmed, we are ready to test the connection between the machines.

---

[Previous: Day 14](Day-14.md) | [Back to index](../README.md) | [Next: Day 16](../Week-4/Day-16.md)
