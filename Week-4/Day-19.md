# Day 19: Introduction to Nmap

**Date:** Thursday, 16 July 2026

Today we started network reconnaissance, which means collecting information about a target. The first tool was Nmap.

---

## 1. What is reconnaissance?

Before testing a system's security, we need to know what is on it. Reconnaissance (also called information gathering) answers questions like:

- Which machines are alive on the network?
- Which ports are open on them?
- What services are running on those ports?

---

## 2. What is Nmap?

**Nmap (Network Mapper)** is a free, open source tool for network discovery and security scanning. It is already installed in Kali Linux. It is used by network administrators and security professionals to:

- find the hosts that are up on a network (host discovery),
- find open ports on a host (port scanning),
- find which service and version is running on a port (service detection),
- guess the operating system of a host (OS detection).

### Legal and ethical use

Scanning can look like the first step of an attack to the target's security systems. So we scan **only our own lab machines or systems with written permission**. Scanning a system without permission can be a crime.

---

## 3. Basic syntax

```
nmap [options] target
```

The target can be:

| Target | Example |
|---|---|
| A single IP address | `192.168.56.102` |
| A hostname | `scanme.nmap.org` (the Nmap project allows scans on it) |
| A range | `192.168.56.100-110` |
| A whole network | `192.168.56.0/24` |

### Common options

| Option | Meaning |
|---|---|
| `-sn` | Ping scan only, finds live hosts without scanning ports |
| `-sS` | SYN scan (needs root, so `sudo`), the default scan for root users |
| `-sT` | TCP connect scan, the default for normal users |
| `-p` | Choose ports, like `-p 80` or `-p 1-1000` or `-p-` for all |
| `-sV` | Detect service versions |
| `-O` | Detect the operating system |
| `-A` | Aggressive scan, which turns on version detection, OS detection and more |
| `-Pn` | Skip host discovery and treat the host as up |
| `-oN file` | Save the output to a file |

---

## 4. Our first scans

### Host discovery

```
nmap -sn 192.168.56.0/24
```

This checks all addresses in our lab network and lists the ones that respond. It should show Kali, the Metasploitable VM and the host.

### Basic scan of the target

```
nmap 192.168.56.102
```

### Example of the output

```
Starting Nmap 7.x ( https://nmap.org )
Nmap scan report for 192.168.56.102
Host is up (0.0004s latency).
Not shown: 977 closed tcp ports
PORT   STATE SERVICE
21/tcp open  ftp
22/tcp open  ssh
23/tcp open  telnet
...
```

By default Nmap scans the **1000 most common ports**.

---

## 5. Port states

Nmap reports one of these states for each port.

| State | Meaning |
|---|---|
| **open** | A service is listening and accepting connections |
| **closed** | The port is reachable but no service is listening |
| **filtered** | Nmap cannot tell, because a firewall or filter is blocking the probes |

Open ports are the interesting ones for security, because each open port is a way into the system.

---

## Summary

Today we learned what reconnaissance is and what Nmap does, along with the rules for scanning only authorized targets. We learned the basic syntax and the main options, ran a host discovery scan and a basic scan on the Metasploitable VM and learned the open, closed and filtered port states. Tomorrow we will scan all ports of Metasploitable.

---

[Previous: Day 18](Day-18.md) | [Back to index](../README.md) | [Next: Day 20](Day-20.md)
