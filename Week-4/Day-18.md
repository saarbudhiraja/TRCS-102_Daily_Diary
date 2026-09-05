# Day 18: Testing Connectivity - Ping from Metasploitable to Kali

**Date:** Wednesday, 15 July 2026

Yesterday Kali could reach Metasploitable. Today we tested the opposite direction, from Metasploitable to Kali, to make sure the connection works both ways.

---

## 1. Why test both directions?

A ping that works in one direction does not always mean it works in the other. Some network settings or firewalls can block traffic in only one direction. For example, in NAT mode a VM can reach the outside but outside machines cannot start a connection to it.

Testing both ways gives a **bidirectional** check and confirms that the two machines are really on the same network.

---

## 2. Running the test

We log in to Metasploitable (`msfadmin`) and ping the IP address of Kali.

```
ping 192.168.56.101
```

The ping on this older system keeps running until we stop it with `Ctrl + C`, so we let it send a few packets and then pressed the keys.

Another way is to limit the packets:

```
ping -c 4 192.168.56.101
```

### Example of the output

```
PING 192.168.56.101 (192.168.56.101) 56(84) bytes of data.
64 bytes from 192.168.56.101: icmp_seq=1 ttl=64 time=0.6 ms
64 bytes from 192.168.56.101: icmp_seq=2 ttl=64 time=0.4 ms
64 bytes from 192.168.56.101: icmp_seq=3 ttl=64 time=0.5 ms

--- 192.168.56.101 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

We looked at the same things as yesterday: replies received, TTL, time and packet loss.

---

## 3. Result

The ping from Metasploitable to Kali also worked with no packet loss. Together with yesterday's test, this confirms that:

- both VMs are on the same virtual network,
- the IP addresses are correct,
- ICMP traffic can pass in both directions,
- the network is ready for scanning exercises.

---

## 4. Documenting the results

The trainer told us to note down the tests properly, because documentation is an important habit in security work. Our notes for the two tests:

| Test | From | To | Command | Result |
|---|---|---|---|---|
| 1 | Kali | Metasploitable | `ping -c 4 192.168.56.102` | Success, 0% loss |
| 2 | Metasploitable | Kali | `ping -c 4 192.168.56.101` | Success, 0% loss |

---

## 5. A note about ping

Ping only tells us that a machine responds to ICMP. Some machines or firewalls are set not to reply to ping even though they are running. So if a ping fails it does not always mean that the machine is down. This is important later with Nmap, which has options to scan machines that do not reply to ping.

---

## Summary

Today we pinged Kali from Metasploitable, confirmed that the connection works in both directions and documented the results of both tests. We also learned that ping alone cannot prove that a machine is down, because ICMP can be blocked. The lab network is ready, and tomorrow we start with Nmap.

---

[Previous: Day 17](Day-17.md) | [Back to index](../README.md) | [Next: Day 19](Day-19.md)
