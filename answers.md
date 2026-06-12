### ParoCyber DevSecOps Bootcamp 

---

## Q1 (3 marks)

**Task:** Print your current directory, your username, and full OS and kernel details — three separate commands. Screenshot all three outputs together.

**Commands:**
```bash
pwd
whoami
uname -a
```

**Answer:**

`pwd` shows the full path of the directory you are currently in. This tells you exactly where you are on the filesystem so you do not accidentally run commands in the wrong place.

`whoami` prints the username of the person currently logged in. This matters because you need to know straight away whether you are logged in as root, a service account, or a regular user. Each one has different levels of access and risk.

`uname -a` prints all available system information including the kernel name, hostname, kernel version, build date, machine hardware, and operating system. The kernel version is important from a security point of view because it tells you whether the system is running a version that has known vulnerabilities.

A DevSecOps engineer runs these three commands first when SSHing into an unknown server because they give you basic situational awareness before you touch anything. Knowing where you are stops you from making destructive mistakes. Knowing who you are tells you your privilege level. Knowing the kernel version lets you immediately check whether the system is vulnerable to known exploits. For example, older kernels may be vulnerable to privilege escalation attacks like Dirty COW (CVE-2016-5195). Running these three in the first thirty seconds of a session is standard professional practice.

---

## Q2 (4 marks)

**Task:** List the contents of the root directory, the very top of the Linux filesystem.

**Command:**
```bash
ls /
```

**Answer:**

The root directory `/` is the top of the entire Linux filesystem. Everything on the system lives somewhere under it.

Five important directories and what they do:

`/etc` contains all system-wide configuration files. Things like network settings, user authentication rules, installed service configs, and scheduled jobs all live here. If you want to understand how a system is set up, you start in `/etc`.

`/var` stands for variable. This directory holds data that changes constantly while the system is running, such as logs, mail spools, package manager caches, and application runtime data. On a production server, `/var/log` is where you go during an incident.

`/home` contains the personal directories of all non-root users on the system. Each user gets a subdirectory here, for example `/home/kofi`, where their files, configs, and shell history live.

`/bin` contains essential binary executables that are available to all users. Commands like `ls`, `cat`, `echo`, and `cp` live here. Without `/bin` the system cannot function.

`/proc` is a virtual filesystem that exists only in memory. It shows real-time information about running processes and the kernel. The files here are not real files on disk. They are live windows into what the kernel is doing right now. For example `/proc/cpuinfo` shows CPU details and `/proc/meminfo` shows memory usage.

The Filesystem Hierarchy Standard (FHS) is a specification that defines where different types of files and directories should live on a Linux system. It exists so that administrators, developers, and tools can all rely on a consistent and predictable structure regardless of which Linux distribution they are using.

Without the FHS on a shared production server things break quickly. Monitoring agents that look for logs in `/var/log` would find nothing. Deployment scripts that reference `/etc` for configs would fail. Security tools scanning known paths for unauthorised files would miss things entirely. The FHS is what makes automation, auditing, and incident response possible at scale.

---

## Q3 (3 marks)

**Task:** List your home directory twice, once the default way, then again revealing hidden files with full details including permissions, ownership, and size.

**Commands:**
```bash
ls ~
ls -la ~
```

**Answer:**

The first command `ls ~` shows only the visible files and directories in your home folder. The second command `ls -la ~` shows everything including hidden files and directories, along with full details for each entry: permissions, link count, owner, group, file size, last modified date, and filename.

The main difference is that `ls -la` reveals files and directories whose names begin with a dot. These are called dotfiles and they are hidden by default. They are not hidden because of any special file type or filesystem setting. Linux simply considers any file or directory whose name starts with a dot to be hidden, and `ls` leaves them out unless you use the `-a` flag. It is a naming convention, not a security feature.

Two real hidden files commonly found in a home directory:

`.bashrc` is executed every time you open a new terminal session. It contains user-specific shell settings such as aliases, environment variables, and custom prompt settings. For example a user might have `alias ll='ls -la'` defined here. It is hidden because it is a background configuration file that most users do not need to interact with during normal work.

`.ssh` is a hidden directory that stores SSH keys and known hosts. Inside it you will find files like `id_rsa` (private key), `id_rsa.pub` (public key), and `known_hosts` (a list of servers you have connected to before). It is hidden and set to owner-only permissions because exposing SSH private keys to other users would be a serious security risk.

---

## Q4 (5 marks)

**Task:** Create the entire directory structure below in a single command including all nested subdirectories. Then display the full tree to verify. Screenshot the tree.
~/projects/cyphercore/

├── configs/

├── logs/

│   ├── access/

│   ├── errors/

│   └── archive/

└── reports/

**Commands:**
```bash
mkdir -p ~/projects/cyphercore/{configs,logs/{access,errors,archive},reports}
tree ~/projects/cyphercore
```

**Answer:**

The `-p` flag stands for parents. It tells `mkdir` to create the entire path of directories in one go, including any intermediate parent directories that do not yet exist. Without `-p`, if you tried to create a nested path and the parent directory did not exist yet, the command would fail with an error. The `-p` flag also means the command will not throw an error if a directory already exists, which makes it safe to use in scripts that may run more than once.

Brace expansion is a bash feature that lets you generate multiple strings from a single pattern by listing options inside curly braces separated by commas. In this command, `{configs,logs/{access,errors,archive},reports}` expands into `configs`, `logs/access`, `logs/errors`, `logs/archive`, and `reports` all in one expression. Bash processes the expansion before passing the result to `mkdir`, so a single command creates the entire nested structure at once.

You could create all these directories without brace expansion by running a separate `mkdir -p` command for each path. Technically it would work. But you would need five or more commands instead of one, and in a real deployment script that needs to set up environments quickly and consistently, writing each directory separately is longer, harder to read, and more likely to contain a typo. Brace expansion makes the intent clear and the execution fast. You would absolutely want to use it.

---

## Q5 (4 marks)

**Task:** Create these five empty files in a single command: `configs/app.conf`, `configs/db.conf`, `logs/access/access.log`, `logs/errors/error.log`, `reports/weekly_report.txt`

**Command:**
```bash
touch ~/projects/cyphercore/configs/app.conf ~/projects/cyphercore/configs/db.conf ~/projects/cyphercore/logs/access/access.log ~/projects/cyphercore/logs/errors/error.log ~/projects/cyphercore/reports/weekly_report.txt
```

**Answer:**

The `touch` command does two things. Its main purpose is to update the access and modification timestamps of an existing file to the current time. Its secondary and more commonly used behaviour is to create an empty file if the specified filename does not already exist. So beyond creating files, `touch` is also a timestamp tool.

If you run `touch` on a file that already exists, it does not overwrite or change the file contents in any way. It simply updates the file's last accessed and last modified timestamps to the current time. The file size and content stay exactly the same.

If you run `ls -l` before touching an existing file and then again after, you will see that the timestamp column changes to the current time while the file size stays the same.

This behaviour matters in automation scripts because many build systems, deployment pipelines, and backup tools use file timestamps to decide whether a file needs to be reprocessed or re-synced. `touch` lets you force a tool to treat a file as recently modified without actually changing its contents. It also lets you create placeholder files that signal to a script that a particular step has been completed, which is a common pattern in pipeline automation.

---

## Q6 (3 marks)

**Task:** List `~/projects/cyphercore/configs/` in long format with human-readable file sizes.

**Command:**
```bash
ls -lh ~/projects/cyphercore/configs/
```

**Answer:**

The file sizes shown for the files you just created will all be 0 bytes. This is expected because `touch` creates empty files with no content. The zero size confirms these are placeholder files. They exist as valid filesystem entries but contain nothing yet.

Breaking down the permission string on one file, for example `-rw-r--r--`:

The first character `-` indicates the file type. A `-` means it is a regular file. A `d` would mean directory and `l` would mean symbolic link.

The next three characters `rw-` represent the owner's permissions. `r` means read, `w` means write, and `-` means execute is not set. So the owner can read and write the file but not execute it.

The following three characters `r--` represent the group's permissions. Members of the file's group can read it but cannot write to or execute it.

The final three characters `r--` represent the permissions for everyone else on the system. They can also only read the file.

The `-h` flag stands for human-readable. Without it `ls -l` displays file sizes in raw bytes, which is hard to read for large files, for example `1073741824` instead of `1G`. With `-h`, sizes are automatically shown in appropriate units such as bytes, kilobytes, megabytes, or gigabytes, making the output much easier to read at a glance.

---

## Q7 (3 marks)

**Task:** Display the full tree of `~/projects/cyphercore` again. Screenshot it.

**Command:**
```bash
tree ~/projects/cyphercore
```

**Answer:**

`tree` and `ls -R` both show the contents of a directory and its subdirectories recursively but they present information very differently. `ls -R` lists each directory's contents one after another as plain text blocks, which gets confusing once you have more than a couple of levels of nesting. `tree` displays the entire hierarchy as a visual branching structure with lines connecting parent directories to their children, making the relationships between directories and files immediately clear.

A DevSecOps engineer would run `tree` on a live server in several situations. When first accessing a new server, `tree` gives a quick overview of how the filesystem is organised under a specific path, which is useful for spotting directories or files that should not be there. During a security investigation, running `tree` on directories like `/etc`, `/var/www`, or an application's deployment folder can reveal unauthorised files or suspicious scripts that were added without going through a formal change process. In a deployment review, `tree` confirms that a release has the correct structure before a pipeline continues. It is a fast and readable way to verify that what is on disk matches what is expected.

---

## Q8 (5 marks)

**Task:** Write each of the three log lines below into `logs/access/access.log` using echo, appending each one. Read the file back to confirm all three lines exist. Screenshot.
2025-06-02 08:14:33 INFO  Application started successfully

2025-06-02 08:14:55 WARN  High memory usage detected: 87%

2025-06-02 08:15:10 ERROR Database connection timeout, retrying (attempt 1/3)

**Commands:**
```bash
cd ~/projects/cyphercore
echo "2025-06-02 08:14:33 INFO  Application started successfully" >> logs/access/access.log
echo "2025-06-02 08:14:55 WARN  High memory usage detected: 87%" >> logs/access/access.log
echo "2025-06-02 08:15:10 ERROR Database connection timeout, retrying (attempt 1/3)" >> logs/access/access.log
cat logs/access/access.log
```

**To demonstrate the difference then restore the file:**
```bash
echo "2025-06-02 08:14:33 INFO  Application started successfully" > logs/access/access.log
cat logs/access/access.log
```

**Then restore:**
```bash
echo "2025-06-02 08:14:33 INFO  Application started successfully" > logs/access/access.log
echo "2025-06-02 08:14:55 WARN  High memory usage detected: 87%" >> logs/access/access.log
echo "2025-06-02 08:15:10 ERROR Database connection timeout, retrying (attempt 1/3)" >> logs/access/access.log
```

**Answer:**

`>` is the overwrite redirect operator. It sends the output of a command to a file but if that file already exists it erases all the existing content first and replaces it with the new output. If the file does not exist it creates it.

`>>` is the append redirect operator. It also sends output to a file and creates the file if it does not exist, but if the file already exists it adds the new output to the end without touching what is already there.

When the first echo was re-run with `>` instead of `>>`, the file was reduced to a single line. The other two log entries were gone, replaced entirely by just the first line. That is exactly what `>` does. It clears the file first and then writes.

Confusing these two operators in a production log rotation script is very dangerous. Log rotation scripts are responsible for archiving old logs and starting fresh ones without losing data. If a script uses `>` where `>>` was intended, it will silently wipe existing log data every time it runs. In a security context this is a serious problem because logs are your audit trail. Losing them means losing the ability to investigate incidents or meet compliance requirements. The mistake produces no error message which makes it even harder to notice.

---

## Q9 (4 marks)

**Task:** Display the access log using two different reading commands, one from top to bottom and one from bottom to top.

**Commands:**
```bash
cat logs/access/access.log
tac logs/access/access.log
```

**Answer:**

`cat` reads a file from top to bottom and prints it to the terminal in the order the lines appear in the file, first line first and last line last. It is the standard way to read a file from start to finish.

`tac` does the opposite. It reads the file and prints it in reverse line order, last line first. The name `tac` is literally `cat` spelled backwards, which reflects what it does.

In a real incident where a log file has 80,000 lines and the most recent events are at the bottom, you would reach for `tac` or `tail` first. Reading 80,000 lines from the top to get to the most recent events at the bottom is slow and inefficient. You want to see what just happened, not what happened hours ago.

The third command that shows only the last 10 lines of a file is `tail`. Running `tail logs/access/access.log` displays the final 10 lines by default. You can specify a number with the `-n` flag, for example `tail -n 20` for the last 20 lines. You can also use `tail -f` to follow a log file in real time as new lines are written to it, which is very useful during live incident monitoring.

---

## Q10 (6 marks)

**Task:** Use heredoc notation to append all four lines below into `logs/errors/error.log` in one operation. Read it back and screenshot.
2025-06-02 08:15:10 ERROR    Database connection timeout, retrying (attempt 1/3)

2025-06-02 08:15:13 ERROR    Database connection timeout, retrying (attempt 2/3)

2025-06-02 08:15:16 CRITICAL Database connection failed, all retries exhausted

2025-06-02 08:15:16 CRITICAL Triggering failover to secondary DB at 10.0.0.52

**Commands:**
```bash
cat >> logs/errors/error.log << EOF
2025-06-02 08:15:10 ERROR    Database connection timeout, retrying (attempt 1/3)
2025-06-02 08:15:13 ERROR    Database connection timeout, retrying (attempt 2/3)
2025-06-02 08:15:16 CRITICAL Database connection failed, all retries exhausted
2025-06-02 08:15:16 CRITICAL Triggering failover to secondary DB at 10.0.0.52
EOF
cat logs/errors/error.log
```

**To test quoted vs unquoted heredoc:**
```bash
DBNAME=cyphercore

cat << EOF
The database name is $DBNAME
EOF

cat << 'EOF'
The database name is $DBNAME
EOF
```

**Answer:**

A heredoc (here document) is a way of passing a block of multi-line text to a command directly in the terminal or a script without needing to create a separate file. It starts with `<<` followed by a delimiter word, commonly `EOF`, and ends when that same delimiter appears alone on its own line. Everything between the opening and closing delimiter is treated as input to the command.

The problem it solves over multiple echo commands is that writing four separate echo lines with `>>` is repetitive, harder to read, and more likely to cause mistakes, especially if any line contains special characters or quotes that need escaping. A heredoc lets you write the content exactly as it should appear in one clean block in a single operation. In scripts that generate config files, reports, or log entries, heredocs are much easier to maintain.

The difference between a quoted and unquoted delimiter is whether variable expansion happens inside the block. With an unquoted delimiter `EOF`, bash processes the content normally and variables like `$DBNAME` are replaced with their values before the text is written. With a quoted delimiter `'EOF'`, bash treats everything inside the heredoc as a literal string and `$DBNAME` is written exactly as `$DBNAME` with no substitution.

When testing with `DBNAME=cyphercore`: the unquoted heredoc will output `The database name is cyphercore` while the quoted heredoc will output `The database name is $DBNAME` literally.

From a forensic security perspective, opening a text editor like nano or vim to write content to a file leaves traces. Most editors create swap files, backup files, and entries in recently accessed file lists. Vim writes to `.viminfo` and nano may write to `.nano_history`. These traces can tell a forensic investigator that a file was manually edited, when it was edited, and sometimes even what was typed. A heredoc written directly in the terminal leaves far fewer traces. It appears as a shell command in bash history, which an attacker would likely clear, but it does not create editor artefacts. For someone trying to modify files quietly, this matters.

---

## Q11 (5 marks)

**Task:** Open the error log using two different pager commands. Navigate and quit each one.

**Commands:**
```bash
more logs/errors/error.log
less logs/errors/error.log
```

**Answer:**

`more` and `less` are both terminal pager programs. They let you read file contents one screen at a time rather than having everything flood the terminal at once. However they differ in important ways.

`more` is the older and simpler pager. It loads the entire file into memory before displaying it. You can only scroll forward through the file. You cannot go back up to lines you have already passed. Once you reach the end it exits automatically.

`less` is the more powerful modern pager. It does not load the entire file into memory at once. It reads and displays only what it needs to show the current screen. This makes it much more efficient for large files. Unlike `more`, `less` lets you scroll both forward and backward freely. It also supports searching, jumping to specific lines, and many other navigation features. The name comes from the phrase less is more.

On a server with only 512MB of RAM and a 3GB log file you must use `less`. Using `more` on a 3GB file would try to load the entire thing into memory, which would either exhaust your available RAM, cause the system to slow down heavily, or crash the process entirely. `less` reads only what it needs and handles files of any size safely.

Three essential keyboard shortcuts for `less`:
- To search, press `/` followed by your search term and then Enter. Press `n` to jump to the next match and `N` to go back to the previous one
- To jump to the end of the file press `G` (capital G). To jump back to the beginning press `g` (lowercase g)
- To quit press `q`

---

## Q12 (4 marks)

**Task:** Copy the error log to the archive folder as `error_2025-06-02.log`. Rename the access log to `access_2025-06-02.log`. Screenshot the ls output after renaming.

**Commands:**
```bash
cp logs/errors/error.log logs/archive/error_2025-06-02.log
mv logs/access/access.log logs/access/access_2025-06-02.log
ls logs/access/
ls logs/archive/
```

**Answer:**

`cp` creates a duplicate of a file at a new location while leaving the original file completely intact at its original path. After running `cp`, both the source and the destination files exist independently.

`mv` relocates a file from one path to another. When used to rename a file within the same directory it simply changes the filename. After running `mv`, only the new filename exists. The original filename is gone. There is no copy. The file has just been renamed.

After renaming `access.log` to `access_2025-06-02.log`, running `ls logs/access/` will show only `access_2025-06-02.log`. The original filename `access.log` no longer exists.

On the question of whether copying a large file duplicates all data on disk immediately, yes it does on a standard filesystem. A `cp` operation reads every byte of the source file and writes it to a new location on disk. The result is two full independent copies consuming twice the disk space. This is different from a hard link, which points two filenames at the same data without duplicating it.

---

## Q13 (3 marks)

**Task:** Create an empty directory `reports/temp_drafts`. Remove it using the command designed for empty directories. Attempt to remove the entire `logs/` directory using that same command.

**Commands:**
```bash
mkdir reports/temp_drafts
rmdir reports/temp_drafts
rmdir logs/
```

**Answer:**

When you attempt to remove `logs/` using `rmdir`, the command fails with an error message saying the directory is not empty. This happens because `rmdir` is designed exclusively for empty directories. The `logs/` directory contains subdirectories and files, so `rmdir` refuses to proceed.

`rmdir` can only delete a directory if it contains absolutely nothing, no files, no subdirectories, not even hidden files. It is a safe and conservative command by design.

`rm -r` is the command used to delete a directory and everything inside it, all subdirectories and all files no matter how deeply nested. The `-r` flag tells `rm` to go into subdirectories and delete their contents before deleting the directories themselves.

`rm -rf` is one of the most dangerous commands in Linux. The `-f` flag stands for force, which means it suppresses all confirmation prompts and error messages even for write-protected files. Combined with `-r` it will silently and permanently delete everything in its path with no undo and no recovery.

The rule every engineer should follow before running `rm -rf` is to always double-check the exact path you are about to delete and never run it as root unless you are completely certain of what you are targeting. A common and catastrophic mistake is accidentally including a space in the path, for example `rm -rf /home /user` instead of `rm -rf /home/user`, which would delete the entire `/home` directory. Always print the path with `echo` first, verify it, and only then run the deletion.

---

## Q14 (3 marks)

**Task:** Display the full tree of `~/projects/cyphercore`. Screenshot it.

**Command:**
```bash
tree ~/projects/cyphercore
```

**Answer:**

After completing all the tasks in Sections 2, 3, and 4, the structure should closely match Abena's original sticky note with the addition of the archived and renamed log files created in Q12. The core directories, `configs/`, `logs/access/`, `logs/errors/`, `logs/archive/`, and `reports/` should all be present. The `temp_drafts` directory should be gone since it was removed in Q13.

A clean and predictable directory structure matters a great deal in real DevSecOps work. Automation scripts are written to look for files at specific paths. If a log file is named differently or placed in the wrong directory, the script either fails silently or crashes. Log agents like Filebeat, Fluentd, or Splunk forwarders are configured to watch specific directories and file patterns. If those paths change or become inconsistent, log data stops flowing to your monitoring tools and you lose visibility. Security monitoring tools rely on knowing where configuration files, access logs, and error logs live so they can detect unexpected changes or suspicious activity. When every server follows the same structure, you can write one set of scripts and monitoring rules that work everywhere. When they do not, you waste incident response time figuring out where files are instead of fixing the actual problem.

---

## Q15 (5 marks)

**Task:** Write three lines into `configs/db.conf`. Create a hard link to it named `db_hardlink.conf` in the same directory. List the configs directory showing inode numbers alongside full file details. Screenshot the output.

**Commands:**
```bash
echo "DB_HOST=10.0.0.10" > configs/db.conf
echo "DB_PORT=5432" >> configs/db.conf
echo "DB_NAME=cyphercore_prod" >> configs/db.conf
ln configs/db.conf configs/db_hardlink.conf
ls -li configs/
```

**Answer:**

When you run `ls -li configs/`, the most striking thing is that `db.conf` and `db_hardlink.conf` share exactly the same inode number. This shows that both filenames point to the same underlying data. They are not two copies of the file. They are two names for the same thing.

The link count shown in the third column of `ls -li` represents the number of hard links that currently point to that inode, in other words how many filenames reference the same block of data on disk. When you first created `db.conf` the link count was 1. After creating `db_hardlink.conf` as a hard link the link count became 2. Both filenames now show a link count of 2 because they share the same inode.

An inode is a data structure stored by the filesystem that holds all the metadata about a file except its name. It records the file's size, owner, group, permissions, timestamps, and the physical disk block addresses where the file's actual data is stored. When you access a file by name, the filesystem looks up the filename in the directory to find the inode number, then reads the inode to find where the data lives on disk. The filename is just a label that points to an inode. The inode is the real identity of the file.

---

## Q16 (5 marks)

**Task:** Delete the original `db.conf`. Then read the hard link file. Screenshot.

**Commands:**
```bash
rm configs/db.conf
cat configs/db_hardlink.conf
ls -li configs/
```

**Answer:**

Yes, the data is still completely intact. Reading `db_hardlink.conf` after deleting `db.conf` returns all three lines of content exactly as written. This is because deleting a file in Linux does not immediately erase data from disk. It removes the directory entry, which is the filename, that pointed to the inode. The inode itself and the data blocks it references are only freed when the link count drops to zero.

When `db.conf` existed alongside `db_hardlink.conf`, the inode had a link count of 2. Deleting `db.conf` removed one hard link and brought the link count down to 1. Since the count is still above zero, the filesystem considers the data still in use and keeps it. The data would only be permanently deleted and the disk blocks marked as free when the last remaining hard link, which is `db_hardlink.conf`, is also deleted, bringing the link count to 0.

After running `ls -li` again you will see that the link count for `db_hardlink.conf` has dropped from 2 to 1. The inode number stays the same.

From a security perspective, hard links can be used to hide data on a compromised system. An attacker could create a hard link to a sensitive or malicious file in an obscure directory that is rarely checked. If a defender finds and deletes the original file, the data survives through the hard link. Since the hard link appears as a completely normal file with its own name in a different directory, it is difficult to connect to the original. The only reliable way to find it is to look for files sharing the same inode number across directories, which requires deliberate forensic examination.

---

## Q17 (5 marks)

**Task:** Write some content into `configs/app.conf`. Create a symbolic link to it inside `~/projects/cyphercore/` named `app_config_link`. List `~/projects/cyphercore/` showing full details including link targets. Delete the original `app.conf` and try to read the symlink. Screenshot both the listing and the failed read.

**Commands:**
```bash
echo "APP_ENV=production" > configs/app.conf
echo "APP_PORT=8080" >> configs/app.conf
ln -s ~/projects/cyphercore/configs/app.conf ~/projects/cyphercore/app_config_link
ls -la ~/projects/cyphercore/
rm configs/app.conf
cat ~/projects/cyphercore/app_config_link
```

**Answer:**

In the output of `ls -la`, symbolic links are identified by the letter `l` at the very beginning of the permission string, for example `lrwxrwxrwx`. The listing also shows the link target using an arrow, for example `app_config_link -> /home/kofi/projects/cyphercore/configs/app.conf`, making it clear that this entry is a pointer to another file rather than a file itself.

When you try to read the symlink after deleting the original `app.conf`, the command fails with an error such as `No such file or directory`. This is called a dangling symlink or broken symlink. The symlink still exists on the filesystem and still points to the original path, but because the file at that path no longer exists, the pointer leads nowhere.

A dangling symlink in a deployment pipeline is a frustrating failure to debug at 2 AM because the symlink looks completely normal in a directory listing. It appears to be there with a name and a target path. It is only when something tries to actually read through it that the failure occurs. In a pipeline this might appear as a confusing file not found error that points to the symlink's target path, which may not exist anywhere obvious. A junior engineer who does not know about symlinks might spend a lot of time looking for a missing file rather than realising the symlink itself is the problem. The failure can also be inconsistent if the target file is sometimes present and sometimes not, making it even harder to reproduce and diagnose.

---

## Q18 (5 marks)

**Task:** Fill in the table below from your experiments. No guessing.

| Property | Hard Link | Soft Link |
|---|---|---|
| Shares inode with original? | Yes | No |
| Works across different filesystems? | No | Yes |
| Survives deletion of original? | Yes | No, becomes dangling |
| Can link to a directory? | No (generally) | Yes |
| Shows as `l` in `ls -la`? | No | Yes |
| Detectable by matching inodes in `ls -li`? | Yes | No |

**Real-server use case for a hard link in a DevSecOps context:**

Hard links are used in backup systems. Tools like `rsync` with the `--link-dest` option use hard links to create incremental backups that look like full backups in each backup directory, without duplicating unchanged files on disk. If a file has not changed between backups, a hard link to the previous backup copy is created instead of copying the data again. This saves a significant amount of storage space.

**Real-server use case for a soft link in a DevSecOps context:**

Symbolic links are widely used to manage application versions in deployment pipelines. For example when deploying a new version of a web application, the new release is placed in a directory like `/var/www/app/releases/v2.4.1/`. A symlink at `/var/www/app/current` is then updated to point to the new release directory. The web server is configured to serve from `/var/www/app/current`. Rolling back to a previous version is then as simple as updating the symlink to point to an older release with no file copying or server reconfiguration needed.

---

## Q19 (6 marks)

**Task:** Run a single `ls` targeting two paths, one that exists and one that does not. Redirect normal output to `reports/stdout_output.txt`. Redirect error output to `reports/stderr_output.txt`. Read both files back. Screenshot the outputs.

**Commands:**
```bash
ls logs/ nonexistent_folder/ 1> reports/stdout_output.txt 2> reports/stderr_output.txt
cat reports/stdout_output.txt
cat reports/stderr_output.txt
```

**Then test with 2>&1:**
```bash
ls logs/ nonexistent_folder/ 2>&1 | cat
```

**Answer:**

The directory listing of `logs/` landed in `stdout_output.txt` because `ls sends successful output to standard output (stream 1), which was redirected to that file. The error message about `nonexistent_folder/` landed in `stderr_output.txt` because error messages go to standard error (stream 2), which was separately redirected to that file. The two streams are completely independent, which is why they can be captured separately.

The three standard streams are:

stdin (0) is standard input. This is the stream a process reads from. By default it is your keyboard input but it can bredirected from a file or pipe.

stdout (1) is standard output. This is where a process sends its normal successful output. By default it goes to your terminal screen.

stderr (2) is standard error. This is where a process sends error messages and diagnostic output. It also goes to your terminal screen by default but it is a completely separate stream from stdout.

`2>` means redirect standard error, which is stream 2, to the specified file. It works the same as `1>` for stdout but targets the error stream ad.

`2>&1` means send standard error to wherever standard output is currently going. The `&1` part means stream 1. So the whole expression means redirect stream 2 to stream 1. When combined with a pipe like `2>&1 | cat`, it merges both stdout and stderr into a single stream that can be piped, captured, or processed together. This is very useful in deployment scripts where you want to capture all output, both normal and error, into a single log file. Without `2>&1`, error messages bypass your pipe and appean screen even when you think you have captured everything, which makes automated log analysis unreliable.

---

## Q20 (5 marks)

**Task:** Write the following report into `reports/weekly_report.txt` using a heredoc in one operation. Read it back. Screenshot.

**Command:**
```bash
cat >> reports/weekly_report.txt << 'EOF'
========================================
WEEKLY SECURITY REPORT - CypherCore Systems
Week Ending: 2025-06-06
Prepared By: Rita Gitamo
========================================

SUMMARY:
No tical incidents recorded this week.
One WARN: memory usage spike at 08:14 on 2025-06-02.
One CRITICAL: DB connection failure at 08:15 on 2025-06-02.
Failover to secondary DB executed successfully.

RECOMMENDED ACTION:
Review DB connection pool settings before next deployment.
========================================
EOF
cat reports/weekly_report.txt
```

**To test quoted vs unquoted with ANALYST variable:**
```bash
ANALYST="Your Name"

cat << 'EOF'
Report prepared by: $ANALYST
EOF

cat << EOF
Report prepared by: $ANALYST
EOF
```

**Answer:**

A quoted delimiter `'EOF'` was used for writing the weekly report. This was the right choice because the report content should be written exactly as typed with no variable substitution or special character interpretation by the shell. Using a quoted delimiter ensures the report is written as plain literal text.

The choice of quoted versus unquoted delimiter changes how bash processes the heredoc content. With an unquoted delimiter `EOF`, bash treats the content like a dle-quoted string. Variables are expanded, command substitutions are executed, and escape sequences are processed. With a quoted delimiter `'EOF'`, bash treats every character inside the heredoc as a literal string and expands nothing. This is the same difference as single quotes versus double quotes in bash generally.

When testing with `ANALYST="Your Name"`: the quoted heredoc will print `Report prepared by: $ANALYST` literally since the variable is not expanded. The unquoted heredoc will print `Report preared by: Your Name` since the variable is replaced with its value.

In real scripts you use a quoted heredoc when writing configuration files or templates that contain variable-like syntax that belongs to another tool and not to bash. For example writing an nginx config that contains `$host` or `$uri`. If you used an unquoted heredoc, bash would try to expand those as shell variables and either substitute empty strings or fail entirely.

You use an unquoted heredoc when you want bash to fill in values at ththe script runs. For example generating a deployment summary report where `$VERSION`, `$DEPLOY_DATE`, and `$ANALYST` should all be replaced with their actual current values.

---

## Q21 (4 marks)

**Task:** Display the final tree of `~/projects/cyphercore`. Screenshot it.

**Command:**
```bash
tree ~/projects/cyphercore
```

**Answer:**

Looking at everything built across this assignment, the connections to real DevSecOps work are clear and practical. The directory structure mirrors how real application enonments are organised on servers, with configs, logs, archives, and reports each in their own place exactly where automated tools and monitoring agents expect to find them. The log files simulate the kind of structured event records that security teams triage during real incidents. The archive operation reflects log rotation practices used in production to manage disk space while keeping historical records. The hard and soft link experiments cover filesystem concepts that come up in forensic investigations,up strategies, and deployment pipeline management. The stream redirection work shows how real scripts capture, separate, and process output in automated pipelines where you cannot afford to have error messages mixed in with data.

Two commands from this assignment that changed how I think about Linux:

The first is `ln`, specifically the hard link experiment. Before understanding inodes, filenames felt like the real identity of a file. After this experiment it becomes clear that a filename is just a label and the actual file is the inode. This changes how you think about deletion, backups, and forensic investigation. On a compromised server, knowing that data can survive the deletion of its original filename is the kind of knowledge that separates a thorough investigator from someone who thinks they have cleaned something up when they have not.

The second is `2>&1` and stream redirection. Understanding that every process has three independent streams and that errors and normal output are separate by default anges how you write and debug scripts. Before understanding this, seeing errors appear on screen when you expected clean output seems like a mystery. After understanding it, you know exactly why it happens and exactly how to control it. In automated deployment pipelines where every line of output needs to be captured and recorded, this is not a small detail. It is essential
