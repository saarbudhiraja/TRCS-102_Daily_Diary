# Day 8: Package Management in Linux

**Date:** Wednesday, 1 July 2026

Today we learned how software is installed, updated and removed in Linux from the terminal. In Windows we download an installer from a website and click Next. In Linux, most software comes from official online collections called repositories, and a package manager handles everything.

---

## 1. What is a package manager?

A **package** is a software bundle with the program files and the information about what other software it needs. The package manager downloads the package, installs it along with those needed things (dependencies), and keeps track of it so that it can be updated or removed cleanly.

Kali Linux is based on Debian, so it uses the **APT** package manager and `.deb` packages.

| Distribution family | Package manager |
|---|---|
| Debian, Ubuntu, Kali | `apt` |
| Fedora, Red Hat | `dnf` / `yum` |
| Arch Linux | `pacman` |

### Repositories

A repository is a server that stores packages. The list of repositories that the system uses is kept in `/etc/apt/sources.list` (and the files in `/etc/apt/sources.list.d/`). Kali has its own official repository, and using only official repositories is safer.

---

## 2. Main APT commands

Installing and removing software needs admin rights, so these commands start with `sudo`.

| Command | What it does |
|---|---|
| `sudo apt update` | Refreshes the list of available packages and versions |
| `sudo apt upgrade` | Upgrades the installed packages to the newest versions |
| `sudo apt full-upgrade` | Upgrade that can also add or remove packages if needed |
| `sudo apt install package` | Installs a package |
| `sudo apt remove package` | Removes a package but keeps its configuration files |
| `sudo apt purge package` | Removes the package and its configuration files |
| `sudo apt autoremove` | Removes packages that were installed as dependencies and are no longer needed |
| `apt search word` | Searches for packages |
| `apt show package` | Shows details of a package |

An important point is the difference between `update` and `upgrade`:

- `apt update` only refreshes the list. It does not install anything.
- `apt upgrade` actually installs the new versions.

So the usual order is update first, then upgrade.

```
sudo apt update
sudo apt upgrade
```

### Example: installing a tool

```
apt search tree
sudo apt install tree
tree
sudo apt remove tree
```

---

## 3. Checking installed packages

| Command | What it does |
|---|---|
| `apt list --installed` | Lists all installed packages |
| `apt list --installed \| grep nmap` | Checks whether a particular package is installed |
| `dpkg -l` | Lists installed packages (low level tool) |
| `dpkg -s nmap` | Shows the status and version of one package |
| `dpkg -L nmap` | Lists the files that a package installed |

### apt and dpkg

- `dpkg` works directly with `.deb` files and does not fetch anything from the internet.
- `apt` works on top of `dpkg`, downloads packages from the repositories and handles dependencies automatically.

For example, a `.deb` file downloaded manually can be installed with `sudo dpkg -i file.deb`, but if it needs other packages, `dpkg` will not get them. That is why we normally use `apt`.

---

## 4. Points to remember

- The internet connection of the VM must be working for `apt` to download anything.
- Always run `sudo apt update` before installing something, so the package list is current.
- Install software only from official repositories, because unknown sources can contain harmful programs.
- Running `apt upgrade` on a fresh Kali takes some time because many packages may need updating.

---

## Practice

```
sudo apt update
apt search htop
sudo apt install htop
htop
apt list --installed | grep htop
dpkg -s htop
```

---

## Summary

Today we learned what a package manager and a repository are and that Kali uses APT. We practiced `apt update`, `upgrade`, `install`, `remove`, `purge`, `search` and `show`, and checked installed software with `apt list` and `dpkg`. Tomorrow we will learn about shell basics, redirection and a simple shell script.

---

[Previous: Day 7](Day-7.md) | [Back to index](../README.md) | [Next: Day 9](Day-9.md)
