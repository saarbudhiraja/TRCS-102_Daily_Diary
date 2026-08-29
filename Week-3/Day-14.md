# Day 14: Configuring a Shared Network Between the VMs

**Date:** Thursday, 9 July 2026

Today we connected our two virtual machines so that Kali and Metasploitable can talk to each other. We did this using VirtualBox's network settings.

---

## 1. The problem with the default mode

By default both VMs use **NAT** mode. In NAT each VM is hidden behind the host, so two VMs cannot connect to each other. For our lab we need both machines on the same virtual network.

From the network modes we learned on Day 10, these can be used to put both machines together:

| Mode | Kali and Metasploitable can talk? | Internet? | Safe for Metasploitable? |
|---|---|---|---|
| NAT | No | Yes | Yes, but no connection between them |
| NAT Network | Yes | Yes | Mostly |
| Host-only | Yes | No | Yes, fully isolated from the internet |
| Internal Network | Yes | No | Yes, even the host cannot reach it |
| Bridged | Yes | Yes | No, it exposes the machine on the real network |

Bridged mode is not suitable for Metasploitable, because that would put a vulnerable machine on a real network.

---

## 2. Setting up the shared network

Both VMs must be turned off while changing the network settings.

### Option A: Host-only network

1. In VirtualBox open the **Network Manager** (from the File or Tools menu) and check that a **Host-only network** exists. If not, create one. It normally comes with a DHCP server, which gives IP addresses automatically, for example in the `192.168.56.x` range.
2. Select the Kali VM, go to **Settings > Network > Adapter 1**.
3. Set **Attached to** to **Host-only Adapter** and choose the host-only network.
4. Do exactly the same for the Metasploitable VM.

### Option B: NAT Network

1. In the Network Manager, create a **NAT Network** and enable it.
2. In **Settings > Network > Adapter 1** of both VMs, set **Attached to** to **NAT Network** and choose the same network name.

In both options, the main rule is that **both VMs must be attached to the same network**.

### If the internet is also needed in Kali

With host-only mode Kali has no internet, which is a problem if we want to install packages with `apt`. A second adapter (Adapter 2) set to NAT can be added to the Kali VM only, to give it internet. Metasploitable should not get that second adapter.

---

## 3. Starting the VMs and checking the IP addresses

Start both VMs and check the address in each.

On Kali:

```
ip a
```

On Metasploitable:

```
ifconfig
```

Both machines should now have IP addresses from the **same subnet**. For example, in a host-only network:

| Machine | Example IP |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable | 192.168.56.102 |

The first three parts of the address (`192.168.56`) are the same, so both are on the same network. Only the last part is different.

If one machine does not get an IP, the likely reasons are that the adapter is not attached to the right network or the DHCP server of the network is not enabled.

---

## 4. Basic idea of virtual network adapters

- Each VM has a virtual network card (NIC), like a real computer has a real one.
- VirtualBox connects these virtual cards to a virtual switch, which is the network we chose.
- Machines connected to the same virtual switch can communicate, like computers plugged into the same real switch.

---

## Summary

Today we learned why NAT mode cannot connect two VMs and compared the other VirtualBox network modes. We attached both Kali and Metasploitable to the same virtual network, started them and saw that both got IP addresses in the same subnet. Tomorrow we will verify the network configuration in detail.

---

[Previous: Day 13](Day-13.md) | [Back to index](../README.md) | [Next: Day 15](Day-15.md)
