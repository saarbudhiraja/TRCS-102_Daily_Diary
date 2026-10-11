# Week 3 (6 July to 10 July 2026)

[Back to main index](../README.md)

---

## 1. Weekly Goals and Progress

### Goal for the week

Finish the Linux fundamentals with a review, then build the second machine of the lab, Metasploitable, and connect it with Kali on the same virtual network.

### Progress

| Goal | Status | Where |
|---|---|---|
| Review and practice all the Linux commands of the first phase | Done | [Day 11](Day-11.md) |
| Understand what Metasploitable is and create its VM | Done | [Day 12](Day-12.md) |
| Boot Metasploitable, log in and find its IP address | Done | [Day 13](Day-13.md) |
| Put Kali and Metasploitable on the same virtual network | Done | [Day 14](Day-14.md) |
| Verify the network configuration of both machines | Done | [Day 15](Day-15.md) |

### Summary of the week

On Monday we revised the Linux commands and solved small practice tasks that combined them. From Tuesday we worked on the practice target. We learned why a vulnerable machine is needed, how it must be kept away from real networks, and created the VM from the Metasploitable disk file. After booting it and logging in, we changed the network settings so that both machines could communicate, and by Friday we had checked the IP addresses, subnet details and interface names of both VMs and noted them down.

### Milestone reached

The two-machine lab (Kali Linux and Metasploitable) is set up on one virtual network with verified addresses.

---

## 2. New Tools Used This Week

| Tool | Used for |
|---|---|
| **Metasploitable 2** | The deliberately vulnerable practice target machine |
| **VirtualBox Network Manager** | Creating and choosing the virtual network that connects the VMs |
| `ifconfig` and `ip a` | Finding IP addresses and interface names on both VMs |
| `ip route` and `route -n` | Checking the routing table and gateway |
| `ipconfig` (Windows) | Checking the host's address on the virtual network |
| `ping` | Basic check of the machine's own network card |
