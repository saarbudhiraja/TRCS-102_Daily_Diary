# Day 1: Virtualization and VirtualBox Installation

**Date:** Monday, 22 June 2026

Today was the first day of the Cyber Security training. We did not start with any hacking tools. The trainer first explained how we will set up our own practice lab on our laptops, and for that we learned about virtualization and installed VirtualBox.

---

## 1. What is Virtualization?

Virtualization means running one or more "virtual" computers inside a real computer. Each virtual computer has its own operating system, its own storage and its own network, but it uses the hardware of the real machine.

- The real computer is called the **host**. In our case it is the Windows laptop.
- The virtual computer is called the **guest** or **virtual machine (VM)**.
- One host can run many VMs at the same time, for example Windows, Kali Linux and Ubuntu together.

### Where is it used?

The trainer gave a few examples so we could see it is not only for students:

- **Cloud services** like AWS and Azure. When a company rents a server there, it usually gets a virtual machine.
- **Software testing.** Developers check how their app runs on different operating systems without buying different computers.
- **Data centers.** A few strong servers run many virtual servers, which saves cost and electricity.
- **Cyber security practice.** This is the one we need.

---

## 2. Why we use virtual machines in cyber security

In this course we will scan machines and use security tools, and some of the machines we use will be vulnerable on purpose. We should not run such tests carelessly on our main laptop or on any real network, because some tools can affect systems if they are used wrongly, and testing someone else's system without permission is illegal.

A virtual machine solves this because:

- It is **isolated**. A VM is kept separate from the main Windows system, which reduces the risk of problems reaching our files. The isolation is not perfect, though, so the network and sharing settings should be set carefully.
- It is **disposable**. If a VM gets damaged we can delete it and make a new one.
- We can keep **many operating systems** on one laptop.
- No extra hardware is needed.

Our lab will have two VMs inside VirtualBox: **Kali Linux** (from where we will run the tools) and **Metasploitable** (a machine that is vulnerable on purpose, which we will practice on).

```
         Windows laptop (host)
  +--------------------------------------+
  |             VirtualBox               |
  |                                      |
  |   +------------+    +--------------+ |
  |   | Kali Linux |<-->|Metasploitable| |
  |   | (our tools)|    |  (target)    | |
  |   +------------+    +--------------+ |
  +--------------------------------------+
```

The trainer also made one rule clear: we only test machines that we own or have permission to test. In this course that means only our own lab VMs.

---

## 3. Important terms

| Term | Meaning |
|---|---|
| Host | The real computer where the VMs run |
| Guest | The operating system running inside a VM |
| Virtual machine | A software computer that works like a real one |
| Hypervisor | The software that creates VMs and shares the host's CPU, RAM and disk between them |
| Virtual disk | One big file on the host that works as the hard disk of the VM |

### Hypervisor and its types

The hypervisor sits between the hardware and the virtual machines. It decides how much CPU and memory each VM gets and keeps the VMs separate from each other.

There are two types:

1. **Type 1 (bare metal):** runs directly on the hardware, without a normal operating system below it. Used in data centers. Examples: VMware ESXi, Hyper-V Server.
2. **Type 2 (hosted):** runs like a normal program on top of an operating system. Examples: **VirtualBox**, VMware Workstation.

VirtualBox is Type 2, which is why we can install it on Windows like any other software.

```
+------------------------------------------+
|             Virtual Machines             |
|  +----------------+  +----------------+  |
|  |      VM 1      |  |      VM 2      |  |
|  |    Guest OS    |  |    Guest OS    |  |
|  +----------------+  +----------------+  |
+------------------------------------------+
|         VirtualBox (Hypervisor)          |
+------------------------------------------+
|            Windows (Host OS)             |
+------------------------------------------+
|    Physical Hardware: CPU, RAM, Disk     |
+------------------------------------------+
```

---

## 4. VirtualBox

VirtualBox is a free and open source virtualization software from Oracle. It runs on Windows, Linux and macOS. We are using it because:

- it is free,
- it works on Windows,
- it supports Kali Linux and Metasploitable,
- it has good virtual network options, which we will need to connect our two machines.

### Things to check before installing

- The processor should be 64 bit and support virtualization (Intel VT-x or AMD-V).
- Virtualization should be turned on in BIOS. On Windows we can check this in **Task Manager > Performance > CPU**, where it shows "Virtualization: Enabled".
- The laptop should have enough RAM and free disk space, since every VM takes both. The trainer said 8 GB RAM or more is comfortable.

---

## 5. Installing VirtualBox on Windows

1. Download the Windows installer from the official VirtualBox website (virtualbox.org). We should always download from the official site so we do not get a fake or infected file.
2. Double click the installer and click **Next**.
3. Keep the default features and the default install location.
4. A warning comes that the network will be disconnected for a moment. This is normal because VirtualBox installs its own virtual network adapters. Click **Yes**.
5. If it asks to install the Microsoft Visual C++ runtime, allow it.
6. Click **Install**, allow the Windows permission prompt, and then click **Finish**.

After this, VirtualBox opens as **Oracle VirtualBox Manager**, which is the main window where we create and manage all VMs.

One thing to remember: Hyper-V and WSL2 use Microsoft's own virtualization support. Depending on the Windows setup and the VirtualBox version, they can affect the speed of VMs or stop them from starting, so this is worth checking if there are problems.

---

## 6. VirtualBox interface and creating a VM

The trainer showed us the main window:

- the **list of VMs** on the left side,
- the **details of the selected VM** on the right side,
- the **New** and **Settings** buttons on the top, used to create a VM and to change its configuration,
- **Snapshots**, which save the state of a VM so we can go back to it later.

When we create a new VM it asks for:

1. **Name and operating system:** the name of the VM and the type and version of the OS.
2. **Hardware:** how much RAM and how many CPU cores the VM can use.
3. **Virtual hard disk:** how big the disk of the VM will be.

### Giving resources to a VM

- **CPU:** give only some of the cores so that Windows keeps working smoothly.
- **RAM:** do not give so much that the host runs out of memory.
- **Disk:** choose a size big enough for the OS and tools. The disk is stored as a file on the laptop.

The virtual disk can be **dynamically allocated** (the file grows only as the VM uses space) or **fixed size** (the full space is taken at the start). Dynamic saves space on the laptop.

---

## Summary

Today we learned what virtualization is, what a hypervisor does and why virtual machines are the safe way to practice cyber security. We also learned the difference between Type 1 and Type 2 hypervisors, installed VirtualBox on Windows and looked at how a VM is created and how CPU, RAM and disk are given to it. Tomorrow we will install Kali Linux in VirtualBox.

---

[Back to index](../README.md) | [Next: Day 2](Day-2.md)
