# Day 12: Introduction to Metasploitable

**Date:** Tuesday, 7 July 2026

Today we started the second part of our lab. Kali Linux is the machine we test from, and now we need a machine to test on. The trainer introduced Metasploitable for this.

---

## 1. Why do we need a target machine?

To practice scanning and security testing we need a machine to scan. We can never use someone else's computer, the college network or a website without permission, because that is illegal. So we create our own target inside VirtualBox, where it is safe and legal to scan it.

---

## 2. What is Metasploitable?

Metasploitable is a Linux virtual machine that is **vulnerable on purpose**. It is made by Rapid7 (the company behind the Metasploit framework) for people to practice penetration testing and security tools in a legal way.

It has many old and misconfigured services running, so there is a lot for a scanner to find. The version we use is **Metasploitable 2**, which is based on an old version of Ubuntu Linux.

### Services that run on it

| Type | Examples |
|---|---|
| File transfer | FTP |
| Remote login | SSH, Telnet |
| Mail | SMTP |
| Web | Apache web server with practice web applications |
| Databases | MySQL, PostgreSQL |
| File sharing | Samba |
| Others | DNS, remote services, VNC and more |

Many of these services are old versions with known weaknesses. That is the whole point of the machine.

---

## 3. Safety rules for Metasploitable

The trainer stressed this point a lot.

- Metasploitable is **very insecure by design**. It must never be connected to the internet or to a real network where other people are.
- That is why we will put it on a private virtual network with Kali only (we will set up the network in the coming days).
- We will use it only for learning, only inside the lab.

---

## 4. Getting Metasploitable

Metasploitable 2 is downloaded as a compressed file. When extracted, it contains a **virtual disk file** (`.vmdk`) and some other files. A `.vmdk` file is a virtual hard disk format that VirtualBox can use directly.

Steps we followed:

1. Download Metasploitable 2 from its official source (the Rapid7 download page).
2. Extract the downloaded zip file into a folder.
3. Note the location of the `.vmdk` file because VirtualBox will need it.

---

## 5. Creating the Metasploitable VM in VirtualBox

Unlike Kali, Metasploitable does not come with an installer. It is already an installed system in a disk file, so we create an empty VM and attach this disk to it.

1. Click **New** in VirtualBox.
2. Give the name `Metasploitable` and set the type to Linux and the version to Ubuntu (32-bit), since Metasploitable 2 is a 32-bit system.
3. Set a small amount of RAM, because it is an old and light system (512 MB to 1 GB is enough).
4. On the hard disk step, choose **Use an existing virtual hard disk file** and select the `.vmdk` file from the extracted folder.
5. Finish the wizard.

The VM now appears in the list. We do not start it yet, because the network setting needs to be decided first.

---

## Summary

Today we learned why a practice target is needed, what Metasploitable is and why it is vulnerable on purpose, and the safety rules for using it. We downloaded the Metasploitable 2 disk file and created a new VM in VirtualBox with that disk attached. Tomorrow we will boot it and log in.

---

[Previous: Day 11](Day-11.md) | [Back to index](../README.md) | [Next: Day 13](Day-13.md)
