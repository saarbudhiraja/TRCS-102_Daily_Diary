# Day 5: Basic Linux Commands - II

**Date:** Friday, 26 June 2026

Today we continued with Linux commands. Yesterday was about moving around and creating files. Today the trainer showed us how to read files, edit them, copy and move them, and how to find help for any command.

---

## 1. Viewing the contents of a file

### cat

Prints the whole file on the screen. Good for short files.

```
cat notes.txt
```

### less and more

For long files. They show one page at a time.

- `less file.txt` lets us scroll up and down with the arrow keys, search with `/word`, and quit with `q`.
- `more file.txt` is the older version and mostly scrolls forward only.

### head and tail

| Command | What it does |
|---|---|
| `head file.txt` | Shows the first 10 lines |
| `head -n 5 file.txt` | Shows the first 5 lines |
| `tail file.txt` | Shows the last 10 lines |
| `tail -n 3 file.txt` | Shows the last 3 lines |
| `tail -f file.txt` | Keeps showing new lines as they are added |

`tail -f` is useful for watching log files while something is running.

Example on a file that already exists on the system:

```
head -n 5 /etc/passwd
tail -n 3 /etc/passwd
```

---

## 2. Editing files

### nano

A simple editor that is easy for beginners. The shortcuts are shown at the bottom of the screen.

```
nano notes.txt
```

| Shortcut | Action |
|---|---|
| Ctrl + O, then Enter | Save the file |
| Ctrl + X | Exit nano |
| Ctrl + W | Search |
| Ctrl + K | Cut the current line |
| Ctrl + U | Paste |

### vim

A more powerful editor but it has modes, which is confusing at first.

```
vim notes.txt
```

- It opens in **normal mode**, where keys are commands and not text.
- Press `i` to go to **insert mode** and start typing.
- Press `Esc` to go back to normal mode.
- Type `:wq` and Enter to save and quit.
- Type `:q!` and Enter to quit without saving.

The trainer said that for now nano is enough, and that we should at least know how to open and exit vim, because we may meet it on other systems.

---

## 3. Copying and moving files

### cp (copy)

```
cp notes.txt backup.txt
cp notes.txt lab/
cp -r lab lab_backup
```

The `-r` option is needed to copy a folder with its contents.

### mv (move or rename)

`mv` is used for two things.

```
mv notes.txt lab/
mv notes.txt mynotes.txt
```

The first moves the file into the folder `lab`. The second renames the file, because the destination is in the same folder.

### rm (remove) again

| Command | What it does |
|---|---|
| `rm file.txt` | Deletes the file |
| `rm -i file.txt` | Asks before deleting |
| `rm -r folder` | Deletes a folder and everything inside |
| `rm -f file.txt` | Deletes without asking |

We were told to be very careful with `rm -rf`, because it deletes everything without asking and there is no way to get it back.

---

## 4. Getting help

We do not have to remember every option of every command. Linux has help built in.

### man (manual)

```
man ls
```

Opens the full manual of a command. Scroll with the arrow keys, search with `/word` and quit with `q`.

### --help

```
ls --help
cp --help
```

Prints a short summary of the command's options directly on the screen.

These two helped a lot, because new tools in Kali also have their own `--help`.

---

## Practice

```
cd ~/lab
nano notes.txt
cat notes.txt
cp notes.txt notes_backup.txt
mv notes_backup.txt day5_backup.txt
head -n 2 notes.txt
man ls
```

---

## Summary

Today we learned to read files with `cat`, `less`, `head` and `tail`, to edit them with nano and the basics of vim, to copy and move files with `cp` and `mv`, and to use `man` and `--help` when we need help with a command. Tomorrow we will learn about file permissions.

---

[Previous: Day 4](Day-4.md) | [Back to index](../README.md) | [Next: Day 6](../Week-2/Day-6.md)
