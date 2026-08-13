# Day 4: Basic Linux Commands - I

**Date:** Thursday, 25 June 2026

From today we started the Linux fundamentals unit. Almost every tool in Kali is used from the terminal, so the trainer said we must be comfortable with the command line first. Today was about moving around the file system and creating and deleting files and folders.

---

## 1. The Linux terminal

The terminal is a text window where we type commands to the operating system. The part before the cursor is called the **prompt** and shows the username, the machine name and the current folder.

A command is usually written like this:

```
command -options arguments
```

- **command** is what we want to do,
- **options** (also called flags) change how it works, like `-l` or `-a`,
- **arguments** are what the command works on, like a file or folder name.

Linux is **case sensitive**, so `Notes.txt` and `notes.txt` are two different files.

---

## 2. Navigation commands

### pwd (print working directory)

Shows the folder we are currently in.

```
pwd
/home/kali
```

### ls (list)

Lists the files and folders in the current folder.

| Command | What it does |
|---|---|
| `ls` | Simple list of names |
| `ls -l` | Long list with permissions, owner, size and date |
| `ls -a` | Shows hidden files too (names starting with a dot) |
| `ls -h` | With `-l`, shows sizes as KB, MB (human readable) |
| `ls -lah` | All of the above together |

```
ls -l
-rw-r--r-- 1 kali kali    0 Jun 25 10:15 notes.txt
drwxr-xr-x 2 kali kali 4096 Jun 25 10:12 lab
```

The first letter shows the type: `-` is a normal file and `d` is a directory.

### cd (change directory)

| Command | What it does |
|---|---|
| `cd lab` | Go into the folder named lab |
| `cd ..` | Go one folder up |
| `cd ~` or just `cd` | Go to the home folder |
| `cd /` | Go to the root of the file system |
| `cd -` | Go back to the previous folder |

We can give an **absolute path** (starts from `/`, like `/home/kali/lab`) or a **relative path** (starts from where we are, like `lab/files`).

---

## 3. Creating files and folders

### touch

Creates an empty file, or updates the time of an existing file.

```
touch notes.txt
touch a.txt b.txt c.txt
```

### mkdir

Creates a folder.

```
mkdir lab
mkdir -p lab/week1/day4
```

The `-p` option creates all the folders in the path in one go.

---

## 4. Deleting files and folders

| Command | What it does |
|---|---|
| `rm file.txt` | Deletes a file |
| `rmdir foldername` | Deletes an empty folder only |
| `rm -r foldername` | Deletes a folder with everything inside it |

The trainer gave a warning here. Linux has **no recycle bin** in the terminal. Once `rm` deletes something, it is gone. So we must be careful, especially with `rm -r`.

---

## 5. Linux file system structure

Everything in Linux starts from one top folder called **root** and written as `/`. The important folders under it are:

| Folder | What is stored there |
|---|---|
| `/home` | Personal folders of users, like `/home/kali` |
| `/root` | Home folder of the root (admin) user |
| `/bin` and `/usr/bin` | Common programs and commands, like `ls` and `cp` |
| `/sbin` | Programs for system administration |
| `/etc` | Configuration files of the system |
| `/var` | Data that keeps changing, like logs |
| `/tmp` | Temporary files |
| `/usr` | Installed programs and their files |
| `/dev` | Files that represent devices |
| `/opt` | Extra software installed separately |

Unlike Windows, there are no drive letters like C: and D:. Everything is under `/`.

---

## Practice

```
cd ~
mkdir -p lab/day4
cd lab/day4
touch one.txt two.txt
ls -l
cd ..
pwd
```

---

## Summary

Today we learned how to move around the Linux file system using `pwd`, `ls` and `cd`, how to create files and folders with `touch` and `mkdir`, and how to delete them with `rm` and `rmdir`. We also learned the main folders in the Linux file system. Tomorrow we will continue with more file commands.

---

[Previous: Day 3](Day-3.md) | [Back to index](../README.md) | [Next: Day 5](Day-5.md)
