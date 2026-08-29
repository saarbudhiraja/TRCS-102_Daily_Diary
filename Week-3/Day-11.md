# Day 11: Linux Terminal - Review and Practice

**Date:** Monday, 6 July 2026

Today we reviewed all the Linux commands from the last week and practiced using them together. This was the last day of the Linux fundamentals unit.

---

## 1. Quick review of the commands

### Files and folders (Day 4 and 5)

| Command | Use |
|---|---|
| `pwd`, `ls -lah`, `cd` | See where we are, list files, move around |
| `touch`, `mkdir -p` | Create files and folders |
| `cat`, `less`, `head`, `tail` | Read files |
| `nano` | Edit files |
| `cp -r`, `mv`, `rm -r` | Copy, move or rename, delete |
| `man`, `--help` | Get help for a command |

### Permissions (Day 6)

| Command | Use |
|---|---|
| `ls -l` | Read the permission string `rwxr-xr-x` |
| `chmod 755 file` / `chmod u+x file` | Change permissions |
| `chown`, `chgrp` | Change owner and group |
| `sudo` | Run one command with root rights |

Numbers for chmod: read = 4, write = 2, execute = 1.

### Users and processes (Day 7)

| Command | Use |
|---|---|
| `id`, `groups` | Our user and groups |
| `useradd`, `passwd`, `usermod -aG`, `groupadd` | Manage users and groups |
| `ps aux`, `top`, `htop` | See processes |
| `kill PID`, `kill -9 PID` | Stop a process |
| `&`, `jobs`, `bg`, `fg` | Background and foreground jobs |

### Packages (Day 8)

| Command | Use |
|---|---|
| `sudo apt update` | Refresh the package list |
| `sudo apt upgrade` | Install new versions |
| `sudo apt install` / `remove` / `purge` | Add or remove software |
| `dpkg -l`, `dpkg -s` | Check installed packages |

### Shell and networking (Day 9 and 10)

| Command | Use |
|---|---|
| `>`, `>>`, `<`, `2>` | Redirect input and output |
| `\|` | Send the output of one command into another |
| `ifconfig`, `ip a`, `ip route` | Network settings |
| `ping -c 4 ip` | Test connectivity |
| `ss -tuln`, `netstat -tuln` | Listening ports |

---

## 2. Practice exercises

The trainer gave us a few tasks that use many commands together.

### Task 1: Folder and file handling

Make a folder structure, create some files in it, and copy and rename one of them.

```
cd ~
mkdir -p practice/docs practice/backup
cd practice/docs
touch report.txt notes.txt
cp report.txt ../backup/report_old.txt
mv notes.txt summary.txt
ls -l . ../backup
```

### Task 2: Writing to files and reading them

```
echo "Linux practice" > docs_list.txt
ls /etc >> docs_list.txt
head -n 5 docs_list.txt
wc -l docs_list.txt
```

### Task 3: Permissions

Make a script that only the owner can run.

```
touch run.sh
chmod 700 run.sh
ls -l run.sh
```

### Task 4: Searching in output with a pipe

```
cat /etc/passwd | grep kali
ls -l /etc | grep conf | wc -l
```

### Task 5: Process control

```
sleep 300 &
jobs
ps aux | grep sleep
kill %1
```

### Task 6: Network check

```
ip a
ping -c 3 127.0.0.1
ss -tuln
```

---

## 3. Points that were discussed again

- Linux is case sensitive, so file names must be typed exactly.
- `rm -r` and `rm -rf` cannot be undone.
- Use `man` or `--help` before guessing the options of a command.
- Use `sudo` only when needed, instead of working as root all the time.
- Pipes and redirection make small commands much more powerful, and we will use them with the security tools too.

---

## Summary

Today we revised the commands for files, permissions, users, processes, packages, redirection and networking, and practiced them through small tasks. The first phase of the training, setup and Linux fundamentals, is complete. From tomorrow we start building the practice target for our lab, Metasploitable.

---

[Previous: Day 10](../Week-2/Day-10.md) | [Back to index](../README.md) | [Next: Day 12](Day-12.md)
