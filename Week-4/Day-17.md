# Day 17: Testing Connectivity - Ping from Kali to Metasploitable

**Date:** Tuesday, 14 July 2026

Today we tested whether our two VMs can communicate, starting with Kali pinging Metasploitable.

---

## 1. What is ping?

`ping` is a tool to check whether another machine is reachable over the network. It sends a small message and waits for the reply, and measures how long it takes.

It uses a protocol called **ICMP (Internet Control Message Protocol)**:

- Our machine sends an **ICMP echo request**.
- The other machine replies with an **ICMP echo reply**.
- If the reply comes back, the machine is reachable.

```
Kali (192.168.56.101)  --- echo request --->  Metasploitable (192.168.56.102)
Kali (192.168.56.101)  <--- echo reply ----   Metasploitable (192.168.56.102)
```

---

## 2. Running the test

On the Kali VM, we ping the IP address of Metasploitable.

```
ping -c 4 192.168.56.102
```

The option `-c 4` sends 4 packets and then stops. Without it, ping keeps going until we press `Ctrl + C`.

### Example of the output

```
PING 192.168.56.102 (192.168.56.102) 56(84) bytes of data.
64 bytes from 192.168.56.102: icmp_seq=1 ttl=64 time=0.5 ms
64 bytes from 192.168.56.102: icmp_seq=2 ttl=64 time=0.4 ms
64 bytes from 192.168.56.102: icmp_seq=3 ttl=64 time=0.4 ms
64 bytes from 192.168.56.102: icmp_seq=4 ttl=64 time=0.4 ms

--- 192.168.56.102 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3050ms
```

---

## 3. Reading the output

| Part | Meaning |
|---|---|
| `64 bytes from ...` | A reply was received from that address |
| `icmp_seq` | The number of the packet, which increases with each packet |
| `ttl` | Time to live, the number of hops the packet can still make. A value of 64 is common for Linux systems |
| `time` | Round trip time in milliseconds. Very small values are normal inside a virtual network |
| `packets transmitted, received` | How many were sent and how many replies came back |
| `% packet loss` | Percentage of packets that got no reply |

**0% packet loss** means the connection is working properly.

---

## 4. If the ping fails

If we get `Destination Host Unreachable` or **100% packet loss**, we check these things:

1. The correct IP address of Metasploitable is used.
2. Both VMs are running.
3. Both VMs are attached to the same virtual network.
4. Both IP addresses are in the same subnet.
5. No firewall is blocking ICMP on either machine.

---

## 5. Result

The ping from Kali to Metasploitable was successful, which means that Kali can reach the target machine on the virtual network.

---

## Summary

Today we learned how ping works using ICMP echo requests and replies, ran `ping -c 4` from Kali to Metasploitable and learned to read the output (TTL, time, packet loss). The result showed that the network between the VMs works from Kali's side. Tomorrow we will test the other direction.

---

[Previous: Day 16](Day-16.md) | [Back to index](../README.md) | [Next: Day 18](Day-18.md)
