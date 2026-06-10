Q1 (3 marks)
Task: Print your current directory, your username, and full OS and kernel details — three separate commands. Screenshot all three outputs together.

What does each command tell you?
Why does a DevSecOps engineer run these three things first when SSHing into an unknown server — especially regarding kernel CVEs?


Q2 (4 marks)
Task: List the contents of the root directory — the very top of the Linux filesystem.

Pick five directories from the output and explain each one's purpose
What is the Filesystem Hierarchy Standard (FHS) and why does it exist?
What breaks on a shared production server without it?


Q3 (3 marks)
Task: List your home directory twice — once the default way, then again revealing hidden files with full details (permissions, ownership, size).

What is different between the two outputs?
What makes a file hidden in Linux — is it a special type?
Name two real hidden files found in a home directory and explain what they do


Q4 (5 marks)
Task: Create the entire directory structure below in a single command — including all nested subdirectories. Then display the full tree to verify. Screenshot the tree.
~/projects/cyphercore/
    ├── configs/
    ├── logs/
    │   ├── access/
    │   ├── errors/
    │   └── archive/
    └── reports/

Which flag did you use and what does it do?
What is brace expansion and how did it help here?
Could you have done this without it — and would you want to?


Q5 (4 marks)
Task: Create these five empty files in a single command: configs/app.conf, configs/db.conf, logs/access/access.log, logs/errors/error.log, reports/weekly_report.txt

What does the touch command actually do beyond creating files?
What happens if you run it on an existing file?
Check ls -l before and after — what changes?
Why does this behaviour matter in automation scripts?


Q6 (3 marks)
Task: List ~/projects/cyphercore/configs/ in long format with human-readable file sizes.

What do the file sizes tell you about the files you just created?
Break down the permission string on one file — explain every character group
What does the -h flag add?


Q7 (3 marks)
Task: Display the full tree of ~/projects/cyphercore again. Screenshot it.

How is tree different from ls -R?
When would a DevSecOps engineer run tree on a live server — what would they be looking for?


Q8 (5 marks)
Task: Write each of the three log lines below into logs/access/access.log using echo, appending each one. Read the file back to confirm all three lines exist. Screenshot.
2025-06-02 08:14:33 INFO  Application started successfully
2025-06-02 08:14:55 WARN  High memory usage detected: 87%
2025-06-02 08:15:10 ERROR Database connection timeout — retrying (attempt 1/3)

What is the difference between > and >>?
Prove it — re-run the first echo with > instead of >>, then read the file. What happened?
Restore the file
Why is confusing these two operators dangerous in a production log rotation script?


Q9 (4 marks)
Task: Display the access log using two different reading commands — one from top to bottom, one from bottom to top.

What is the difference between the two commands?
In a real incident, a log has 80,000 lines and the most recent events are at the bottom — which do you reach for first?
What third command shows only the last 10 lines?


Q10 (6 marks)
Task: Use heredoc notation to append all four lines below into logs/errors/error.log in one operation. Read it back and screenshot.
2025-06-02 08:15:10 ERROR    Database connection timeout — retrying (attempt 1/3)
2025-06-02 08:15:13 ERROR    Database connection timeout — retrying (attempt 2/3)
2025-06-02 08:15:16 CRITICAL Database connection failed — all retries exhausted
2025-06-02 08:15:16 CRITICAL Triggering failover to secondary DB at 10.0.0.52

What is a heredoc and what does it solve over multiple echo commands?
What is the difference between 'EOF' (quoted) and EOF (unquoted)? Set a variable DBNAME=cyphercore and test both — screenshot the outputs and explain what you observe
Why might someone on a compromised server prefer heredoc over opening nano or vim? What forensic traces does each method leave?


Q11 (5 marks)
Task: Open the error log using two different pager commands. Navigate and quit each one.

Key differences between the two pager commands?
Which loads the entire file into memory first?
On a server with 512MB RAM and a 3GB log — which do you use?
List three keyboard shortcuts for less: how to search, jump to the end, and quit


Q12 (4 marks)
Task:

Copy the error log to the archive folder as error_2025-06-02.log
Rename the access log to access_2025-06-02.log
Screenshot the ls output after renaming
Fundamental difference between the two commands used?
After renaming — does the original filename still exist? Verify with ls
Does copying a large file duplicate all data on disk immediately?


Q13 (3 marks)
Task:

Create an empty directory reports/temp_drafts
Remove it using the command designed for empty directories
Attempt to remove the entire logs/ directory using that same command
What happened when you tried to remove logs/? Why?
Difference between rmdir and rm -r?
What makes rm -rf dangerous and what rule should every engineer follow before running it?


Q14 (3 marks)
Task: Display the full tree of ~/projects/cyphercore. Screenshot it.

Does the structure match Abena's original sticky note?
Why does a clean, predictable directory structure matter for automation scripts, log agents, and security monitoring tools?


Q15 (5 marks)
Task:

Write three lines into configs/db.conf: DB_HOST=10.0.0.10, DB_PORT=5432, DB_NAME=cyphercore_prod
Create a hard link to it in the same directory named db_hardlink.conf
List the configs directory showing inode numbers alongside full file details
Screenshot the output
What do you notice about the inode numbers of both files?
What does the link count (third column) represent?
What is an inode in your own words?


Q16 (5 marks)
Task: Delete the original db.conf. Then read the hard link file. Screenshot.

Is the data still there? Explain why using inodes and link counts
What would need to happen for the data to be permanently deleted?
Check ls -li again — what changed in the link count?
How could an attacker use hard links to hide data on a compromised system?


Q17 (5 marks)
Task:

Write some content into configs/app.conf
Create a symbolic link to it inside ~/projects/cyphercore/ named app_config_link
List ~/projects/cyphercore/ showing full details including link targets
Delete the original app.conf and try to read the symlink
Screenshot both the listing and the failed read
What character in the listing identifies a symbolic link?
What happened when you read the broken link — what is this called?
Why does a dangling symlink in a deployment pipeline cause failures that are hard to debug at 2 AM?


Q18 (5 marks)
Task: Fill in this table from your experiments — no guessing.
PropertyHard LinkSoft LinkShares inode with original?Works across different filesystems?Survives deletion of original?Can link to a directory?Shows as l in ls -la?Detectable by matching inodes in ls -li?

One real-server use case for a hard link in a DevSecOps context
One real-server use case for a soft link in a DevSecOps context


Q19 (6 marks)
Task:

Run a single ls targeting two paths: one that exists (logs/) and one that does not
Redirect normal output to reports/stdout_output.txt
Redirect error output to reports/stderr_output.txt
Read both files back
Screenshot the outputs
Which content landed where and why?
Name all three streams, their numbers, and what each carries
What does 2> mean specifically?
Run the same command with 2>&1 | cat instead — explain what 2>&1 does and where you'd use it in a real deployment script


Q20 (5 marks)
Task: Write the following report into reports/weekly_report.txt using a heredoc in one operation. Read it back. Screenshot.
========================================
WEEKLY SECURITY REPORT — CypherCore Systems
Week Ending: 2025-06-06
Prepared By: [Your Name]
========================================

SUMMARY:
No critical incidents recorded this week.
One WARN: memory usage spike at 08:14 on 2025-06-02.
One CRITICAL: DB connection failure at 08:15 on 2025-06-02.
Failover to secondary DB executed successfully.

RECOMMENDED ACTION:
Review DB connection pool settings before next deployment.
========================================

Did you quote the delimiter or not — and why does that choice matter?
Set a variable ANALYST="Your Name". Write two small heredocs — one quoted, one unquoted — both referencing $ANALYST. Screenshot both. What is the difference and why?
When do you use a quoted heredoc vs unquoted in a real script? Give a concrete example of each


Q21 (4 marks)
Task: Display the final tree of ~/projects/cyphercore. Screenshot it.

Look at everything you built today — the structure, logs, archives, links, report. How does each connect to what a real DevSecOps engineer does daily?
Pick two commands from today that changed how you think about Linux and explain why they matter beyond this bootcamp


