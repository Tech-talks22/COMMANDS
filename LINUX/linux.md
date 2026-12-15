# 🐧 Linux Commands – Basic to Advanced Cheat Sheet

A complete Linux command reference for beginners, System Administrators, Cloud Engineers and DevOps Engineers.

---

## 1. Navigation Commands -17

| Command | Description |
|---|---|
| `pwd` | Display current working directory. |
| `ls` | List files and directories. |
| `ls -l` | List files in detailed format. |
| `ls -la` | Show all files, including hidden files. |
| `ls -lh` | Display file sizes in human-readable format. |
| `ls -lt` | Sort files by modification time. |
| `ls -ltr` | List files by modification time, oldest first. |
| `cd /path` | Navigate to a specific directory. |
| `cd ..` | Move one directory backward. |
| `cd ../..` | Move two directories backward. |
| `cd ~` | Navigate to home directory. |
| `cd -` | Switch to previous directory. |
| `tree` | Display directory structure as a tree. |
| `tree -L 2` | Display directory tree up to two levels. |
| `realpath file` | Display absolute path of a file. |
| `dirname /path/file` | Display parent directory of a path. |
| `basename /path/file` | Display filename from a path. |

## 2. Files & Directories Commands-20

| Command | Description |
|---|---|
| `touch file.txt` | Create an empty file. |
| `mkdir dir` | Create a directory. |
| `mkdir -p a/b/c` | Create nested directories. |
| `rmdir dir` | Remove an empty directory. |
| `cp file.txt backup.txt` | Copy a file. |
| `cp -r dir1 dir2` | Copy a directory recursively. |
| `cp -a source dest` | Copy files while preserving attributes. |
| `mv file.txt new.txt` | Move or rename a file. |
| `mv file.txt /tmp/` | Move a file to another directory. |
| `rm file.txt` | Remove a file. |
| `rm -i file.txt` | Ask confirmation before deleting. |
| `rm -r dir` | Remove a directory recursively. |
| `rm -rf dir` | Forcefully remove a directory and its contents. |
| `ln file link` | Create a hard link. |
| `ln -s target link` | Create a symbolic link. |
| `stat file.txt` | Display file metadata. |
| `file file.txt` | Identify file type. |
| `truncate -s 0 file.txt` | Empty a file without deleting it. |
| `split -l 100 file.txt` | Split a file into chunks of 100 lines. |
| `shred -u file.txt` | Attempt to overwrite and remove a file. |

## 3. Viewing Files Commands-20

| Command | Description |
|---|---|
| `cat file.txt` | Display complete file content. |
| `cat -n file.txt` | Display content with line numbers. |
| `less file.txt` | View large files page by page. |
| `more file.txt` | View file one screen at a time. |
| `head file.txt` | Display first 10 lines. |
| `head -n 20 file.txt` | Display first 20 lines. |
| `tail file.txt` | Display last 10 lines. |
| `tail -n 50 file.txt` | Display last 50 lines. |
| `tail -f app.log` | Monitor a log file continuously. |
| `tail -F app.log` | Follow a log file even after rotation. |
| `nl file.txt` | Display file content with line numbers. |
| `wc file.txt` | Count lines, words and bytes. |
| `wc -l file.txt` | Count lines in a file. |
| `wc -w file.txt` | Count words in a file. |
| `cut -d: -f1 /etc/passwd` | Extract the first colon-separated field. |
| `sort file.txt` | Sort file content alphabetically. |
| `sort -n file.txt` | Sort numbers numerically. |
| `uniq file.txt` | Remove adjacent duplicate lines. |
| `diff file1 file2` | Compare two files line by line. |
| `tee output.txt` | Write command output to a file and terminal. |

## 4. Search Commands-21

| Command | Description |
|---|---|
| `grep "error" file.txt` | Search for a word in a file. |
| `grep -i "error" file.txt` | Search without case sensitivity. |
| `grep -n "error" file.txt` | Show matching line numbers. |
| `grep -v "error" file.txt` | Display lines that do not match. |
| `grep -r "error" /var/log` | Search recursively in directories. |
| `grep -w "root" file.txt` | Search for an exact word. |
| `grep -E "error|failed" file.txt` | Search using extended regular expressions. |
| `grep -A 3 "error" file.txt` | Display three lines after a match. |
| `grep -B 3 "error" file.txt` | Display three lines before a match. |
| `grep -C 3 "error" file.txt` | Display three lines around a match. |
| `find /path -name "*.log"` | Find files by name. |
| `find /path -type f` | Find regular files. |
| `find /path -type d` | Find directories. |
| `find /path -size +100M` | Find files larger than 100 MB. |
| `find /path -mtime -7` | Find files modified within seven days. |
| `find /path -empty` | Find empty files and directories. |
| `find /path -name "*.tmp" -delete` | Delete matching temporary files. |
| `locate filename` | Quickly locate a file using its database. |
| `which python3` | Show executable location using PATH. |
| `whereis nginx` | Locate binary, source and manual files. |
| `xargs` | Build command arguments from standard input. |

## 5. Permissions Commands-20

| Command | Description |
|---|---|
| `ls -l` | View file permissions and ownership. |
| `chmod 755 file` | Set owner full permissions and others read/execute. |
| `chmod 644 file` | Set owner read/write and others read-only. |
| `chmod 700 file` | Give full permissions only to owner. |
| `chmod +x script.sh` | Add execute permission. |
| `chmod -x script.sh` | Remove execute permission. |
| `chmod u+w file` | Add write permission for owner. |
| `chmod g-w file` | Remove group write permission. |
| `chmod o-r file` | Remove others' read permission. |
| `chmod -R 755 dir` | Change permissions recursively. |
| `chown user file` | Change file owner. |
| `chown user:group file` | Change owner and group. |
| `chown -R user:group dir` | Change ownership recursively. |
| `chgrp group file` | Change file group. |
| `umask` | Display default permission mask. |
| `umask 027` | Set default permission mask. |
| `getfacl file` | Display access control lists. |
| `setfacl -m u:user:r file` | Grant a user read permission using ACL. |
| `setfacl -x u:user file` | Remove a user's ACL entry. |
| `sudo command` | Execute a command with elevated privileges. |

## 6. System Information Commands-25

| Command | Description |
|---|---|
| `uname -a` | Display complete kernel information. |
| `uname -r` | Display kernel version. |
| `hostname` | Display system hostname. |
| `hostnamectl` | Display and manage hostname information. |
| `whoami` | Display current username. |
| `who` | Display currently logged-in users. |
| `w` | Display logged-in users and their activities. |
| `id` | Display user and group IDs. |
| `date` | Display current date and time. |
| `timedatectl` | Display system time and timezone settings. |
| `uptime` | Display system running time and load average. |
| `free -h` | Display RAM and swap usage. |
| `df -h` | Display filesystem disk usage. |
| `df -i` | Display inode usage. |
| `du -sh dir` | Display total directory size. |
| `du -ah dir` | Display sizes of files and directories. |
| `lsblk` | Display block devices and partitions. |
| `blkid` | Display block device UUIDs and filesystem types. |
| `lscpu` | Display CPU information. |
| `lspci` | Display PCI devices. |
| `lsusb` | Display USB devices. |
| `free -m` | Display memory usage in MB. |
| `dmesg` | Display kernel messages. |
| `journalctl -b` | Display logs from current boot. |
| `vmstat 1` | Display system memory and process statistics every second. |

## 7. Process Management Commands-22

| Command | Description |
|---|---|
| `ps` | Display processes in current terminal. |
| `ps aux` | Display all running processes. |
| `ps -ef` | Display processes in full format. |
| `top` | Monitor processes in real time. |
| `htop` | Interactive process monitoring tool. |
| `pgrep nginx` | Find process IDs by process name. |
| `pidof nginx` | Display process IDs of a program. |
| `kill PID` | Send termination signal to a process. |
| `kill -9 PID` | Forcefully terminate a process. |
| `pkill nginx` | Terminate processes by name. |
| `killall nginx` | Terminate processes by exact process name. |
| `nice -n 10 command` | Start a process with a specified priority. |
| `renice 5 -p PID` | Change priority of a running process. |
| `jobs` | Display background jobs in current shell. |
| `bg` | Resume a suspended job in the background. |
| `fg` | Bring a background job to foreground. |
| `command &` | Run a command in the background. |
| `nohup command &` | Keep a command running after logout. |
| `watch -n 2 command` | Execute a command repeatedly every two seconds. |
| `lsof -p PID` | List files opened by a process. |
| `lsof -i :8080` | Identify processes using port 8080. |
| `free -h` | Check available system memory. |

## 8. Networking Commands-25

| Command | Description |
|---|---|
| `ip addr` | Display IP addresses and interfaces. |
| `ip link` | Display network interfaces. |
| `ip route` | Display routing table. |
| `ip neigh` | Display neighbor/ARP entries. |
| `ip addr add IP/24 dev eth0` | Add an IP address to an interface. |
| `ping google.com` | Test network connectivity. |
| `ping -c 4 host` | Send four ping packets. |
| `curl URL` | Fetch data from a URL. |
| `curl -I URL` | Display HTTP response headers. |
| `curl -O URL` | Download a file using its remote filename. |
| `wget URL` | Download files from the internet. |
| `ss -tuln` | Display listening TCP and UDP ports. |
| `ss -tulpn` | Display listening ports and process information. |
| `netstat -tuln` | Display listening network ports (if installed). |
| `traceroute host` | Trace network path to a destination. |
| `tracepath host` | Trace network path without requiring root in typical setups. |
| `nslookup domain` | Query DNS records. |
| `dig domain` | Perform detailed DNS lookup. |
| `host domain` | Perform DNS lookup. |
| `hostname -I` | Display assigned IP addresses. |
| `nc -zv host 80` | Test connectivity to a TCP port. |
| `ssh user@host` | Connect to a remote machine securely. |
| `scp file user@host:/path` | Copy files securely to a remote machine. |
| `rsync -av source/ dest/` | Synchronize files and directories. |
| `tcpdump -i eth0` | Capture network packets on an interface. |

## 9. Archiving & Compression Commands-16

| Command | Description |
|---|---|
| `tar -cvf archive.tar dir/` | Create a TAR archive. |
| `tar -xvf archive.tar` | Extract a TAR archive. |
| `tar -czvf archive.tar.gz dir/` | Create a gzip-compressed TAR archive. |
| `tar -xzvf archive.tar.gz` | Extract a gzip-compressed TAR archive. |
| `tar -tvf archive.tar` | List contents of a TAR archive. |
| `tar -cjvf archive.tar.bz2 dir/` | Create a bzip2-compressed TAR archive. |
| `tar -xjvf archive.tar.bz2` | Extract a bzip2-compressed TAR archive. |
| `gzip file` | Compress a file using gzip. |
| `gunzip file.gz` | Decompress a gzip file. |
| `bzip2 file` | Compress a file using bzip2. |
| `bunzip2 file.bz2` | Decompress a bzip2 file. |
| `zip -r archive.zip dir/` | Create a ZIP archive. |
| `unzip archive.zip` | Extract a ZIP archive. |
| `zipinfo archive.zip` | Display ZIP archive information. |
| `xz file` | Compress a file using xz. |
| `unxz file.xz` | Decompress an xz file. |

## 10. Users & Groups Commands-21

| Command | Description |
|---|---|
| `whoami` | Display current user. |
| `id username` | Display user and group IDs. |
| `who` | Display logged-in users. |
| `users` | Display logged-in usernames. |
| `useradd username` | Create a new user. |
| `useradd -m username` | Create a user with a home directory. |
| `adduser username` | Create a user using the interactive helper on supported distributions. |
| `passwd username` | Set or change a user's password. |
| `usermod -aG group user` | Add user to a supplementary group. |
| `usermod -s /bin/bash user` | Change user's login shell. |
| `usermod -l new old` | Rename a user account. |
| `userdel username` | Delete a user account. |
| `userdel -r username` | Delete a user and its home directory. |
| `groupadd groupname` | Create a group. |
| `groupdel groupname` | Delete a group. |
| `groupmod -n new old` | Rename a group. |
| `groups username` | Display groups of a user. |
| `getent passwd` | Display user account database entries. |
| `getent group` | Display group database entries. |
| `su - username` | Switch to another user. |
| `sudo -l` | List commands the current user can run with sudo. |

## 11. Package Management Commands

### A. APT – Ubuntu / Debian-10

| Command | Description |
|---|---|
| `sudo apt update` | Refresh package repository information. |
| `sudo apt upgrade` | Upgrade installed packages. |
| `sudo apt install nginx` | Install a package. |
| `sudo apt remove nginx` | Remove a package but keep configuration files where possible. |
| `sudo apt purge nginx` | Remove a package and its configuration files. |
| `sudo apt autoremove` | Remove unused dependency packages. |
| `apt search nginx` | Search for a package. |
| `apt show nginx` | Display package details. |
| `dpkg -l` | List installed Debian packages. |
| `dpkg -i package.deb` | Install a local Debian package. |

### B. DNF / YUM – RHEL / Fedora-11

| Command | Description |
|---|---|
| `sudo dnf check-update` | Check available package updates. |
| `sudo dnf upgrade` | Upgrade installed packages. |
| `sudo dnf install nginx` | Install a package. |
| `sudo dnf remove nginx` | Remove a package. |
| `sudo dnf search nginx` | Search for a package. |
| `sudo dnf info nginx` | Display package information. |
| `sudo dnf list installed` | List installed packages. |
| `sudo yum install nginx` | Install a package on YUM-based systems. |
| `sudo yum update` | Update installed packages on YUM-based systems. |
| `rpm -qa` | List installed RPM packages. |
| `rpm -ivh package.rpm` | Install a local RPM package. |

### C. Snap Package Manager-5

| Command | Description |
|---|---|
| `snap list` | List installed Snap packages. |
| `sudo snap install package` | Install a Snap package. |
| `sudo snap remove package` | Remove a Snap package. |
| `sudo snap refresh` | Update Snap packages. |
| `snap info package` | Display Snap package information. |

## 12. Other Useful Commands-38

| Command | Description |
|---|---|
| `echo "Hello"` | Print text to the terminal. |
| `history` | Display previously executed commands. |
| `history -c` | Clear current shell history in memory. |
| `clear` | Clear terminal screen. |
| `man ls` | Open the manual page for a command. |
| `command --help` | Display command help. |
| `alias ll='ls -la'` | Create a command shortcut. |
| `unalias ll` | Remove a command alias. |
| `env` | Display environment variables. |
| `printenv PATH` | Display the PATH environment variable. |
| `export VAR=value` | Set an environment variable for the shell and its child processes. |
| `which command` | Locate a command using PATH. |
| `type command` | Identify how the shell interprets a command. |
| `sleep 5` | Pause execution for five seconds. |
| `timeout 10 command` | Limit a command's execution time. |
| `date +%F` | Display date in YYYY-MM-DD format. |
| `cal` | Display a calendar. |
| `bc` | Open a command-line calculator. |
| `crontab -e` | Edit scheduled cron jobs. |
| `crontab -l` | List current user's cron jobs. |
| `at 10:00` | Schedule a one-time job (if at is installed). |
| `systemctl status nginx` | Check service status. |
| `sudo systemctl start nginx` | Start a service. |
| `sudo systemctl stop nginx` | Stop a service. |
| `sudo systemctl restart nginx` | Restart a service. |
| `sudo systemctl reload nginx` | Reload service configuration when supported. |
| `sudo systemctl enable nginx` | Enable service at boot. |
| `sudo systemctl disable nginx` | Disable service at boot. |
| `journalctl -u nginx` | View service logs. |
| `journalctl -u nginx -f` | Follow service logs continuously. |
| `mount` | Display mounted filesystems. |
| `sudo mount /dev/sdb1 /mnt` | Mount a filesystem. |
| `sudo umount /mnt` | Unmount a filesystem. |
| `fdisk -l` | Display disk partition information. |
| `findmnt` | Display mounted filesystems in a tree. |
| `sync` | Flush pending filesystem writes. |
| `reboot` | Restart the system. |
| `sudo shutdown -h now` | Shut down the system immediately. |

---

## 🔥 Bonus: Advanced Linux Commands for DevOps Engineers

| Command | Description |
|---|---|
| `awk '{print $1}' file` | Extract the first column from each line. |
| `sed 's/old/new/g' file` | Replace text in output. |
| `sed -i 's/old/new/g' file` | Replace text directly in a file. |
| `cut -d',' -f1 file.csv` | Extract the first CSV column. |
| `sort file \| uniq -c` | Count occurrences of sorted lines. |
| `grep -R "error" /var/log` | Search recursively for error messages. |
| `find /var/log -type f -mtime +30` | Find log files older than 30 days. |
| `xargs -0` | Process null-delimited input safely. |
| `lsof -i` | List network-related open files. |
| `fuser -n tcp 8080` | Identify processes using TCP port 8080. |
| `strace -p PID` | Trace system calls of a running process. |
| `watch -n 1 'df -h'` | Monitor disk usage every second. |
| `iostat -xz 1` | Monitor CPU and disk I/O statistics. |
| `iotop` | Monitor disk I/O by process. |
| `vmstat 1` | Monitor memory, CPU and process statistics. |
| `sar -u 1 5` | Collect CPU usage statistics (if sysstat is installed). |
| `ulimit -a` | Display shell resource limits. |
| `sysctl -a` | Display kernel parameters. |
| `dmesg -T` | Display kernel messages with readable timestamps. |
| `journalctl --since today` | Display today's system logs. |
| `openssl version` | Display OpenSSL version. |
| `openssl s_client -connect example.com:443` | Inspect a TLS connection. |
| `rsync -avz source/ user@host:/dest/` | Transfer and synchronize files over SSH. |
| `ssh-keygen -t ed25519` | Generate an SSH key pair. |
| `ssh-copy-id user@host` | Install your public SSH key on a remote host. |

---

## ⚠️ Important Safety Notes

- Always verify paths before running `rm -rf`.
- Avoid running unknown commands with `sudo`.
- Do not expose passwords, private keys or tokens in scripts.
- Check disk partitions before formatting or modifying them.
- Understand permissions before applying recursive `chmod` or `chown`.
- Test destructive commands in a lab environment first.

## 🎯 Learning Roadmap

1. Beginner: Navigation, Files, Viewing and Search.
2. Intermediate: Permissions, Users, Networking and System Information.
3. Advanced: Process Management, Storage, Package Management and Archiving.
4. DevOps Level: SSH, systemctl, journalctl, cron, awk, sed, rsync, curl and troubleshooting.

**Goal:** Master Linux commands to work confidently with servers, AWS EC2, Docker, Kubernetes and CI/CD pipelines.

⭐ Practice commands daily. Learn the syntax, understand the output and use them in real-world scenarios.
