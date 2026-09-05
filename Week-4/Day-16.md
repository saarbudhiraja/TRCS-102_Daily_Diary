# Day 16: Revision of the Lab Network Setup

**Date:** Monday, 13 July 2026

Today was a revision day. We went over the second unit, the lab setup, before starting the connectivity tests and Nmap.

---

## 1. Revision of Metasploitable

- Metasploitable 2 is a Linux virtual machine that is **vulnerable on purpose**, made for practicing security testing legally.
- It runs old and weak services like FTP, SSH, Telnet, Apache, MySQL and Samba.
- It must never be connected to the internet or a real network, so we keep it on a private virtual network.
- It comes as a `.vmdk` disk file that is attached to a new VirtualBox VM. There is no installer.
- It is a text-only system. The default lab login is `msfadmin` with the password `msfadmin`.
- We shut it down with `sudo shutdown -h now`, not by force.

---

## 2. Revision of the VirtualBox network modes

| Mode | Short description |
|---|---|
| NAT | Internet through the host, VMs cannot reach each other |
| NAT Network | VMs share a network and have internet |
| Bridged | VM acts like a separate device on the real network |
| Host-only | VMs and host only, no internet |
| Internal Network | VMs only, even the host cannot reach |

For the lab, both machines are attached to the same network, so they get IP addresses from the same subnet. Bridged mode is avoided for Metasploitable.

---

## 3. Revision of the configuration details

The things to check on both machines are the interface name, IP address, subnet mask and gateway.

```
ip a          # Kali
ifconfig      # Metasploitable
ip route      # Kali, shows the default gateway
```

I rechecked the lab table from Day 15.

| Machine | Interface | IP address | Subnet mask |
|---|---|---|---|
| Kali Linux | eth0 | 192.168.56.101 | 255.255.255.0 |
| Metasploitable | eth0 | 192.168.56.102 | 255.255.255.0 |

Two machines are on the same network when the network part of their addresses is the same. With a `/24` mask, that means the first three numbers.

---

## 4. Common problems and what to check

| Problem | What to check |
|---|---|
| A VM gets no IP address | The adapter is attached to the right network and DHCP is enabled for it |
| The two IPs are in different subnets | Both VMs are attached to the same network |
| The VM does not start | Virtualization is enabled in BIOS, and Hyper-V or WSL2 is not affecting it |
| No internet on Kali | Host-only has no internet, so a NAT adapter is needed for Kali |

---

## 5. Plan for the next unit

The next two days are for **connectivity testing with ping**, in both directions between Kali and Metasploitable. After that we start **network reconnaissance** with Nmap and Netcat.

---

## Summary

Today I revised Metasploitable, the VirtualBox network modes and the verification of the lab configuration. I also went through the common problems that can happen in the lab. The lab is ready for communication tests.

---

[Previous: Day 15](../Week-3/Day-15.md) | [Back to index](../README.md) | [Next: Day 17](Day-17.md)
