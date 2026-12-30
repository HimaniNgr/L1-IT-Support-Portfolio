# Ubuntu Linux – L1 IT Support Practice

## Project Overview

This project documents my hands-on practice with basic Linux commands and troubleshooting tasks using Ubuntu on Windows Subsystem for Linux (WSL).

The aim was to develop practical Linux skills relevant to entry-level IT Support and Helpdesk roles.

## Skills Practised

- File and directory management
- Basic file permissions
- Process management
- Network connectivity and DNS checks
- Disk and memory monitoring
- Service status checks
- Log inspection and troubleshooting
- Reading, searching, and sorting files
- Basic text editing
- File archiving

---

## 1. File and Directory Management

**Commands practised:** `pwd`, `ls`, `ls -l`, `cd`, `mkdir`, `touch`, `echo`, `cp`, `mv`, `rm`, `find`

**Practical work:**

- Checked the current working directory and listed files.
- Created directories and text files.
- Copied, moved, renamed, and deleted files.
- Used `find` to locate files by name and extension.

**What I learned:** How to navigate directories, manage files, and locate files from the Linux terminal.

---

## 2. File Permissions

**Commands practised:** `ls -l`, `chmod`

**Practical work:**

- Inspected file permissions using `ls -l`.
- Used `chmod 000` to remove file access permissions.
- Attempted to read the file and received a permission-denied error.
- Used `chmod 600` to restore read and write permissions for the file owner.
- Verified the updated permissions.

**What I learned:** How to inspect and modify basic file permissions and understand access restrictions.

---

## 3. Process Management

**Commands practised:** `top`, `ps -p`, `sleep`, `kill`

**Practical work:**

- Used `top` to view running processes.
- Started a background process using `sleep 300 &`.
- Identified its process ID using `ps -p`.
- Terminated the process using `kill`.

**What I learned:** How to identify running processes and terminate a specific process when required.

---

## 4. Network Troubleshooting

**Commands practised:** `ip addr`, `ip route`, `ping`, `getent hosts`

**Practical work:**

- Checked network interface information using `ip addr`.
- Inspected routing information using `ip route`.
- Tested internet connectivity by pinging `8.8.8.8`.
- Checked DNS resolution using `getent hosts google.com`.
- Inspected DNS configuration in `/etc/resolv.conf`.

**What I learned:** How to check IP configuration, routing information, basic connectivity, and DNS resolution.

**Troubleshooting observation:** Internet connectivity and DNS resolution worked despite the gateway not responding to ICMP ping requests.

---

## 5. Disk and Memory Monitoring

**Commands practised:** `df -h`, `du -sh`, `du -h --max-depth=1`, `free -h`

**Practical work:**

- Checked available and used disk space.
- Checked directory storage usage.
- Viewed memory and swap information.

**What I learned:** How to check disk space, identify directory storage usage, and view memory availability.

---

## 6. Service Management

**Commands practised:** `systemctl status`, `systemctl is-enabled`

**Practical work:**

- Checked the status of the cron service.
- Confirmed that the service was active and running.
- Checked whether the service was enabled.

**What I learned:** How to check whether a Linux service is running and whether it is configured to start automatically.

---

## 7. Logs and Troubleshooting

**Commands practised:** `systemctl status`, `journalctl -u`

**Practical work:**

- Investigated the status of the `systemd-binfmt` service.
- Checked its logs using `journalctl`.
- Identified a read-only filesystem error while the service attempted to flush `binfmt_misc` rules.

**What I learned:** How to inspect service logs and identify error messages during basic troubleshooting.

**Note:** The issue was investigated but not resolved because of a WSL environment limitation.

---

## 8. Reading and Searching Files

**Commands practised:** `wc -l`, `head`, `tail`, `less`, `grep`

**Practical work:**

- Created a sample log file containing multiple lines.
- Counted lines using `wc -l`.
- Displayed the first and last five lines using `head` and `tail`.
- Viewed file contents using `less`.
- Searched for specific error messages using `grep`.
- Used `grep -i` for case-insensitive searching and `grep -n` to display matching line numbers.

**What I learned:** How to inspect files, find relevant information, and search log files for error messages.

**Troubleshooting observation:** Initially, I ran `head -n 5` without specifying a filename. The command waited for input. I stopped it using `Ctrl+C` and reran it with the correct filename.

---

## 9. Sorting Files

**Command practised:** `sort`

**Practical work:**

- Created a text file containing names.
- Used `sort` to display names in alphabetical order.
- Used `sort -r` for reverse alphabetical order.
- Used `sort -u` to display unique lines.

**Troubleshooting observation:** One attempt failed because I entered the wrong filename (`names.txt`). I corrected it to `names1.txt` and ran the command successfully. The test file contained no duplicate entries.

**What I learned:** How to sort text output and use the unique-line option.

---

## 10. Basic Text Editing

**Command practised:** `nano`

**Practical work:**

- Created and edited a text file using the Nano text editor.
- Saved the changes and exited the editor.
- Verified the saved content using `cat`.

**Troubleshooting observation:** An initial attempt to read `notes.txt` failed because the file had not yet been created. I created it using Nano and verified its contents afterward.

**What I learned:** How to create, edit, save, and verify a basic text file using a terminal-based editor.

---

## 11. File Archiving

**Command practised:** `tar`

**Practical work:**

- Created an archive containing practice files using `tar`.
- Listed the archive contents using `tar -tvf`.
- Ran the extraction command using `tar -xvf`.

**What I learned:** How to create, inspect, and extract a basic tar archive.

---

## Key Learning Outcomes

Through this practice, I developed basic hands-on familiarity with:

- Navigating and managing files and directories.
- Understanding basic file permissions and access restrictions.
- Checking and terminating processes.
- Performing basic network and DNS checks.
- Monitoring disk space and memory usage.
- Checking service status and inspecting logs.
- Searching files for relevant information.
- Diagnosing errors by reviewing command output and correcting simple mistakes.
- Editing text files and creating archives.

---

## Project Scope

This project covers basic Linux commands and troubleshooting tasks that I personally practised in my Ubuntu WSL environment. It is intended to demonstrate foundational Linux skills relevant to entry-level IT Support roles.
