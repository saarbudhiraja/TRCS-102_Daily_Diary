# Day 9: Shell Basics and Redirection

**Date:** Thursday, 2 July 2026

Today we learned about the shell, about how the input and output of commands can be redirected and connected, and we wrote our first small shell script.

---

## 1. What is the shell?

The shell is the program that reads the commands we type and passes them to the operating system. The terminal is just the window. The shell is what understands the commands.

Common shells are **bash** and **zsh**. Newer Kali versions use **zsh** as the default shell, while many tutorials use bash. For what we are doing, the basic commands work the same.

```
echo $SHELL
```

This shows which shell we are using.

---

## 2. Standard streams

Every command in Linux works with three streams.

| Stream | Number | Meaning | Default |
|---|---|---|---|
| stdin | 0 | Input to the command | Keyboard |
| stdout | 1 | Normal output | Screen |
| stderr | 2 | Error messages | Screen |

Redirection means changing where the input comes from or where the output goes.

---

## 3. Redirection operators

| Operator | What it does |
|---|---|
| `>` | Sends output to a file (overwrites the file) |
| `>>` | Sends output to a file (adds to the end) |
| `<` | Takes input from a file |
| `2>` | Sends error messages to a file |
| `&>` | Sends both output and errors to a file |

Examples:

```
ls > files.txt
echo "Day 9 notes" > notes.txt
echo "Second line" >> notes.txt
cat notes.txt
```

The first `echo` creates the file with one line. The second uses `>>` to add a line without deleting the first one. If we had used `>` again, the old content would be gone.

```
ls /folder_that_does_not_exist 2> errors.txt
cat errors.txt
```

The error message goes into the file and not on the screen.

```
sort < names.txt
```

Here `sort` takes its input from the file.

---

## 4. Pipes

A pipe `|` takes the output of one command and gives it as input to the next command. This lets us join small commands to do bigger jobs.

```
ls -l | grep ".txt"
cat /etc/passwd | wc -l
ps aux | grep firefox
```

| Command | Use |
|---|---|
| `grep word` | Shows only the lines that contain the word |
| `wc -l` | Counts the lines |
| `sort` | Sorts the lines |
| `uniq` | Removes repeated lines that are next to each other |
| `head` and `tail` | Show the first or last lines |

Example of chaining more than two commands:

```
cat names.txt | sort | uniq
```

---

## 5. Our first shell script

A shell script is a file with a list of commands that run one after another. It saves us from typing the same commands again and again.

### Writing the script

```
nano hello.sh
```

```
#!/bin/bash
echo "Enter your name:"
read name
echo "Hello $name, welcome to the Kali lab"
```

- `#!/bin/bash` on the first line says which program should run the script. It is called the shebang.
- `echo` prints text.
- `read name` takes input from the keyboard and stores it in a variable called `name`.
- `$name` uses the value of the variable.

### Running the script

A new file does not have permission to run, so we first give it execute permission (as we learned on Day 6).

```
chmod +x hello.sh
./hello.sh
```

The `./` means run the file from the current folder.

### Small example with a loop

```
#!/bin/bash
for i in 1 2 3
do
    echo "Number $i"
done
```

---

## Practice

```
echo "line one" > test.txt
echo "line two" >> test.txt
cat test.txt
ls -l | grep test
cat test.txt | wc -l
nano hello.sh
chmod +x hello.sh
./hello.sh
```

---

## Summary

Today we learned what the shell is and about the three standard streams. We practiced redirection with `>`, `>>`, `<` and `2>`, joined commands using pipes with `grep`, `wc` and `sort`, and wrote and ran a simple shell script after giving it execute permission. Tomorrow we will learn the networking commands of Linux.

---

[Previous: Day 8](Day-8.md) | [Back to index](../README.md) | [Next: Day 10](Day-10.md)
