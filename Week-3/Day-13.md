# Day 13: Installing and Booting Metasploitable

**Date:** Wednesday, 8 July 2026

Yesterday we created the Metasploitable VM. Today we completed its setup, started it for the first time and logged in.

---

## 1. Final VM settings

Before starting, we checked the settings of the Metasploitable VM.

| Setting | What we checked |
|---|---|
| System | Memory is small (it is a light system) and the boot order has the hard disk |
| Storage | The Metasploitable `.vmdk` disk is attached |
| Network | An adapter is enabled (we will change the mode on Day 14) |

---

## 2. First boot

1. Select the VM and click **Start**.
2. The VM shows the boot messages and a GRUB menu for a moment, and then it boots automatically.
3. After a minute it shows a **login prompt**. There is no desktop. Metasploitable 2 is a **text-only** system, so everything is done from the terminal.

### Mouse and keyboard capture

When we click inside the VM window, the VM can capture the mouse and keyboard. To get them back to Windows, we press the **Host key**, which is the **Right Ctrl** key by default.

---

## 3. Logging in

Metasploitable has a default account that is public knowledge.

```
login: msfadmin
password: msfadmin
```

These weak default credentials are fine only because this machine is an isolated practice lab. On a real system, default passwords like these are a serious security problem, and they should always be changed.

After logging in we get a normal Linux prompt, like `msfadmin@metasploitable:~$`.

---

## 4. Basic checks inside Metasploitable

Since it is also Linux, the commands we learned last week work here as well.

```
whoami
pwd
ls
uname -a
ifconfig
```

- `whoami` shows `msfadmin`.
- `uname -a` shows an old Linux kernel, which tells us how outdated the system is.
- `ifconfig` shows the network interface (usually `eth0`) and its IP address.

### Finding the IP address

```
ifconfig eth0
```

The `inet addr` line shows the IP address of the machine. We need to note it down, because Kali will use it to reach this machine.

With the default NAT mode the address is the same kind that every NAT VM gets, such as `10.0.2.15`. This is not useful for connecting two machines to each other, which is why we change the network mode tomorrow.

---

## 5. Shutting down properly

A VM should be shut down properly, as with a real computer.

```
sudo shutdown -h now
```

The password for `sudo` is the same `msfadmin`. Switching a VM off by force can corrupt its disk.

---

## Summary

Today we checked the settings of the Metasploitable VM, booted it for the first time and logged in with the default lab account. We learned that it is a text-only system, used basic commands inside it and found its IP address with `ifconfig`. Tomorrow we will connect it and Kali to the same virtual network.

---

[Previous: Day 12](Day-12.md) | [Back to index](../README.md) | [Next: Day 14](Day-14.md)
