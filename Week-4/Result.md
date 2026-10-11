# Week 4 (13 July to 17 July 2026)

[Back to main index](../README.md)

---

## 1. Weekly Goals and Progress

### Goal for the week

Confirm that the lab network works in both directions, and start the reconnaissance unit by learning the Nmap scanner and scanning the Metasploitable machine.

### Progress

| Goal | Status | Where |
|---|---|---|
| Revise the Metasploitable setup, network modes and lab configuration | Done | [Day 16](Day-16.md) |
| Test connectivity from Kali to Metasploitable | Done | [Day 17](Day-17.md) |
| Test connectivity from Metasploitable to Kali and document the results | Done | [Day 18](Day-18.md) |
| Learn what Nmap is and run host discovery and a basic scan | Done | [Day 19](Day-19.md) |
| Perform a full port scan and learn to read the results | Done | [Day 20](Day-20.md) |

### Summary of the week

Monday was a revision day for the lab setup. On Tuesday and Wednesday we used `ping` to test the connection from Kali to Metasploitable and then the other way round, and wrote the results in a small table. From Thursday we started reconnaissance. We learned what Nmap does, its main options and the port states open, closed and filtered, and ran the first scans on the lab network. On Friday we scanned all 65,535 ports of Metasploitable, saved the output in a file and learned what the open ports mean for the security of a system.

### Milestone reached

The lab network is tested in both directions, and the first port scans of the target machine are done.

---

## 2. New Tools Used This Week

| Tool | Used for |
|---|---|
| `ping` (with `-c`) | Testing connectivity and reading the packet loss and time values |
| **Nmap** | Scanning the target machine |
| `nmap -sn` | Finding live hosts on the lab network |
| `nmap -p` and `nmap -p-` | Scanning chosen ports and all ports |
| `nmap -oN` | Saving the scan result to a text file |
