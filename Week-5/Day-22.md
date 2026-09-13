# Day 22: Exploring Vulnerable Services

**Date:** Tuesday, 21 July 2026

Today we looked at some of the vulnerable services of Metasploitable more closely. This was only for **observation and learning**. We did not exploit anything.

---

## 1. Why are these services vulnerable?

The trainer explained the most common reasons why services are insecure.

| Reason | Example |
|---|---|
| **Outdated software** | Old versions with publicly known bugs |
| **Unencrypted communication** | Telnet and FTP send passwords as plain text |
| **Default or weak passwords** | `msfadmin` for `msfadmin` |
| **Unnecessary services** | Services running that nobody needs |
| **Wrong configuration** | Services open to everyone when they should be restricted |

---

## 2. Banner grabbing

When we connect to a service, it often sends a short text about itself, called a **banner**. It usually has the name and sometimes the version of the software. Reading it is called **banner grabbing**.

### With telnet

```
telnet 192.168.56.102 21
```

The FTP service answers with a banner line such as `220 (vsFTPd 2.3.4)`. We then close the connection (with `Ctrl + ]` and then `quit`).

### With netcat

```
nc 192.168.56.102 21
```

This does the same thing. We see the banner and close it with `Ctrl + C`.

Banner grabbing gives the same kind of information as `nmap -sV` but done by hand, so we also understand what Nmap is doing.

---

## 3. A closer look at a few services

### FTP (port 21)

- FTP is used for transferring files, but it is **not encrypted**. Usernames, passwords and files can be read by anyone who can see the network traffic.
- The version found on Metasploitable, vsftpd 2.3.4, is a very good example for why version detection matters, because that exact version is known to have been distributed with a hidden backdoor (CVE-2011-2523). This is the reason for checking versions against CVE lists. We only noted this for learning and did not try anything on it.

### Telnet (port 23)

- Telnet gives remote terminal access, but everything, including the login password, goes over the network in clear text.
- It is replaced in real systems by **SSH**, which encrypts all the traffic.

### SSH (port 22)

- SSH is the secure replacement for Telnet, but an old version can still have weaknesses, and weak passwords make it easy to guess.

### Web server (port 80)

- Metasploitable has a web server with practice web applications. Old web server versions and badly written web applications are a big source of problems in real life.

### Database services (ports 3306 and 5432)

- Databases hold important data and should not normally be reachable by everyone on the network. Weak or empty passwords on a database are a serious risk.

---

## 4. How to protect a system (hardening)

The trainer ended with the defender's side. For every problem above there is a simple fix.

| Problem | Fix |
|---|---|
| Outdated software | Update regularly (`apt update` and `apt upgrade`) |
| Unneeded services | Disable them and close the ports |
| Telnet or FTP | Replace with SSH or SFTP |
| Weak or default passwords | Use strong, unique passwords and change the defaults |
| Services open to everyone | Use a firewall and allow only what is needed |
| Too much information in banners | Hide or reduce the version information where possible |

This is what a vulnerability scanner report finally recommends, so understanding it is useful for our project work.

---

## Rule that was repeated

All of this is done only on our own lab machines. Trying these on a real system without written permission is illegal, even if only to see what happens.

---

## Summary

Today we learned the common reasons why services are vulnerable, practiced banner grabbing with telnet and netcat and looked at the risks of FTP, Telnet, SSH, web and database services on Metasploitable. We also covered how a system can be hardened. We only observed and did not exploit anything. Tomorrow we will practice with Netcat.

---

[Previous: Day 21](Day-21.md) | [Back to index](../README.md) | [Next: Day 23](Day-23.md)
