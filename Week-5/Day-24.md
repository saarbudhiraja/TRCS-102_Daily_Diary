# Day 24: Revision of Network Reconnaissance (Nmap and Netcat)

**Date:** Thursday, 23 July 2026

Today was a revision day for the reconnaissance unit. We went through Nmap and Netcat again and ran a few of the earlier scans once more for practice.

---

## 1. Revision of the reconnaissance process

The steps we followed in this unit, in order:

```
Check the connection (ping)
        |
Find live hosts (nmap -sn)
        |
Find open ports (nmap, nmap -p-)
        |
Find services and versions (nmap -sV)
        |
Look at banners and services (nc, telnet)
        |
Write down the findings
```

---

## 2. Nmap revision

### Options

| Option | Meaning |
|---|---|
| `-sn` | Find live hosts only |
| `-sS` / `-sT` | SYN scan (root) / TCP connect scan |
| `-p`, `-p-` | Choose ports, all ports |
| `-sV` | Detect service versions |
| `-O` | Detect the operating system |
| `-A` | Aggressive scan with many checks |
| `-Pn` | Do not check if the host is up first |
| `-oN file` | Save the output to a file |

### Port states

- **open**: a service is listening,
- **closed**: reachable but nothing is listening,
- **filtered**: blocked by a firewall or filter so Nmap cannot tell.

### Commands practiced again

```
nmap -sn 192.168.56.0/24
nmap 192.168.56.102
nmap -p- 192.168.56.102
nmap -sV 192.168.56.102
```

The main thing I understood again is the difference between the **SERVICE** column (a guess from the port number) and the **VERSION** column (found by talking to the service).

---

## 3. Netcat and banner grabbing revision

| Use | Command |
|---|---|
| Connect to a port and read the banner | `nc 192.168.56.102 21` |
| Check a range of ports | `nc -zv 192.168.56.102 20-25` |
| Wait for a connection | `nc -lvnp 4444` |
| Connect to a listener | `nc 192.168.56.101 4444` |
| Receive a file | `nc -lvnp 5555 > received.txt` |
| Send a file | `nc 192.168.56.101 5555 < notes.txt` |

---

## 4. Important points that I revised

- Scan only systems that I own or have permission for. In this course that is only the lab.
- Open ports increase the attack surface, and each service needs updates and proper configuration.
- Old versions of software are the most common reason a service is vulnerable, and version detection helps to find them.
- Telnet and FTP are not encrypted, and SSH and SFTP are the safer choices.
- Good notes and saved scan outputs are an important part of the work.

---

## 5. Looking ahead

Tomorrow is the last day of the training. We will review the whole training, put the notes together and prepare the summary.

---

## Summary

Today I revised the whole reconnaissance unit. I went through the steps of the process, the Nmap options and port states, and the Netcat commands, and ran the host discovery, port scan and version scan again. Tomorrow we will do the final review.

---

[Previous: Day 23](Day-23.md) | [Back to index](../README.md) | [Next: Day 25](Day-25.md)
