# Day 21: Service and Version Detection

**Date:** Monday, 20 July 2026

Yesterday's scan told us which ports are open. Today we learned how to find out exactly which software and which version is running behind each of them.

---

## 1. Why do we need the version?

Knowing that port 21 is open is not enough. It matters **which FTP software** is running and **which version**, because:

- old versions often have known security problems,
- security problems are published with a number called a **CVE** (Common Vulnerabilities and Exposures),
- to check whether a service is vulnerable, we first need its exact version.

This is the basic idea of vulnerability scanning: find the services, find their versions and compare them with the list of known problems.

---

## 2. Version detection with Nmap

The option is `-sV`.

```
nmap -sV 192.168.56.102
```

Nmap connects to each open port and sends probes. It then compares the replies with a database of known service fingerprints. A new column called **VERSION** appears in the result.

### Example of the output

```
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
```

(These are typical entries for Metasploitable 2. The full output of our scan has more lines.)

The versions shown here are very old, which is why this machine is used for practice.

---

## 3. Useful options with -sV

| Option | Meaning |
|---|---|
| `-sV` | Detect service versions |
| `-O` | Also detect the operating system (needs root) |
| `-A` | Version detection, OS detection, default scripts and traceroute together |
| `-p 21,22,80` | Limit the version scan to chosen ports, which is faster |

```
sudo nmap -sV -O 192.168.56.102
nmap -sV -p 21,22,80 192.168.56.102
nmap -sV -oN version_scan.txt 192.168.56.102
```

Version detection takes more time than a plain port scan, because it talks to every open service.

---

## 4. Looking at the result

We went through the output and noted a few points.

| Observation | Why it matters |
|---|---|
| Old software versions are running | They are likely to have publicly known weaknesses |
| Telnet is running | It sends everything, including passwords, as plain text |
| Several database services are open to the network | Databases should normally not be reachable by everyone |
| The version is sometimes shown with the OS details | Gives an attacker useful information, which is why banners are often hidden in real systems |

The trainer also said that version detection is not always perfect. Nmap sometimes guesses, and the result should be treated as strong information to verify and not as a final proof.

---

## 5. Connection with the vulnerability assessment idea

The steps we have used so far are the same steps that a vulnerability scanner automates:

1. Find live hosts.
2. Find open ports.
3. Identify services and versions.
4. Match them against a database of known vulnerabilities such as CVE records.
5. Report the findings and what to fix.

---

## Summary

Today we learned why service versions matter, used `nmap -sV` to detect the software and versions on the open ports of Metasploitable and saw other options such as `-O` and `-A`. We also learned how the version information connects to known vulnerabilities (CVE). Tomorrow we will look at some of the vulnerable services more closely.

---

[Previous: Day 20](../Week-4/Day-20.md) | [Back to index](../README.md) | [Next: Day 22](Day-22.md)
