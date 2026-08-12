# Day 3: Revision of Virtualization and Kali Linux Setup

**Date:** Wednesday, 24 June 2026

Today was a revision day. No new topic was started. We went back over what was covered on the first two days, checked that our lab setup is working, and got ready for the Linux commands unit that starts tomorrow.

---

## 1. Revision of virtualization concepts

These are the points I went over again from Day 1.

- Virtualization means running virtual computers inside a real one. The real computer is the **host** (my Windows laptop) and the virtual computers are **guests** or **VMs**.
- The **hypervisor** is the software that creates the VMs and shares the CPU, RAM and disk of the host between them.
- **Type 1** hypervisors run directly on the hardware (used in data centers). **Type 2** hypervisors run on top of an operating system. VirtualBox is Type 2.
- The disk of a VM is a single file on the host, called the virtual disk.
- We use VMs for cyber security practice because they are isolated from the main system, can be deleted and recreated easily, and let us keep several operating systems on one laptop.
- We only scan and test machines that we own or have permission to test. In this course that means only our own lab VMs.

---

## 2. Revision of the VirtualBox setup

### Installation steps in short

1. Download the installer from the official VirtualBox website.
2. Run it with the default options and allow the temporary network disconnection.
3. Allow the Visual C++ runtime if it asks.
4. Open **Oracle VirtualBox Manager**.

### Creating a VM in short

A new VM needs a name and OS type, the amount of RAM and number of CPU cores, and a virtual hard disk. These can be changed later from **Settings** when the VM is turned off.

### Things to remember

| Point | Reason |
|---|---|
| Virtualization must be enabled in BIOS | Without it, the VM may not start properly |
| Do not give all the RAM and CPU to the VM | Windows also needs them, otherwise the whole laptop slows down |
| Hyper-V or WSL2 can affect VirtualBox | They use Microsoft's virtualization support, so VM speed or startup can be affected depending on the setup |
| Download software only from official sites | Avoids fake or infected files |
| Keep enough free disk space on the host | The virtual disk is stored as a file on it |

---

## 3. Revision of Kali Linux

- Kali Linux is a Debian based Linux system made for security testing, with hundreds of tools already installed, such as Nmap and Netcat.
- It can be set up either from a ready-made VirtualBox image or by installing from the ISO file. Either way, the end result is a Kali VM that we log into with our username and password.
- It is meant for testing, not for normal daily use, and its tools are used only on our own lab.

### Recheck of the Kali VM

I started the Kali VM again and checked the following:

- the VM boots properly and reaches the login screen,
- the login works with my username and password,
- the settings (CPU, RAM, disk and network adapter) are what I set earlier,
- the terminal opens and basic commands work.

```
whoami
cat /etc/os-release
```

---

## 4. Plan for the next unit

From tomorrow we start the **Linux fundamentals** unit inside Kali. The topics we will cover are:

- basic commands for moving around and handling files and folders,
- viewing and editing files,
- file permissions and ownership,
- users, groups and processes,
- package management,
- shell basics and redirection,
- networking commands in the terminal.

These commands are needed because almost all the security tools in Kali are used from the terminal.

---

## Summary

Today I revised virtualization, hypervisors and the VirtualBox setup from Day 1, and the Kali Linux installation from Day 2. I started the Kali VM again to confirm that the lab environment is ready. With the setup unit finished, we move on to Linux commands tomorrow.

---

[Previous: Day 2](Day-2.md) | [Back to index](../README.md) | [Next: Day 4](Day-4.md)
