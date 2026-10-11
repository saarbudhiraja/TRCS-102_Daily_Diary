# Week 5 (20 July to 24 July 2026)

[Back to main index](../README.md)

---

## 1. Weekly Goals and Progress

### Goal for the week

Find out which software and versions run on the open ports, look at the vulnerable services of Metasploitable for learning, learn Netcat, and finish the training with a revision and a final summary.

### Progress

| Goal | Status | Where |
|---|---|---|
| Detect the services and versions on the open ports with Nmap | Done | [Day 21](Day-21.md) |
| Look at the vulnerable services and learn how they can be secured | Done | [Day 22](Day-22.md) |
| Learn Netcat and practice basic connections and transfers | Done | [Day 23](Day-23.md) |
| Revise the reconnaissance unit | Done | [Day 24](Day-24.md) |
| Review the whole training and prepare the summary | Done | [Day 25](Day-25.md) |

### Summary of the week

On Monday we learned why software versions matter and used Nmap's version detection to see what is running on each open port of Metasploitable. On Tuesday we looked at some of the vulnerable services only for observation, practiced banner grabbing and discussed how each weakness can be fixed. Wednesday was for Netcat, where we practiced connecting to ports, checking a range of ports, a simple chat between the two VMs and sending a file. Thursday was a revision day for Nmap and Netcat. On Friday we reviewed the full training, put the notes together and wrote the final summary.

### Milestone reached

The full reconnaissance workflow, from checking the connection to detecting services and versions, is understood, and the training is complete.

---

## 2. New Tools Used This Week

| Tool | Used for |
|---|---|
| `nmap -sV` | Detecting service names and versions |
| `nmap -O` and `nmap -A` | Detecting the operating system and running more detailed scans |
| `telnet` | Connecting to a service to read its banner |
| **Netcat** (`nc`) | Banner grabbing, checking ports, simple chat and file transfer between the VMs |
| Redirection (`>` and `<`) with Netcat | Receiving and sending files |
