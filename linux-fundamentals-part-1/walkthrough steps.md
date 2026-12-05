![file:///home/yohanan/Pictures/Screenshots/Screenshot%20From%202026-12-06%2000-06-11.png
](https://github.com/yehualaa/Tryhackme-writeups/blob/main/Screenshot%20From%202026-12-06%2000-06-11.png?raw=true)
## Task 1: Introduction
**Question 1:** I've deployed my machine and am ready to go
**Action:** Click the green Start Machine / Start Lab Machine button at the top of the room to deploy your browser-based Ubuntu instance, then mark the task as completed.


## Task 2: Talking to Linux
 **Question 1 (Identify current user):** Use the command whoami to check which user account you are currently logged in as on the system.
 **Question 2 (Output text):** Use the command echo (for example, echo TryHackMe or echo "hello world") to print specific text to the terminal.
## Task 3: Finding Your Way Around
 **Question 1 (Count folders):** Run ls in your home directory to list all files and subdirectories (folders appear in blue).
 **Question 2 (Locate the folder with a file):** Inspect the directories listed using ls <folder_name> or ls * to identify which folder contains a file.
 **Question 3 (Read the file):** Move into the directory using cd <folder_name> and display the file's contents using cat <file_name>.
 
## Task 4: Let the Machine Do the Searching
 **Question 1 (Extract the flag):** Return to your home folder with cd /home/tryhackme and run grep "THM" access.log to search inside the web server log and output the THM{...} flag.
 
## Task 5: Shell Operators (Combining Commands)
   **Question 1 (Sequential command execution):** Use the && operator to run a second command only after the first command finishes executing.
   **Question 2 (Append output without overwriting):** Use the >> redirector (for example, echo "thm" >> thm) to add output to the bottom of an existing file without erasing its current contents.
