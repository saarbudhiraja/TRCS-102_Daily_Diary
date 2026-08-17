# Day 6: File Permissions and Ownership

**Date:** Monday, 29 June 2026

Today's topic was file permissions. In Linux every file and folder has an owner and a set of rules about who can read it, change it or run it. The trainer said this is very important in security, because a wrongly set permission can let anyone read or change a sensitive file.

---

## 1. Reading permissions

When we run `ls -l`, each line starts with 10 characters.

```
-rwxr-xr-- 1 kali kali 120 Jun 29 11:20 script.sh
```

Let us break up `-rwxr-xr--`:

| Position | Characters | Meaning |
|---|---|---|
| 1 | `-` | Type of item (`-` file, `d` directory) |
| 2 to 4 | `rwx` | Permissions of the **owner (user)** |
| 5 to 7 | `r-x` | Permissions of the **group** |
| 8 to 10 | `r--` | Permissions of **others** (everyone else) |

The letters mean:

| Letter | Permission | On a file | On a folder |
|---|---|---|---|
| `r` | Read | View the contents | List what is inside |
| `w` | Write | Change the file | Create or delete files inside |
| `x` | Execute | Run it as a program or script | Enter it with `cd` |
| `-` | None | Not allowed | Not allowed |

After the permissions, the next two names are the **owner** and the **group** of the file (here `kali` and `kali`).

---

## 2. Changing permissions with chmod

`chmod` (change mode) sets the permissions. There are two ways to write it.

### Symbolic method

We write who, then `+` (add), `-` (remove) or `=` (set exactly), then the permission.

| Who | Meaning |
|---|---|
| `u` | User (owner) |
| `g` | Group |
| `o` | Others |
| `a` | All |

```
chmod u+x script.sh
chmod g-w notes.txt
chmod o=r notes.txt
chmod a+r notes.txt
```

### Numeric (octal) method

Each permission has a number value.

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

We add the values for each of the three groups (owner, group, others).

- `rwx` = 4 + 2 + 1 = **7**
- `rw-` = 4 + 2 = **6**
- `r-x` = 4 + 1 = **5**
- `r--` = **4**

| Command | Result | Meaning |
|---|---|---|
| `chmod 755 script.sh` | `rwxr-xr-x` | Owner can do everything, others can read and run |
| `chmod 644 notes.txt` | `rw-r--r--` | Owner can read and write, others can only read |
| `chmod 600 secret.txt` | `rw-------` | Only the owner can read and write |
| `chmod 777 file` | `rwxrwxrwx` | Everyone can do everything (unsafe) |

The trainer told us to avoid `777`, because it gives full access to everybody.

---

## 3. Changing the owner and group

### chown

```
sudo chown root notes.txt
sudo chown kali:kali notes.txt
```

The second form changes both owner and group (`owner:group`).

### chgrp

```
sudo chgrp users notes.txt
```

Normal users cannot give their files to someone else, so these commands need `sudo`.

---

## 4. Root and sudo

- **root** is the superuser of Linux. It can do anything on the system, including deleting important files.
- Working as root all the time is dangerous, because one wrong command can damage the whole system.
- **sudo** lets a normal user run one command with root rights, after entering their password.

```
whoami
sudo whoami
```

The first shows our username. The second shows `root`, because that one command was run with admin rights.

If a command gives `Permission denied`, it usually means we do not have the needed permission for that file, and we should check it with `ls -l` first.

---

## Practice

```
cd ~/lab
touch test.sh
ls -l test.sh
chmod u+x test.sh
ls -l test.sh
chmod 600 test.sh
ls -l test.sh
```

---

## Summary

Today we learned how to read the permission string of a file, what read, write and execute mean for files and folders, and how to change permissions with `chmod` using both the symbolic and the numeric method. We also learned `chown` and `chgrp` for ownership and the difference between root and `sudo`. Tomorrow we will learn about users, groups and processes.

---

[Previous: Day 5](../Week-1/Day-5.md) | [Back to index](../README.md) | [Next: Day 7](Day-7.md)
