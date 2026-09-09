# Day 20: Port Scanning Metasploitable with Nmap

**Date:** Friday, 17 July 2026

Today we did port scanning in more detail. The main work was a full scan of the Metasploitable machine and understanding what the open ports mean.

---

## 1. What is a port?

An IP address identifies a machine, and a **port** identifies a particular service on that machine. There are **65,535 ports** (1 to 65535). A program that provides a service, like a web server, listens on a port and waits for connections.

| Port | Service |
|---|---|
| 21 | FTP (file transfer) |
| 22 | SSH (secure remote login) |
| 23 | Telnet (insecure remote login) |
| 25 | SMTP (mail sending) |
| 53 | DNS |
| 80 | HTTP (web) |
| 139, 445 | SMB / Samba (file sharing) |
| 443 | HTTPS (secure web) |
| 3306 | MySQL database |
| 5432 | PostgreSQL database |

Ports 1 to 1023 are called **well-known ports** and are reserved for standard services.

---

## 2. Different ways to choose ports

| Command | What it scans |
|---|---|
| `nmap 192.168.56.102` | The 1000 most common ports (default) |
| `nmap -p 80 192.168.56.102` | Only port 80 |
| `nmap -p 21,22,80 192.168.56.102` | The listed ports |
| `nmap -p 1-1000 192.168.56.102` | A range of ports |
| `nmap -p- 192.168.56.102` | **All 65,535 ports** |

---

## 3. Full port scan

```
nmap -p- 192.168.56.102
```

This takes longer than the default scan because it checks every port. We should expect a few minutes.

### Saving the result

```
nmap -p- -oN full_scan.txt 192.168.56.102
cat full_scan.txt
```

The `-oN` option saves the output in a normal text file. This is useful for documentation and for comparing scans later.

---

## 4. Understanding the result

Metasploitable has a lot of open ports, because many old services run on it. The output has three columns:

```
PORT     STATE SERVICE
21/tcp   open  ftp
22/tcp   open  ssh
23/tcp   open  telnet
25/tcp   open  smtp
53/tcp   open  domain
80/tcp   open  http
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
3306/tcp open  mysql
5432/tcp open  postgresql
...
```

(This is an example. The actual list on our machine is longer and is saved in the output file.)

- **PORT** shows the port number and the protocol (TCP or UDP).
- **STATE** shows open, closed or filtered.
- **SERVICE** is Nmap's guess of the service from the port number alone.

An important point from the trainer: the **SERVICE** column is only a guess based on the standard port. A service can be running on a non-standard port, or a different service can be on a standard port. To find out what is really running we need **version detection**, which is the next topic.

---

## 5. Why open ports matter

Every open port is a service that accepts connections from the network. The more services are open:

- the bigger the **attack surface** of the machine is,
- the more software needs to be kept updated and configured correctly.

One of the basic steps in securing a system is to close the ports and disable the services that are not needed.

---

## Summary

Today we learned what ports are, the common port numbers and the different ways of selecting ports in Nmap. We performed a full port scan of Metasploitable with `nmap -p-`, saved the output to a file and learned to read the PORT, STATE and SERVICE columns. We also learned why open ports increase the attack surface. Tomorrow we will detect the versions of the services.

---

[Previous: Day 19](Day-19.md) | [Back to index](../README.md) | [Next: Day 21](../Week-5/Day-21.md)
