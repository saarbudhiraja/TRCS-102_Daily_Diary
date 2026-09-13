# Day 23: Basic Netcat Practice

**Date:** Wednesday, 22 July 2026

Today's tool was Netcat. We used it a little yesterday for banner grabbing, and today we learned it properly.

---

## 1. What is Netcat?

**Netcat** (command `nc`) is a simple networking tool that can read and write data across network connections using TCP or UDP. It is often called the "Swiss army knife" of networking, because it can do many small jobs:

- connect to a port on another machine,
- listen on a port and wait for a connection,
- check which ports are open,
- grab banners,
- transfer data and files between two machines,
- be used for basic troubleshooting.

---

## 2. Main options

| Option | Meaning |
|---|---|
| `-l` | Listen mode, wait for an incoming connection |
| `-p` | Port number to use |
| `-v` | Verbose, show more details |
| `-n` | Use numeric IP addresses only, no DNS lookup |
| `-z` | Zero I/O mode, only checks if the port is open and sends no data |
| `-u` | Use UDP instead of TCP |

---

## 3. Practice with Netcat

In all of these, Kali is `192.168.56.101` and Metasploitable is `192.168.56.102`.

### 3.1 Connecting to a port (client)

```
nc 192.168.56.102 21
```

This connects to port 21 of Metasploitable and prints the banner of the FTP service.

### 3.2 Checking ports

```
nc -zv 192.168.56.102 20-25
```

This checks the ports 20 to 25 and tells which of them are open. It is a simple port scanner, but Nmap is much more powerful for this.

### 3.3 A simple chat between two machines

This shows how a client and a server work.

**On Kali (server, listening):**

```
nc -lvnp 4444
```

**On Metasploitable (client, connecting):**

```
nc 192.168.56.101 4444
```

Once connected, whatever we type on one machine appears on the other one. We stop it with `Ctrl + C`.

Here Kali waits and Metasploitable connects to it. The same idea works the other way round.

### 3.4 Sending a file

**On Kali (receiver):**

```
nc -lvnp 5555 > received.txt
```

**On Metasploitable (sender):**

```
nc 192.168.56.101 5555 < notes.txt
```

The file `notes.txt` is sent over the network and saved as `received.txt` on Kali. This uses the redirection operators from Day 9.

Netcat sends data as plain text and does not encrypt anything. Netcat versions also behave a little differently, so after the transfer ends the listener may need to be stopped manually with `Ctrl + C`.

---

## 4. Netcat in security work

- Admins use it to test whether a service is reachable and to troubleshoot.
- Testers use it for banner grabbing and quick connection tests.
- Because it is so flexible, it can also be misused. That is why some security software flags it, and why we use it only inside our lab.

---

## 5. Comparison with Nmap

| | Nmap | Netcat |
|---|---|---|
| Main use | Scanning networks and many ports, detecting services | Connecting, listening and moving data on one port |
| Detail of results | Very detailed | Basic |
| Typical use | Reconnaissance | Testing connections, banners, simple transfers |

---

## Summary

Today we learned what Netcat is and its main options, and practiced connecting to a port, checking a range of ports, a simple chat between Kali and Metasploitable and sending a file. We also compared Netcat with Nmap. Tomorrow is a revision day for reconnaissance.

---

[Previous: Day 22](Day-22.md) | [Back to index](../README.md) | [Next: Day 24](Day-24.md)
