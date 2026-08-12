# Day 2: Installing Kali Linux on VirtualBox

**Date:** Tuesday, 23 June 2026

Yesterday we installed VirtualBox. Today we used it to build the first machine of our lab, which is Kali Linux. The trainer first explained what Kali is and why it is used, and then we set it up in VirtualBox.

---

## 1. What is Kali Linux?

Kali Linux is a Linux operating system made for security testing and ethical hacking. It is based on Debian and is maintained by Offensive Security.

The main reason people use it is that it already comes with hundreds of security tools installed, so we do not have to install each tool separately. Some of the tools we will use in this course are:

- **Nmap** for scanning networks and finding open ports,
- **Netcat** for reading and writing data over network connections,
- tools for password testing, web testing and network analysis.

Kali is free and open source. It is not an everyday operating system for normal work. It is made for testing, and it is mostly used inside a virtual machine or on a separate testing laptop.

A rule the trainer repeated: these tools are powerful, so we use them only on our own lab machines or on systems where we have written permission.

---

## 2. Getting Kali for VirtualBox

Kali can be downloaded from its official website (kali.org). There are two common ways to get it into VirtualBox:

| | Pre-built VM image | Installer ISO |
|---|---|---|
| What we download | A ready-made Kali VM for VirtualBox | A disk image of the installer |
| Setup effort | Very little, just import and start | We create the VM and run the full installation |
| Good for | Getting started fast | Learning how a Linux installation works |

As always, we download only from the official site so that we do not get a modified or infected copy.

---

## 3. Creating the Kali VM in VirtualBox

### Method A: Pre-built image

1. Download the Kali VirtualBox image from the official site and extract it if it comes as a compressed file.
2. Open VirtualBox and add or import the VM (**Machine > Add** for a `.vbox` file, or **File > Import Appliance** for an `.ova` file).
3. The VM now appears in the list on the left side.
4. Check its settings (see section 4) and start it.
5. The login for these ready-made images is given on the Kali download page. We use that username and password, and change the password later if needed.

### Method B: Installer ISO

1. In VirtualBox click **New**.
2. Give the VM a name, for example Kali Linux, and select the ISO file. VirtualBox sets the type to Linux and the version to Debian (64-bit).
3. Set RAM, CPU cores and disk size (see section 4).
4. Start the VM. It boots from the ISO and shows the Kali installer menu.
5. Choose **Graphical Install** and go through these steps:
   - language, country and keyboard layout,
   - hostname (the name of the machine),
   - domain name (can be left empty),
   - full name, username and password for the new user,
   - disk partitioning: guided, use the entire (virtual) disk,
   - software selection: the default desktop and the default set of tools,
   - install the GRUB boot loader on the virtual disk.
6. When the installation finishes, the VM restarts. We remove the ISO if asked and log in with the username and password we created.

---

## 4. VM settings explained

| Setting | What it does | Note |
|---|---|---|
| **CPU** | Number of host processor cores the VM can use | Give 2 cores if possible, but not all, so Windows stays smooth |
| **RAM** | Memory for Kali | 2 GB is the minimum that works comfortably, more helps if the laptop has it |
| **Disk** | Size of the virtual hard disk | Kali needs at least about 20 GB for the system and tools |
| **Network adapter** | How the VM connects to the network | Default is NAT. Network modes are covered in the next days |

Everything in these settings can be changed later from **Settings** in VirtualBox while the VM is turned off.

### Guest Additions

VirtualBox also has an optional package called **Guest Additions** that is installed inside the guest. It improves the screen resolution and makes things like copy and paste between Windows and the VM easier. Kali's ready-made images usually already have it.

---

## 5. Checking that Kali works

After the first boot and login, we confirmed the installation by opening the terminal and trying a few simple commands:

```
whoami
```
Shows the user we are logged in as.

```
cat /etc/os-release
```
Shows details of the operating system. The name in the output says Kali GNU/Linux.

```
uname -a
```
Shows the kernel version and the system architecture.

We also rebooted the VM once and logged in again to make sure it starts properly every time.

---

## Summary

Today we learned what Kali Linux is and why it is used for security testing. We downloaded Kali for VirtualBox, created the Kali virtual machine with its CPU, RAM, disk and network settings, completed the setup and logged in. We then checked the installation with a few terminal commands and by rebooting the VM. Kali is now ready, and tomorrow is a revision day for virtualization and the Kali setup before we move on to Linux commands.

---

[Previous: Day 1](Day-1.md) | [Back to index](../README.md) | [Next: Day 3](Day-3.md)
