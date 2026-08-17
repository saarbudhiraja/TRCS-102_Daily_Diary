# Day 7: Users, Groups and Process Management

**Date:** Tuesday, 30 June 2026

Today had two parts. In the first part we learned how Linux manages users and groups, and in the second part how to see and control the programs (processes) that are running.

---

## Part 1: Users and Groups

### Why users and groups?

Linux is a multi-user system. Each person has their own account, and each account has its own files and permissions. A **group** is a collection of users who share the same permissions, so we can give access to a whole group at once instead of to every user.

### Where the information is stored

| File | Contains |
|---|---|
| `/etc/passwd` | List of all users on the system |
| `/etc/group` | List of all groups and their members |
| `/etc/shadow` | Encrypted (hashed) passwords. Only root can read it |

```
cat /etc/passwd
```

Each line of `/etc/passwd` looks like this:

```
kali:x:1000:1000:Kali:/home/kali:/usr/bin/zsh
```

The parts are separated by `:` and are the username, the password marker (`x`, the real hash is in shadow), the user ID, the group ID, a description, the home folder and the default shell.

### Commands

| Command | What it does |
|---|---|
| `id` | Shows our user ID and groups |
| `groups` | Shows the groups of the current user |
| `sudo useradd -m testuser` | Creates a new user with a home folder |
| `sudo passwd testuser` | Sets or changes the password of a user |
| `sudo usermod -aG sudo testuser` | Adds the user to the `sudo` group |
| `sudo groupadd labgroup` | Creates a new group |
| `sudo userdel -r testuser` | Deletes the user and the home folder |

Important point about `usermod -aG`: the `-a` means append. Without it, the user is removed from all the other groups and put only in the new one.

---

## Part 2: Process Management

### What is a process?

A process is a program that is running. Every process gets a number called the **PID (process ID)**. Linux can run many processes at the same time.

### Viewing processes

| Command | What it does |
|---|---|
| `ps` | Shows the processes of the current terminal |
| `ps aux` | Shows all processes of all users with details |
| `top` | Live view of processes, CPU and memory use (quit with `q`) |
| `htop` | A friendlier version of top with colours and easy scrolling |

```
ps aux | head -5
```

In the `ps aux` output, the important columns are `USER`, `PID`, `%CPU`, `%MEM` and `COMMAND`.

`htop` may need to be installed first, which we will see in the package management class.

### Stopping a process

```
kill 1234
kill -9 1234
killall firefox-esr
```

- `kill PID` asks the process to stop politely.
- `kill -9 PID` forces it to stop immediately. We use it only if the normal kill does not work.
- `killall name` stops all processes with that name.

We find the PID from `ps` or `top`.

### Foreground and background processes

A **foreground** process keeps the terminal busy until it finishes. A **background** process runs while we continue to use the terminal.

| Action | How |
|---|---|
| Start a command in the background | Add `&` at the end, like `sleep 100 &` |
| Pause the foreground process | Press `Ctrl + Z` |
| Stop the foreground process | Press `Ctrl + C` |
| List background jobs | `jobs` |
| Send a job to the background | `bg %1` |
| Bring a job to the foreground | `fg %1` |

Example:

```
sleep 100 &
jobs
fg %1
```

Then press `Ctrl + C` to stop it.

---

## Practice

```
id
groups
ps aux | head -5
sleep 200 &
jobs
ps
kill %1
jobs
```

---

## Summary

Today we learned that Linux keeps user and group details in `/etc/passwd` and `/etc/group`, and used `useradd`, `passwd`, `usermod` and `groupadd` to manage them. In the second part we learned about processes and PIDs and used `ps`, `top`, `kill`, `jobs`, `bg` and `fg` to view and control them. Tomorrow we will learn how to install software with the package manager.

---

[Previous: Day 6](Day-6.md) | [Back to index](../README.md) | [Next: Day 8](Day-8.md)
