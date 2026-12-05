![file:///home/yohanan/Pictures/Screenshots/Screenshot%20From%202026-12-06%2000-06-11.png
](https://github.com/yehualaa/Tryhackme-writeups/blob/main/Screenshot%20From%202026-12-06%2000-06-11.png?raw=true)

# TryHackMe: Linux Fundamentals (Part 1) — Write-Up

Welcome to my walkthrough of the **Linux Fundamentals (Part 1)** room on TryHackMe! If you are just getting started with Linux or cybersecurity, this room is a great place to get comfortable using the command line without touching a mouse.

Below is a simple breakdown of each task, the commands used, and how to find the answers.

---

## Task 1: Introduction

Linux powers everything from web servers and phones to smart cars and critical infrastructure. Even though it can look intimidating at first, learning a few core commands makes navigating it fast and easy.

* **Action:** Click the green **Start Machine** (or **Start Lab Machine**) button at the top of the room to spin up your interactive Ubuntu machine, then click **Completed**.

---

## Task 2: Talking to Linux

In cybersecurity, you will spend most of your time working inside a terminal rather than using a graphical interface. Two of the very first commands to know are `whoami` and `echo`.

* **`whoami`** — Checks which user account you are currently logged in as. This is super useful because your user determines what files and commands you have permission to access.
* **`echo`** — Prints whatever text you give it straight back to the terminal. (If your text has spaces, wrap it in quotes like `echo "Hello World"`).

### Answers
1. **What command would we use to find out who we are on the system?**
   ```bash
   whoami
   ```
2. **What command would we use to output some text?**
   ```bash
   echo
   ```

---

## Task 3: Finding Your Way Around

Navigating folders in the terminal relies on four essential commands:

| Command | What It Does |
| :--- | :--- |
| `ls` | Lists all files and folders in your current directory |
| `cd <folder>` | Changes your directory (moves you into a folder) |
| `cat <file>` | Prints the contents of a file onto your screen |
| `pwd` | Prints your current working directory ("Where am I?") |

### Steps to Solve
1. Run `ls` in your home directory to see the folders available (folders usually appear in blue).
2. Check inside each folder using `ls <folder_name>` (or move into them with `cd <folder_name>` and run `ls`) to spot which one contains a file.
3. Once you find the file, read what is inside using `cat <file_name>`.

*(Tip: Replace the placeholders below with the exact folder count, folder name, and flag text from your lab machine!)*

### Answers
1. **Run `ls` in the current folder. How many folders are there?**
   `[Count the blue directories shown in your terminal]`
2. **One of those folders contains a file. Which folder is it?**
   `[Enter the folder name containing the file]`
3. **Use `cat` to read the file within this folder. What does it say?**
   `[Paste the text printed by cat]`

---

## Task 4: Let the Machine Do the Searching

Scrolling through hundreds of lines of logs manually takes forever. Linux gives us two great tools to let the machine search for us:

* **`find`** — Searches for files by name (e.g., `find -name passwords.txt`).
* **`grep`** — Searches *inside* files for specific keywords or patterns.

### Steps to Solve
1. Return to your home directory:
   ```bash
   cd /home/tryhackme
   ```
2. Search `access.log` for any line containing `THM`:
   ```bash
   grep "THM" access.log
   ```
3. Copy the `THM{...}` flag that appears in the output.

### Answers
1. **After using `grep THM access.log` a flag was found. What is the flag?**
   `THM{[Paste your flag here]}`

---

## Task 5: Shell Operators (Combining Commands)

Shell operators let you chain commands together or save their output directly into files:

| Operator | What It Does |
| :--- | :--- |
| `&` | Runs a command in the background so you can keep using the terminal |
| `&&` | Runs a second command **only after** the first command finishes successfully |
| `>` | Redirects output into a file (**overwrites** anything already in that file) |
| `>>` | Redirects output into a file (**appends** to the bottom without overwriting) |

### Practice Commands
```bash
echo "TryHackMe" > thm
echo "thm" >> thm
cat thm
```

### Answers
1. **What operator waits for the first command to finish before running the next command?**
   ```text
   &&
   ```
2. **What redirector allows us to save the output of a command without overwriting the contents of a file?**
   ```text
   >>
   ```

---

## Final Thoughts
That wraps up **Linux Fundamentals (Part 1)**! Mastering `ls`, `cd`, `cat`, `grep`, and output redirection (`>` and `>>`) builds the foundation for almost everything else you will do in Linux and cybersecurity.
