# Week 2 (29 June to 3 July 2026)

[Back to main index](../README.md)

---

## 1. Weekly Goals and Progress

### Goal for the week

Learn the more important Linux topics that are needed for security work: permissions, users and processes, installing software, the shell and the networking commands.

### Progress

| Goal | Status | Where |
|---|---|---|
| Understand file permissions and ownership and use `chmod` and `chown` | Done | [Day 6](Day-6.md) |
| Manage users and groups and control processes | Done | [Day 7](Day-7.md) |
| Install, update and remove software with the APT package manager | Done | [Day 8](Day-8.md) |
| Learn redirection, pipes and write a simple shell script | Done | [Day 9](Day-9.md) |
| Learn the Linux networking commands and the VirtualBox network modes | Done | [Day 10](Day-10.md) |

### Summary of the week

This week was about understanding how Linux controls who can do what. On Monday we learned how to read the permission string and change it with `chmod` in both the symbolic and numeric way. On Tuesday we covered users, groups and processes, including how to stop a process and run jobs in the background. Wednesday was about package management with `apt` and `dpkg`. On Thursday we learned redirection and pipes and wrote the first shell script. On Friday we learned the commands to check the network settings and the five network modes of VirtualBox, which is needed for connecting our VMs in the next unit.

### Milestone reached

The Linux fundamentals unit is almost complete, and I now understand the network modes needed to connect the lab machines.

---

## 2. New Tools Used This Week

| Tool | Used for |
|---|---|
| `chmod`, `chown`, `chgrp`, `sudo` | Changing permissions and ownership, running commands with admin rights |
| `useradd`, `passwd`, `usermod`, `groupadd`, `id` | Managing users and groups |
| `ps`, `top`, `htop`, `kill`, `jobs`, `bg`, `fg` | Viewing and controlling processes |
| `apt` and `dpkg` | Installing, updating, removing and checking software |
| `bash` / `zsh` shell, `>`, `>>`, `<`, `\|` | Redirection, pipes and shell scripts |
| `grep`, `wc`, `sort`, `uniq` | Filtering and processing command output |
| `ifconfig`, `ip`, `ping`, `netstat`, `ss` | Checking network settings, connectivity and open ports |
