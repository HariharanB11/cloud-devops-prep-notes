# Linux Administration – Complete Interview Preparation Notes
## Cloud | DevOps | SRE | Platform Engineering | Infrastructure Engineering

**Target experience:** 1–3 Years  
**Priority:** P1 – Essential  
**Learning approach:** Theory → Commands → Practical Labs → Interview Questions → Production Scenarios → Exercises

---

# Table of Contents

1. Linux Fundamentals
2. Linux Filesystem and File Management
3. Users, Groups and Permissions
4. Process and Service Management
5. Storage and Filesystem Management
6. Linux Networking
7. Logs and Troubleshooting
8. Advanced Linux Administration
9. Linux Performance Monitoring
10. Linux Production Troubleshooting Scenarios
11. Linux Interview Questions and Answers
12. Production-Based Scenario Interview Questions
13. Hands-on Linux Practical Exercises
14. Linux Troubleshooting Cheat Sheet
15. Linux Interview Revision Checklist

---

# 1. Linux Fundamentals

## 1.1 What is Linux?

Linux is an open-source, Unix-like operating system based on the Linux kernel.

It manages the hardware resources of a computer and provides an environment for applications and users to execute commands and perform operations.

Linux is widely used in:
- Cloud infrastructure.
- Web and application servers.
- Containers and Kubernetes.
- CI/CD pipelines.
- Database servers.
- Networking infrastructure.
- Production environments.
- Embedded systems.

**Why is Linux important for DevOps engineers?**

Most cloud-based workloads, Docker containers, Kubernetes worker nodes, CI/CD agents and production servers run Linux.

A DevOps engineer should understand how to:
- Manage Linux servers.
- Install and configure packages.
- Manage users and permissions.
- Monitor CPU, memory and disk.
- Troubleshoot application failures.
- Configure networking and SSH.
- Investigate system and application logs.
- Automate administrative tasks using Bash.

## 1.2 Linux Architecture

Linux architecture can be divided into five major components.

### 1. Hardware
Physical resources:
- CPU.
- RAM.
- Hard disk / SSD.
- Network interfaces.
- Peripheral devices.

### 2. Kernel

The kernel is the core component of Linux.

Responsibilities:
- Process management.
- Memory management.
- Device management.
- Filesystem management.
- Network management.
- System calls.
- Security and resource isolation.

The kernel acts as an interface between hardware and software.

### 3. Shell

The shell is a command interpreter that accepts user commands and communicates with the operating system.

Examples:
- Bash.
- Zsh.
- sh.
- Fish.

Example:

```bash
ls -l
```

The shell interprets the command and executes the appropriate program.

### 4. System Libraries

System libraries provide reusable functions that applications use to interact with the kernel.

Example: glibc on many Linux distributions.

### 5. User Applications

Examples:
- Nginx.
- Apache.
- Docker.
- Jenkins.
- MySQL.
- Python applications.
- Kubernetes components.

**Interview explanation:**

When a user executes a command, the shell interprets it and starts the required program. The program uses system libraries and system calls to request services from the kernel. The kernel manages hardware resources and returns the result.

## 1.3 Linux Distributions

A Linux distribution combines the Linux kernel with system utilities, package managers and other software.

| Distribution | Package manager | Common use |
|---|---|---|
| Ubuntu | apt | Cloud servers, development |
| Debian | apt | Stable servers |
| RHEL | dnf/yum | Enterprise infrastructure |
| CentOS Stream | dnf | Enterprise Linux development |
| Amazon Linux | dnf/yum, depending on version | AWS EC2 |
| Fedora | dnf | Development and testing |

Useful commands:

```bash
cat /etc/os-release
uname -a
uname -r
hostnamectl
```

- `cat /etc/os-release`: Displays distribution information.
- `uname -a`: Displays kernel and system information.
- `uname -r`: Displays kernel version.
- `hostnamectl`: Displays hostname and operating system information.

### apt vs yum vs dnf

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nginx
sudo apt remove nginx

# RHEL/Amazon Linux versions supporting dnf
sudo dnf install nginx
sudo dnf remove nginx

# Older RHEL-based systems
sudo yum install nginx
```

`apt update` refreshes the local package index. It does not upgrade installed packages.

`apt upgrade` installs available package upgrades.

## 1.4 Linux Boot Process

The Linux boot process describes how a Linux system starts and becomes ready to accept user requests.

### Boot sequence

1. BIOS/UEFI initializes hardware.
2. Bootloader (usually GRUB) loads the Linux kernel.
3. Kernel initializes CPU, memory, drivers and devices.
4. Kernel starts the initial userspace process, usually systemd.
5. systemd starts required services and targets.
6. Login prompt or graphical environment becomes available.

**Flow:**

```text
Power ON
   |
   v
BIOS / UEFI
   |
   v
GRUB Bootloader
   |
   v
Linux Kernel
   |
   v
initramfs / initrd
   |
   v
systemd (PID 1)
   |
   v
System Services
   |
   v
Login / Application Ready
```

### Important terms

**BIOS:** Firmware responsible for initializing hardware and starting the boot process.

**UEFI:** Modern firmware interface that replaces traditional BIOS functionality.

**GRUB:** Bootloader responsible for loading the selected operating system kernel.

**Kernel:** Initializes the operating system and manages hardware.

**initramfs:** Temporary initial filesystem used during early boot to load required drivers and locate the actual root filesystem.

**systemd:** System and service manager that starts and manages Linux services.

Useful commands:

```bash
systemctl get-default
systemctl list-units --type=target
systemd-analyze
systemd-analyze blame
journalctl -b
```

## 1.5 Shell Types

### Bash

Bash stands for Bourne Again Shell.

Commonly used for:
- Linux administration.
- Automation.
- Deployment scripts.
- CI/CD pipelines.

### sh

Traditional Bourne shell interface. `/bin/sh` may point to different shell implementations depending on the distribution.

### Zsh

An interactive shell with additional customization and productivity features.

Check the current shell:

```bash
echo $SHELL
echo $0
cat /etc/shells
```

## 1.6 Login Shell vs Non-login Shell

**Login shell:** A shell started as part of a login session. It reads login configuration files such as `/etc/profile` and the applicable user profile file.

**Non-login interactive shell:** A shell started within an existing session, commonly reading `~/.bashrc`.

Important files:

```text
/etc/profile
/etc/bash.bashrc
~/.profile
~/.bash_profile
~/.bashrc
```

Actual startup behavior depends on the shell and how it is invoked.

## 1.7 Environment Variables

Environment variables store configuration values accessible to processes.

Examples:

```bash
echo $HOME
echo $USER
echo $PATH
echo $SHELL
env
printenv
```

Create a variable:

```bash
NAME="Hariharan"
echo $NAME
```

Export a variable:

```bash
export APP_ENV=production
echo $APP_ENV
```

Difference:

```bash
NAME=Hariharan
```

This creates a shell variable.

```bash
export NAME=Hariharan
```

This makes the variable available to child processes.

Add a directory to PATH:

```bash
export PATH=$PATH:/opt/myapp/bin
```

For persistence, add the configuration to the appropriate shell startup file or service environment configuration.

**Interview question: What is PATH?**

PATH is an environment variable containing directories in which the shell searches for executable commands.

Check:

```bash
echo $PATH
```

## 1.8 Basic Help Commands

```bash
man ls
ls --help
info ls
which python3
type cd
history
```

Difference:

- `man`: Manual pages.
- `--help`: Command usage information.
- `info`: Detailed documentation for supported programs.
- `which`: Finds a command's executable path in PATH.
- `type`: Identifies whether a command is an alias, builtin, function or executable.
- `history`: Displays command history.

---

# 2. Linux Filesystem and File Management

## 2.1 Linux Directory Structure

Linux uses a hierarchical filesystem beginning with the root directory `/`.

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/etc` | System configuration files |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/var` | Variable data and logs |
| `/var/log` | System and application logs |
| `/tmp` | Temporary files |
| `/opt` | Optional third-party applications |
| `/usr` | User applications, libraries and shared resources |
| `/boot` | Bootloader and kernel files |
| `/dev` | Device files |
| `/proc` | Virtual filesystem exposing process and kernel information |
| `/sys` | Kernel and device information |
| `/mnt` | Temporary mount points |
| `/media` | Removable media mount points |

**Important interview point:**

`/proc` and `/sys` are virtual filesystems. They do not behave like ordinary storage directories.

Examples:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
ls /proc
ls /sys
```

## 2.2 Absolute and Relative Paths

Absolute path starts from `/`.

```bash
cd /var/log
```

Relative path is interpreted from the current working directory.

```bash
cd ../logs
```

Special directory references:

- `.`: Current directory.
- `..`: Parent directory.
- `~`: Current user's home directory.
- `/`: Root directory.

## 2.3 File Types

Identify file types:

```bash
ls -l
file filename
stat filename
```

Common file types:

| Symbol | File type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Socket |

## 2.4 Inodes

An inode is a filesystem data structure containing metadata about a file.

It stores information such as:
- File permissions.
- Owner and group.
- File size.
- Timestamps.
- Disk block references.
- Link count.

The filename itself is stored in its directory entry, not in the inode.

Check inode number:

```bash
ls -i filename
stat filename
```

Check inode usage:

```bash
df -i
```

**Interview question: Can a server run out of space even when disk space is available?**

Yes. It may run out of available inodes. Each file consumes an inode, so a large number of small files can exhaust inodes even when storage capacity remains.

## 2.5 Hard Links vs Symbolic Links

### Hard link

A hard link is another directory entry pointing to the same inode.

```bash
ln original.txt hardlink.txt
```

Characteristics:
- Shares the same inode.
- Data remains accessible through another hard link if one filename is deleted.
- Normally cannot link directories.
- Cannot cross filesystem boundaries.

### Symbolic link

A symbolic link stores a path to another file or directory.

```bash
ln -s original.txt softlink.txt
```

Characteristics:
- Has a separate inode.
- Can point to directories.
- Can cross filesystem boundaries.
- Can become broken if the target is deleted or moved.

Compare:

```bash
ls -li
```

## 2.6 File and Directory Commands

### Navigation

```bash
pwd
ls
ls -l
ls -la
cd /var/log
cd ..
cd ~
```

### Create files and directories

```bash
touch app.log
mkdir project
mkdir -p project/logs/archive
```

### Copy, move and delete

```bash
cp source.txt destination.txt
cp -r directory1 directory2
mv oldname.txt newname.txt
rm filename.txt
rm -r directory
```

**Warning:** `rm -rf` is destructive. Verify the target path before executing it, particularly in production.

### View files

```bash
cat file.txt
less file.txt
more file.txt
head -n 10 file.txt
tail -n 20 file.txt
tail -f /var/log/syslog
```

Follow a log:

```bash
tail -f application.log
```

Follow multiple log files:

```bash
tail -f app.log error.log
```

## 2.7 Search Files

### find

Find files by name:

```bash
find /var/log -name "*.log"
```

Find files modified in the last 24 hours:

```bash
find /var/log -type f -mtime -1
```

Find files larger than 100 MB:

```bash
find /var/log -type f -size +100M
```

Find files owned by a user:

```bash
find /opt -user ubuntu
```

Find and inspect files safely:

```bash
find /var/log -type f -name "*.log" -size +100M -print
```

### locate

```bash
locate nginx.conf
```

`locate` uses an indexed database, so results may not include recently created files until the database is updated.

## 2.8 grep, awk, sed and Text Processing

These commands are extremely important for DevOps engineers.

### grep

Search for a string:

```bash
grep "ERROR" app.log
```

Case-insensitive search:

```bash
grep -i "error" app.log
```

Show line numbers:

```bash
grep -n "ERROR" app.log
```

Recursive search:

```bash
grep -r "database" /opt/myapp/
```

Show matching lines with context:

```bash
grep -C 3 "ERROR" app.log
```

### awk

`awk` is a text-processing tool that works with records and fields.

Example:

```bash
awk '{print $1}' access.log
```

Print the first column.

```bash
awk '{print $1, $7}' access.log
```

Print the first and seventh columns.

Calculate total of a numeric column:

```bash
awk '{sum += $1} END {print sum}' numbers.txt
```

### sed

`sed` is a stream editor used to transform text.

Replace a word:

```bash
sed 's/old/new/g' file.txt
```

Save changes in place:

```bash
sed -i 's/old/new/g' file.txt
```

Print specific lines:

```bash
sed -n '10,20p' file.txt
```

### cut

```bash
cut -d: -f1 /etc/passwd
```

Extract the first colon-separated field.

### sort and uniq

```bash
sort names.txt
sort names.txt | uniq
sort names.txt | uniq -c
```

### tr

```bash
echo "hello" | tr 'a-z' 'A-Z'
```

### xargs

```bash
cat files.txt | xargs rm -i
```

`xargs` passes input as arguments to another command. Use care with destructive commands.

## 2.9 Pipes and Redirection

### Pipe

A pipe passes the standard output of one command as standard input to another.

```bash
ps aux | grep nginx
```

### Output redirection

```bash
echo "Application started" > app.log
```

Overwrites the file.

```bash
echo "New log entry" >> app.log
```

Appends to the file.

### Error redirection

```bash
command 2> error.log
```

### Redirect both output and errors

```bash
command > output.log 2>&1
```

### Discard output

```bash
command > /dev/null 2>&1
```

Standard streams:

| Stream | File descriptor |
|---|---|
| Standard input | 0 |
| Standard output | 1 |
| Standard error | 2 |

## 2.10 Compression and Archiving

### tar

Create an archive:

```bash
tar -cvf backup.tar /opt/myapp
```

Extract an archive:

```bash
tar -xvf backup.tar
```

Create a gzip-compressed archive:

```bash
tar -czvf backup.tar.gz /opt/myapp
```

Extract:

```bash
tar -xzvf backup.tar.gz
```

List archive contents:

```bash
tar -tzvf backup.tar.gz
```

### gzip

```bash
gzip app.log
gunzip app.log.gz
```

### zip

```bash
zip -r backup.zip myapp/
unzip backup.zip
```

**Interview question: Difference between tar and gzip?**

`tar` combines files and directories into an archive. `gzip` compresses data. They are frequently combined to create `.tar.gz` files.

---

# 3. Users, Groups and Permissions

## 3.1 Linux Users

Linux is a multi-user operating system.

Every user has a unique UID (User ID), and users may belong to one or more groups.

Types:
- Root user.
- System users.
- Regular users.

Check current user:

```bash
whoami
id
who
w
```

View user information:

```bash
cat /etc/passwd
```

Example:

```text
hariharan:x:1001:1001:Hariharan:/home/hariharan:/bin/bash
```

Fields:

1. Username.
2. Password placeholder.
3. UID.
4. Primary GID.
5. User information.
6. Home directory.
7. Login shell.

## 3.2 Password File

```bash
sudo cat /etc/shadow
```

Contains password hashes and password-aging information.

It is normally readable only by privileged users.

Never expose password hashes or authentication secrets in logs or shared files.

## 3.3 Group Management

View groups:

```bash
cat /etc/group
groups
id username
```

Create a user:

```bash
sudo useradd -m hari
sudo passwd hari
```

Create a group:

```bash
sudo groupadd developers
```

Add user to group:

```bash
sudo usermod -aG developers hari
```

**Important:** `-aG` appends the supplementary group. Omitting `-a` can replace existing supplementary group memberships.

Change login shell:

```bash
sudo usermod -s /bin/bash hari
```

Delete a user:

```bash
sudo userdel hari
```

Delete user and home directory:

```bash
sudo userdel -r hari
```

Use the destructive option only after checking ownership and data-retention requirements.

## 3.4 Linux File Permissions

Linux permissions determine who can read, modify or execute a file.

Three permission categories:

- User/owner (u).
- Group (g).
- Others (o).

Three permission types:

| Permission | Meaning | Numeric value |
|---|---|---|
| Read (r) | Read file contents / list directory entries | 4 |
| Write (w) | Modify file / create or delete directory entries | 2 |
| Execute (x) | Execute file / traverse directory | 1 |

Example:

```bash
ls -l script.sh
```

Output:

```text
-rwxr-xr-- 1 hari developers 1200 Nov 5 script.sh
```

Interpretation:

- Owner: read, write, execute.
- Group: read, execute.
- Others: read only.

## 3.5 chmod

Change permissions using numeric mode:

```bash
chmod 755 script.sh
chmod 644 config.txt
chmod 700 private.sh
```

Meaning:

| Permission | Meaning |
|---|---|
| 777 | Everyone has full permissions |
| 755 | Owner full; group and others read/execute |
| 750 | Owner full; group read/execute; others none |
| 700 | Owner full only |
| 644 | Owner read/write; others read |
| 600 | Owner read/write only |
| 400 | Owner read only |

Symbolic permissions:

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod o-r file.txt
chmod u=rw,g=r,o= file.txt
```

Recursive permissions:

```bash
chmod -R 755 directory/
```

Be careful with recursive permission changes on application and system directories. Files and directories often need different permissions.

## 3.6 chown and chgrp

Change ownership:

```bash
sudo chown hari file.txt
```

Change owner and group:

```bash
sudo chown hari:developers file.txt
```

Recursive ownership:

```bash
sudo chown -R hari:developers /opt/myapp
```

Change group:

```bash
sudo chgrp developers file.txt
```

## 3.7 SUID, SGID and Sticky Bit

### SUID

When set on an executable file, it normally runs with the effective UID of the file owner.

Numeric value: 4.

```bash
chmod 4755 file
```

Example: `/usr/bin/passwd` commonly uses SUID so users can update their passwords through privileged operations.

### SGID

On executables, SGID sets the effective group to the file's group. On directories, new entries generally inherit the directory's group.

Numeric value: 2.

```bash
chmod 2755 shared_directory
```

Useful for shared team directories.

### Sticky bit

On a shared writable directory, it restricts deletion or renaming of entries to the file owner, directory owner or a privileged process.

Numeric value: 1.

```bash
chmod 1777 shared_directory
```

Example: `/tmp`.

## 3.8 sudo and visudo

`sudo` allows an authorized user to execute commands with elevated privileges.

```bash
sudo systemctl restart nginx
sudo -l
```

Edit sudoers:

```bash
sudo visudo
```

`visudo` validates syntax before saving changes, reducing the risk of breaking sudo access.

Example sudoers entry:

```text
hari ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
```

Grant only the minimum required permissions.

## 3.9 ACL – Access Control Lists

ACLs allow permissions to be granted to additional users and groups beyond the standard owner/group/others model.

Check ACL:

```bash
getfacl file.txt
```

Grant user read/write access:

```bash
setfacl -m u:hari:rw file.txt
```

Grant group access:

```bash
setfacl -m g:developers:rwx directory/
```

Remove an ACL:

```bash
setfacl -x u:hari file.txt
```

Remove all ACL entries:

```bash
setfacl -b file.txt
```

**Interview question: chmod vs ACL?**

`chmod` controls the traditional owner, group and others permission classes. ACLs allow more granular access for additional individual users and groups.

---

# 4. Process and Service Management

## 4.1 What is a Process?

A process is an instance of a running program.

Each process has a Process ID (PID).

Examples:
- Nginx process.
- Jenkins process.
- Python application.
- Docker daemon.

View processes:

```bash
ps aux
ps -ef
```

Find a process:

```bash
pgrep nginx
ps aux | grep nginx
```

## 4.2 Process vs Thread

**Process:** An executing program with its own virtual address space and process resources.

**Thread:** An execution unit within a process. Threads normally share the process address space and many resources.

Example:

A web server process may use multiple threads to handle concurrent requests.

## 4.3 Foreground and Background Processes

Foreground:

```bash
sleep 100
```

Run in background:

```bash
sleep 100 &
```

Check jobs:

```bash
jobs
```

Move a stopped job to background:

```bash
bg
```

Bring job to foreground:

```bash
fg
```

Run a command immune to terminal hangup:

```bash
nohup python3 app.py > app.log 2>&1 &
```

For long-running production applications, use a proper service manager such as systemd instead of relying on `nohup`.

## 4.4 Process States

Common Linux process states:

| State | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep, often waiting for I/O |
| T | Stopped or traced |
| Z | Zombie |
| I | Idle kernel thread |

Check:

```bash
ps -eo pid,ppid,stat,cmd
```

## 4.5 Zombie Process

A zombie process has completed execution, but its parent has not yet collected its exit status using `wait()` or an equivalent mechanism.

It appears with state `Z`.

Identify:

```bash
ps aux | awk '$8 ~ /Z/'
```

A zombie no longer executes and does not consume normal process memory, but it occupies a process-table entry.

**How to resolve?**

Investigate the parent process. Correct the parent application so it reaps child processes. Restarting or terminating the parent may allow the child to be adopted and reaped, but assess application impact first.

## 4.6 Orphan Process

An orphan is a process whose parent has exited while the child is still running.

It is generally adopted by an appropriate system process, commonly PID 1 or a configured subreaper.

## 4.7 Signals

Signals communicate events to processes.

| Signal | Number | Meaning |
|---|---:|---|
| SIGTERM | 15 | Request graceful termination |
| SIGKILL | 9 | Force termination |
| SIGINT | 2 | Interrupt |
| SIGHUP | 1 | Hangup |
| SIGSTOP | 19 on common Linux architectures | Stop process |
| SIGCONT | 18 on common Linux architectures | Continue process |

Examples:

```bash
kill -15 1234
kill -9 1234
kill -HUP 1234
```

**Important interview point:**

Always try graceful termination with SIGTERM first. Use SIGKILL only when necessary because the process cannot catch it or perform cleanup.

## 4.8 CPU and Memory Monitoring

```bash
top
free -h
vmstat 1
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

Find top CPU processes:

```bash
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head
```

Find top memory processes:

```bash
ps -eo pid,comm,%mem,rss --sort=-rss | head
```

## 4.9 systemd and systemctl

`systemd` is a system and service manager commonly used by modern Linux distributions.

Manage services:

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl status nginx
```

Enable service at boot:

```bash
sudo systemctl enable nginx
```

Disable service at boot:

```bash
sudo systemctl disable nginx
```

Enable and start:

```bash
sudo systemctl enable --now nginx
```

Check whether enabled:

```bash
systemctl is-enabled nginx
```

List services:

```bash
systemctl list-units --type=service
systemctl list-unit-files --type=service
```

### Restart vs Reload

- Restart stops and starts a service. It may interrupt active connections.
- Reload asks a service to reread its configuration, usually without a full process restart, if supported.

Validate Nginx configuration before reloading:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 4.10 systemd Service Units

Example:

```ini
[Unit]
Description=My Python Application
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Save as:

```text
/etc/systemd/system/myapp.service
```

Load the unit:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
```

View service logs:

```bash
journalctl -u myapp
journalctl -u myapp -f
```

## 4.11 Cron Jobs

Cron schedules recurring tasks.

Edit current user's crontab:

```bash
crontab -e
```

View:

```bash
crontab -l
```

Cron format:

```text
* * * * * command
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

Examples:

Every minute:

```cron
* * * * * /opt/scripts/check.sh
```

Every day at 2 AM:

```cron
0 2 * * * /opt/scripts/backup.sh
```

Every Sunday at 3 AM:

```cron
0 3 * * 0 /opt/scripts/backup.sh
```

Every five minutes:

```cron
*/5 * * * * /opt/scripts/healthcheck.sh
```

### Cron troubleshooting

Check:
- Cron service status.
- Crontab syntax.
- Script executable permission.
- Absolute paths.
- Environment variables.
- File ownership.
- Script output and error logs.

Cron normally has a limited environment. Do not assume it inherits the same PATH and shell environment as an interactive terminal.

---

# 5. Storage and Filesystem Management

## 5.1 Disk and Partition Basics

A disk can be divided into partitions. A filesystem is created on a partition or another block device so that files can be stored and accessed.

Common filesystems:
- ext4.
- XFS.
- Btrfs.
- FAT32.
- NTFS.

Useful commands:

```bash
lsblk
blkid
sudo fdisk -l
df -h
```

## 5.2 Disk Usage

Check mounted filesystem usage:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Check directory usage:

```bash
du -sh /var/log
du -sh /opt/*
```

Find large files:

```bash
sudo find / -xdev -type f -size +500M -print 2>/dev/null
```

Sort directory sizes:

```bash
du -ah /var/log | sort -rh | head -20
```

**Difference between df and du:**

- `df` reports filesystem-level space usage.
- `du` estimates the space used by files and directories.

## 5.3 Mount and Unmount

View mounts:

```bash
mount
findmnt
```

Mount:

```bash
sudo mount /dev/sdb1 /mnt/data
```

Unmount:

```bash
sudo umount /mnt/data
```

Before unmounting, check whether processes are using the mount:

```bash
sudo lsof +f -- /mnt/data
```

## 5.4 /etc/fstab

`/etc/fstab` defines filesystems to be mounted automatically, including at boot.

Example:

```text
UUID=xxxx-xxxx /data ext4 defaults,nofail 0 2
```

Fields:
1. Device or UUID.
2. Mount point.
3. Filesystem type.
4. Mount options.
5. Dump setting.
6. Filesystem check order.

Use UUIDs where appropriate because device names such as `/dev/sdb1` can change.

**Production caution:** Incorrect fstab entries can cause boot or mount problems. Validate changes carefully.

Useful commands:

```bash
sudo findmnt --verify
sudo mount -a
```

Run `mount -a` after reviewing the configuration, and ensure important data is backed up.

## 5.5 LVM – Logical Volume Management

LVM provides flexible storage management.

Three main components:

**PV – Physical Volume**

A physical disk or partition initialized for LVM.

**VG – Volume Group**

A storage pool made from one or more physical volumes.

**LV – Logical Volume**

A logical storage volume allocated from a volume group.

Architecture:

```text
Physical Disk / Partition
          |
          v
     Physical Volume
          |
          v
      Volume Group
          |
          v
     Logical Volume
          |
          v
      Filesystem
          |
          v
       Mount Point
```

Useful commands:

```bash
sudo pvs
sudo vgs
sudo lvs
lsblk
```

Typical workflow:

```bash
sudo pvcreate /dev/sdb
sudo vgcreate vgdata /dev/sdb
sudo lvcreate -L 10G -n lvdata vgdata
sudo mkfs.ext4 /dev/vgdata/lvdata
sudo mkdir -p /data
sudo mount /dev/vgdata/lvdata /data
```

Extend a logical volume:

```bash
sudo lvextend -L +5G /dev/vgdata/lvdata
```

For ext4, grow the filesystem:

```bash
sudo resize2fs /dev/vgdata/lvdata
```

For XFS, grow the mounted filesystem:

```bash
sudo xfs_growfs /data
```

**Important:** Verify available volume-group capacity, filesystem type, backups and correct device names before modifying production storage.

## 5.6 Inode Exhaustion

Symptoms:
- Disk space appears available.
- File creation fails.
- Error: `No space left on device`.

Check:

```bash
df -i
```

Investigate directories with too many small files:

```bash
sudo find /var -xdev -type f | cut -d/ -f1-3 | sort | uniq -c | sort -rn | head
```

Remediation:
- Identify the directory responsible.
- Check temporary files and application caches.
- Clean only confirmed disposable files.
- Fix the application generating excessive files.
- Consider a filesystem redesign if inode capacity is insufficient.

## 5.7 Swap Memory

Swap is disk space used as backing storage for memory pages.

Check:

```bash
free -h
swapon --show
cat /proc/swaps
```

Linux may use swap even when some RAM is available. Swap usage alone does not prove memory pressure.

Investigate:
- Available memory.
- Swap-in and swap-out activity.
- Application memory usage.
- OOM events.
- System responsiveness.

## 5.8 NFS Basics

NFS (Network File System) allows a client to access files exported by another server over a network.

Common use cases:
- Shared application files.
- Shared build storage.
- Centralized backups.
- Shared infrastructure data.

Useful commands:

```bash
showmount -e server-ip
mount -t nfs server-ip:/export /mnt/shared
findmnt
```

Troubleshoot:
- Network connectivity.
- DNS.
- NFS server status.
- Export permissions.
- Firewall ports.
- Client mount configuration.

---

# 6. Linux Networking

## 6.1 Networking Fundamentals

Important networking concepts:

**IP address:** Identifies a network interface.

**Subnet mask/CIDR:** Defines the network portion of an IP address.

**Default gateway:** Router used to reach destinations outside the local subnet.

**DNS:** Resolves domain names into IP addresses.

**TCP:** Connection-oriented transport protocol.

**UDP:** Connectionless transport protocol.

**Port:** Identifies a service or application endpoint on a host.

Common ports:

| Port | Protocol / Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 8080 | Common alternative HTTP/application port |
| 9090 | Common Prometheus port |
| 3000 | Common Grafana/development port |

Ports are conventions; actual services can use different ports.

## 6.2 Network Interface Commands

```bash
ip addr
ip link
ip route
hostname -I
```

Show interfaces:

```bash
ip link show
```

Show routing table:

```bash
ip route show
```

Find default gateway:

```bash
ip route | grep default
```

## 6.3 Ping

Test basic IP connectivity:

```bash
ping 8.8.8.8
```

Test a hostname:

```bash
ping google.com
```

Interpretation:
- IP works but hostname fails: investigate DNS.
- Both fail: investigate network connectivity, routing, firewall or ICMP restrictions.
- Ping succeeds but application fails: test the application port and protocol.

**Important:** Ping uses ICMP. A blocked ICMP request does not necessarily mean a server or application is unavailable.

## 6.4 traceroute

Identify the network path:

```bash
traceroute google.com
```

Alternative:

```bash
tracepath google.com
```

Some networks block traceroute probes or hide intermediate hops, so missing hops do not automatically indicate a failure.

## 6.5 ss and netstat

`ss` displays socket information.

```bash
ss -tulnp
```

Options:
- `-t`: TCP.
- `-u`: UDP.
- `-l`: Listening sockets.
- `-n`: Numeric addresses and ports.
- `-p`: Process information, where permissions allow.

Check a specific port:

```bash
sudo ss -tulnp | grep :8080
```

Legacy command:

```bash
sudo netstat -tulnp
```

## 6.6 lsof

Find which process is using a port:

```bash
sudo lsof -i :8080
```

Find open files for a process:

```bash
sudo lsof -p 1234
```

Find deleted but still open files:

```bash
sudo lsof +L1
```

This is useful when `df` reports high disk usage but `du` cannot account for the space.

## 6.7 curl and wget

Test an HTTP endpoint:

```bash
curl http://localhost:8080
```

Show response headers:

```bash
curl -I https://example.com
```

Verbose troubleshooting:

```bash
curl -v https://example.com
```

Show DNS resolution and connection details:

```bash
curl -v --connect-timeout 5 https://example.com
```

Download a file:

```bash
wget https://example.com/file.zip
```

## 6.8 nc and telnet

Test TCP port connectivity:

```bash
nc -zv server-ip 3306
```

Alternative:

```bash
telnet server-ip 3306
```

A successful TCP connection proves that the connection was established. It does not prove that the database is healthy or that authentication works.

## 6.9 DNS Troubleshooting

DNS translates domain names into IP addresses.

Useful commands:

```bash
dig example.com
dig A example.com
dig AAAA example.com
nslookup example.com
host example.com
```

Check resolver configuration:

```bash
cat /etc/resolv.conf
```

Check hosts file:

```bash
cat /etc/hosts
```

Troubleshooting sequence:

```bash
getent hosts example.com
dig example.com
ping <resolved-ip>
curl -v https://example.com
```

Investigate:
- Resolver configuration.
- DNS server availability.
- Search domains.
- DNS records.
- Network connectivity.
- Firewall restrictions.
- DNS caching.

## 6.10 SSH

SSH provides encrypted remote access.

Connect:

```bash
ssh username@server-ip
```

Connect using a specific private key:

```bash
ssh -i ~/.ssh/id_rsa username@server-ip
```

Copy files:

```bash
scp file.txt username@server-ip:/tmp/
```

Copy directories:

```bash
scp -r project/ username@server-ip:/opt/
```

Use rsync:

```bash
rsync -avz project/ username@server-ip:/opt/project/
```

Debug SSH:

```bash
ssh -vvv username@server-ip
```

Check SSH service:

```bash
sudo systemctl status ssh
```

On some distributions the service is named `sshd`.

Check configuration:

```bash
sudo sshd -t
sudo sshd -T
```

Check logs:

```bash
sudo journalctl -u ssh
sudo journalctl -u sshd
```

### SSH authentication problems

Common reasons:
- Incorrect username.
- Wrong private key.
- Incorrect private key permissions.
- Public key missing from `authorized_keys`.
- Incorrect ownership or permissions of `.ssh`.
- SSH server configuration restrictions.
- Firewall or security group restrictions.
- Fail2ban or other access controls.

Typical permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_rsa
```

Never share private SSH keys.

## 6.11 Firewall

A firewall controls network traffic based on configured rules.

### UFW

```bash
sudo ufw status
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw deny 8080/tcp
sudo ufw enable
```

Before enabling a firewall on a remote server, ensure SSH access is allowed to avoid locking yourself out.

### firewalld

```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
```

### iptables

```bash
sudo iptables -L -n -v
```

### nftables

```bash
sudo nft list ruleset
```

Modern distributions may use nftables directly or as the underlying framework for compatibility tools.

---

# 7. Logs and Troubleshooting

## 7.1 Linux Logs

Logs provide information about system activity, errors, authentication, applications and services.

Common locations:

| Log | Purpose |
|---|---|
| `/var/log/syslog` | General system logs on Debian/Ubuntu |
| `/var/log/messages` | General system logs on many RHEL-based systems |
| `/var/log/auth.log` | Authentication logs on Debian/Ubuntu |
| `/var/log/secure` | Authentication logs on many RHEL-based systems |
| `/var/log/kern.log` | Kernel logs on some distributions |
| `/var/log/nginx/` | Nginx access and error logs |
| `/var/log/apache2/` | Apache logs on Debian/Ubuntu |
| `/var/log/httpd/` | Apache logs on RHEL-based systems |

Actual locations depend on distribution and logging configuration.

## 7.2 journalctl

Read system journal:

```bash
journalctl
```

View latest logs:

```bash
journalctl -n 100
```

Follow logs:

```bash
journalctl -f
```

View logs for a service:

```bash
journalctl -u nginx
```

View logs since a time:

```bash
journalctl --since "1 hour ago"
```

View logs from the current boot:

```bash
journalctl -b
```

View previous boot:

```bash
journalctl -b -1
```

View errors:

```bash
journalctl -p err
```

## 7.3 dmesg

Displays kernel ring-buffer messages.

```bash
dmesg
dmesg -T
dmesg -T | tail -50
```

Useful for investigating:
- Hardware problems.
- Driver errors.
- Kernel events.
- Filesystem issues.
- OOM killer events.

On systems using journal, kernel logs can also be accessed with:

```bash
journalctl -k
```

## 7.4 Log Rotation

Log rotation prevents log files from consuming unlimited disk space.

Tool: `logrotate`.

Configuration:

```bash
cat /etc/logrotate.conf
ls /etc/logrotate.d/
```

Example:

```text
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 0640 appuser appgroup
}
```

Meaning:
- `daily`: Rotate daily.
- `rotate 7`: Retain seven rotated files.
- `compress`: Compress old logs.
- `missingok`: Do not fail if the file is missing.
- `notifempty`: Do not rotate empty files.
- `create`: Create a new file with specified permissions and ownership.

Test configuration:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Force rotation only when appropriate:

```bash
sudo logrotate -f /etc/logrotate.conf
```

## 7.5 OOM Killer

OOM stands for Out Of Memory.

When the kernel cannot satisfy memory allocation requirements under memory pressure, the OOM killer may terminate processes to protect the system.

Check:

```bash
free -h
dmesg -T | grep -i -E 'oom|killed process'
journalctl -k | grep -i oom
```

Investigate:
- Memory utilization.
- Process RSS.
- Memory growth over time.
- Container memory limits.
- Application leaks.
- Kernel OOM logs.

Remediation:
- Identify the memory-consuming process.
- Check application memory behavior.
- Review memory limits.
- Optimize application memory usage.
- Scale resources if justified.
- Restart the affected service only after understanding the impact.

---

# 8. Advanced Linux Administration

## 8.1 Kernel Modules

Kernel modules extend kernel functionality, often for device drivers or filesystem support.

List modules:

```bash
lsmod
```

Show module information:

```bash
modinfo module_name
```

Load module:

```bash
sudo modprobe module_name
```

Remove module:

```bash
sudo modprobe -r module_name
```

Do not remove a production module without understanding its dependencies and impact.

## 8.2 /proc and /sys

`/proc` exposes process and kernel information.

Examples:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/loadavg
cat /proc/uptime
```

Process information:

```bash
ls /proc/<PID>/
cat /proc/<PID>/status
```

`/sys` exposes kernel, device and driver information.

```bash
ls /sys
```

## 8.3 File Descriptors

A file descriptor is a process-specific integer handle representing an open file, socket, pipe or other I/O resource.

Common descriptors:
- 0: stdin.
- 1: stdout.
- 2: stderr.

Check a process's file descriptors:

```bash
ls -l /proc/<PID>/fd
```

Check limits:

```bash
ulimit -n
```

Find system-wide file handles:

```bash
cat /proc/sys/fs/file-nr
cat /proc/sys/fs/file-max
```

## 8.4 ulimit

`ulimit` displays or modifies resource limits for the current shell and its child processes.

Check limits:

```bash
ulimit -a
ulimit -n
```

Set soft open-file limit for current shell:

```bash
ulimit -n 65535
```

For persistent service limits, configure systemd or the relevant PAM limits configuration as appropriate.

## 8.5 sysctl

`sysctl` manages kernel parameters.

View all parameters:

```bash
sysctl -a
```

View one parameter:

```bash
sysctl net.ipv4.ip_forward
```

Temporarily change:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persistent configuration:

```text
/etc/sysctl.d/99-custom.conf
```

Example:

```text
net.ipv4.ip_forward = 1
```

Apply:

```bash
sudo sysctl --system
```

Do not change kernel parameters in production without understanding security and networking implications.

## 8.6 cgroups

Control groups (cgroups) allow Linux to account for and control resources used by groups of processes.

Resources include:
- CPU.
- Memory.
- I/O.
- Process counts.

They are fundamental to container resource management.

Example:

Docker and Kubernetes use cgroups to enforce container resource limits.

**Interview explanation:**

Namespaces isolate what a process can see, while cgroups control and account for how much of certain resources a process group can use.

## 8.7 Linux Namespaces

Namespaces isolate system resources for processes.

Important types:
- PID namespace: Process IDs.
- Network namespace: Network interfaces and routing.
- Mount namespace: Mount points.
- UTS namespace: Hostname and domain name.
- IPC namespace: Inter-process communication.
- User namespace: User and group ID mappings.
- Cgroup namespace: Cgroup view.

Namespaces are a core foundation of container isolation.

## 8.8 SELinux

SELinux provides mandatory access control.

It enforces security policies beyond traditional Linux permissions.

Check:

```bash
getenforce
sestatus
```

Modes:
- Enforcing.
- Permissive.
- Disabled.

Check security context:

```bash
ls -Z
```

SELinux troubleshooting may involve:
- Incorrect file contexts.
- Denied access.
- Incorrect policy.
- Service configuration.

Check audit logs:

```bash
sudo ausearch -m AVC -ts recent
```

Do not disable SELinux as the default solution. Identify and correct the policy or labeling problem.

## 8.9 AppArmor

AppArmor is a Linux security module that enforces application-specific access-control profiles.

Check:

```bash
sudo aa-status
```

It is commonly used on Ubuntu systems.

SELinux and AppArmor are both mandatory access-control frameworks, but they use different policy models and tooling.

---

# 9. Linux Performance Monitoring

## 9.1 CPU Troubleshooting

Check CPU usage:

```bash
top
htop
mpstat 1
```

Find top CPU processes:

```bash
ps aux --sort=-%cpu | head
```

Important CPU metrics:
- User CPU time.
- System CPU time.
- Idle CPU.
- I/O wait.
- Steal time.
- Load average.

## 9.2 Load Average

Check:

```bash
uptime
cat /proc/loadavg
```

Load average represents the average number of tasks that are runnable or in uninterruptible sleep over periods of 1, 5 and 15 minutes.

It is not simply CPU utilization.

Interpretation must consider the number of CPU cores and whether tasks are waiting on I/O.

For example, a load average of 8 on a four-vCPU system deserves investigation, but it does not automatically mean CPU usage is 100%.

## 9.3 Memory Troubleshooting

```bash
free -h
vmstat 1
top
ps aux --sort=-%mem | head
```

Important memory terms:

**Total:** Total recognized physical memory.

**Used:** Memory currently in use according to the tool's accounting.

**Available:** Estimated memory available for new applications without swapping.

**Cache/buffers:** Memory used for caching and buffering, much of which can be reclaimed.

Linux intentionally uses available RAM for caching. High `used` memory alone does not necessarily indicate a problem.

## 9.4 Disk I/O Troubleshooting

```bash
iostat -xz 1
iotop
vmstat 1
```

Important metrics:
- IOPS.
- Throughput.
- Read/write latency.
- Queue depth.
- I/O wait.
- Device utilization.

Investigate high disk latency and application response times together.

## 9.5 Network Performance

```bash
ip -s link
ss -s
sar -n DEV 1
```

Useful tools:
- `iftop`.
- `nload`.
- `tcpdump`.
- `mtr`.
- `iperf3`.

Packet capture example:

```bash
sudo tcpdump -i eth0 port 443
```

Use an interface name that actually exists on the system.

## 9.6 strace

`strace` traces system calls and signals made by a process.

```bash
strace -p <PID>
```

Trace command execution:

```bash
strace ls
```

Useful when diagnosing:
- Missing files.
- Permission problems.
- Failed system calls.
- Network connection errors.
- Application hangs.

Tracing production processes can create overhead and expose sensitive data. Use selectively.

---

# 10. Linux Production Troubleshooting Scenarios

Use this standard investigation method for every incident:

1. Understand the impact and symptoms.
2. Check whether the host is reachable.
3. Check the affected service.
4. Check CPU, memory and disk.
5. Check listening ports and connectivity.
6. Inspect application and system logs.
7. Identify the root cause.
8. Apply the safest corrective action.
9. Verify service recovery.
10. Document the RCA and preventive actions.

## Scenario 1: Server is not reachable through SSH

**Symptoms:**
- SSH connection timeout.
- Connection refused.
- Authentication failure.

**Investigation:**

From the client:

```bash
ping server-ip
nc -zv server-ip 22
ssh -vvv user@server-ip
```

If console access is available on the server:

```bash
sudo systemctl status ssh
sudo systemctl status sshd
sudo ss -tulnp | grep :22
sudo journalctl -u ssh -n 100
```

Check:
- Server state.
- IP address.
- Routing.
- Firewall.
- Cloud security groups and network ACLs, if applicable.
- SSH service.
- Authentication configuration.

**Possible root causes:**
- SSH daemon stopped.
- Port 22 blocked.
- Wrong username or key.
- Incorrect permissions.
- Network routing failure.

**Remediation:**

```bash
sudo systemctl restart ssh
```

Use the actual service name for the distribution.

**Verification:**

```bash
sudo systemctl status ssh
sudo ss -tulnp | grep :22
```

Retest from the client.

## Scenario 2: Disk usage reaches 100%

**Symptoms:**
- Application writes fail.
- Logs stop updating.
- Database operations fail.
- `No space left on device`.

**Investigation:**

```bash
df -h
df -i
sudo du -xhd1 /var | sort -h
sudo find /var -xdev -type f -size +500M -ls
```

Check deleted open files:

```bash
sudo lsof +L1
```

**Possible causes:**
- Application logs growing continuously.
- Old backups.
- Temporary files.
- Container logs.
- Database files.
- Deleted files still held open by a process.

**Remediation:**

1. Identify the actual disk consumer.
2. Confirm whether files are disposable.
3. Archive or remove only approved files.
4. Configure log rotation.
5. Expand storage if required.
6. Fix the application or process generating excessive data.

**Verification:**

```bash
df -h
```

Test the affected application and confirm that writes succeed.

Never delete database files or active application data simply to free disk space.

## Scenario 3: Inodes are exhausted

**Investigation:**

```bash
df -i
sudo find /var -xdev -type f | wc -l
```

Locate directories generating excessive files.

**Root cause examples:**
- Application creating many small temporary files.
- Cache files not being removed.
- Excessive session files.

**Remediation:**
- Identify and safely clean unnecessary files.
- Fix application cleanup logic.
- Configure retention policies.

**Verification:**

```bash
df -i
touch /var/tmp/test-file
rm /var/tmp/test-file
```

## Scenario 4: CPU utilization is 100%

**Investigation:**

```bash
top
ps aux --sort=-%cpu | head
pidstat 1
uptime
```

Check logs:

```bash
journalctl --since "30 minutes ago"
```

**Possible causes:**
- Infinite loop.
- Excessive traffic.
- Background jobs.
- Resource-intensive application queries.
- Malware or unexpected process.
- Misconfigured application workers.

**Remediation:**
- Identify the responsible process.
- Investigate its workload.
- Stop or throttle nonessential work if approved.
- Fix application logic.
- Scale capacity if necessary.

**Verification:**

```bash
top
uptime
```

Check application latency and error rate, not just CPU usage.

## Scenario 5: Memory usage is continuously increasing

**Investigation:**

```bash
free -h
top
ps aux --sort=-%mem | head
vmstat 1
```

Check OOM events:

```bash
dmesg -T | grep -i oom
journalctl -k | grep -i oom
```

**Possible causes:**
- Memory leak.
- Cache growing without limits.
- Too many workers.
- Large requests.
- Incorrect container memory limits.

**Remediation:**
- Identify the growing process.
- Analyze application memory behavior.
- Fix memory leaks.
- Tune workers and limits.
- Scale memory if required.

## Scenario 6: Application process is running but website is unavailable

**Investigation:**

```bash
ps aux | grep app
ss -tulnp
curl -v http://localhost:8080
```

Check reverse proxy:

```bash
sudo systemctl status nginx
sudo nginx -t
```

Check application logs:

```bash
journalctl -u myapp -n 100
```

**Possible causes:**
- Application listening on the wrong interface.
- Wrong port.
- Nginx upstream failure.
- Firewall blocking traffic.
- Application health endpoint failing.
- Database dependency unavailable.

**Remediation:**
- Verify application bind address and port.
- Check reverse-proxy configuration.
- Validate firewall rules.
- Restore dependencies.
- Restart only if necessary.

**Verification:**

```bash
curl -v http://127.0.0.1:8080
curl -v http://server-ip
curl -v https://application-domain
```

Test each layer separately.

## Scenario 7: Port is already in use

**Investigation:**

```bash
sudo ss -tulnp | grep :8080
sudo lsof -i :8080
```

**Possible causes:**
- Previous application instance still running.
- Another service using the same port.
- Duplicate deployment.

**Remediation:**
- Identify the owning process.
- Determine whether it is expected.
- Stop or reconfigure the correct service.
- Update the application port if required.

Do not blindly kill the process using the port.

## Scenario 8: Service repeatedly restarts

**Investigation:**

```bash
sudo systemctl status myapp
journalctl -u myapp -n 100
systemctl show myapp -p Restart -p NRestarts
```

Check:
- Application configuration.
- Environment variables.
- Permissions.
- Dependencies.
- Port conflicts.
- Memory limits.
- Exit codes.

**Possible causes:**
- Invalid configuration.
- Missing environment variable.
- Application crash.
- Database connection failure.
- Incorrect startup command.

**Remediation:**
Correct the underlying problem, validate the configuration and restart the service.

## Scenario 9: Permission denied during deployment

**Investigation:**

```bash
ls -ld /opt/myapp
ls -l /opt/myapp
id deployuser
namei -l /opt/myapp
getfacl /opt/myapp
```

Check:
- Directory ownership.
- Parent-directory execute permission.
- Group membership.
- ACLs.
- SELinux/AppArmor.
- Deployment user identity.

**Remediation:**

```bash
sudo chown -R deployuser:developers /opt/myapp
```

Use the correct ownership model and apply only the minimum required permissions.

Avoid using `chmod -R 777` as a fix.

## Scenario 10: Server becomes slow after deployment

**Investigation:**

```bash
uptime
top
free -h
df -h
iostat -xz 1
ss -s
journalctl --since "30 minutes ago"
```

Compare:
- Before-deployment resource usage.
- After-deployment CPU and memory.
- Application logs.
- Database response time.
- Network connections.
- Request latency.

**Possible causes:**
- Memory leak.
- CPU-intensive code.
- Excessive application workers.
- Database connection exhaustion.
- Increased log volume.
- Disk I/O saturation.

**Remediation:**
Rollback if impact is severe and rollback is safe. Otherwise apply an approved targeted fix.

Verify error rate, latency and resource utilization.

## Scenario 11: DNS resolution fails

**Investigation:**

```bash
cat /etc/resolv.conf
getent hosts example.com
dig example.com
nslookup example.com
```

Test direct IP connectivity:

```bash
ping <known-ip>
```

**Possible causes:**
- Incorrect resolver.
- DNS server unreachable.
- DNS record missing.
- Firewall blocking DNS.
- DNS cache issue.

**Remediation:**
Correct resolver configuration or DNS records through the appropriate network administration process.

## Scenario 12: Server cannot connect to database

**Investigation:**

```bash
nc -zv database-host 5432
dig database-host
ip route
```

Check application logs:

```bash
journalctl -u myapp -n 100
```

**Possible causes:**
- Database service down.
- Incorrect hostname.
- Wrong port.
- Firewall or security group restriction.
- Credentials failure.
- Connection pool exhausted.
- Database resource exhaustion.

**Remediation:**
Restore network connectivity or database availability, correct configuration and verify authentication separately.

## Scenario 13: Filesystem becomes read-only

**Investigation:**

```bash
findmnt
mount
dmesg -T | tail -100
journalctl -k -n 100
```

Check filesystem and underlying storage health.

**Possible causes:**
- Filesystem errors.
- Underlying disk failure.
- Storage or hardware problems.
- Explicit read-only mount.

**Remediation:**
Do not blindly remount read-write. Preserve data, inspect kernel/storage errors, follow the filesystem repair procedure and restore from backup if required.

## Scenario 14: OOM killer terminates an application

**Investigation:**

```bash
free -h
dmesg -T | grep -i -E 'oom|killed process'
journalctl -k | grep -i oom
ps aux --sort=-%mem | head
```

**Root causes:**
- Memory leak.
- Insufficient RAM.
- Excessive worker processes.
- Incorrect container memory limits.

**Remediation:**
Fix memory behavior, adjust appropriate limits, or add capacity. Verify the application remains healthy under expected workload.

## Scenario 15: Cron job is not executing

**Investigation:**

```bash
crontab -l
systemctl status cron
systemctl status crond
```

Check cron logs:

```bash
journalctl -u cron
journalctl -u crond
```

Check script:

```bash
ls -l /opt/scripts/backup.sh
head -1 /opt/scripts/backup.sh
```

**Possible causes:**
- Incorrect schedule.
- Wrong path.
- Missing executable permission.
- Missing environment variables.
- Wrong user.
- Script errors.

**Remediation:**

Use absolute paths and log output:

```cron
0 2 * * * /bin/bash /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```

## Scenario 16: Logs are not being generated or rotated

**Investigation:**

```bash
df -h
df -i
ls -lh /var/log
sudo logrotate -d /etc/logrotate.conf
journalctl -u myapp -n 100
```

Check:
- Application logging configuration.
- File ownership and permissions.
- Disk capacity.
- Log rotation configuration.
- systemd journal configuration.

**Remediation:**
Correct the logging path, permissions, application logging setup or logrotate policy.

Verify new logs are generated and old logs are retained according to policy.

---

# 11. Linux Interview Questions and Answers

## Basic Linux Questions

### Q1. What is Linux?

Linux is an open-source, Unix-like operating system based on the Linux kernel. It manages hardware resources and provides an environment for applications and users.

### Q2. What is the difference between Linux and Unix?

Unix refers to a family of operating systems and standards, while Linux is an open-source Unix-like operating system. Linux is widely used in cloud infrastructure and servers.

### Q3. What is the Linux kernel?

The kernel is the core of Linux responsible for managing processes, memory, devices, filesystems and networking.

### Q4. What is a shell?

A shell is a command interpreter that accepts user commands and starts the required programs.

### Q5. What is the difference between Bash and sh?

Bash is an extended shell with additional scripting and interactive features. `sh` refers to the traditional Bourne shell interface, though modern systems may use another compatible shell.

### Q6. What is systemd?

systemd is an initialization and service-management system responsible for starting and managing services and system targets.

### Q7. What is PID 1?

PID 1 is the first userspace process started by the kernel in the initial PID namespace. On most modern Linux distributions, it is systemd.

### Q8. What is the difference between reboot and shutdown?

`reboot` restarts the system. `shutdown` can power off or schedule a shutdown or reboot.

### Q9. What is an environment variable?

An environment variable is a named value inherited by child processes and used to configure application behavior.

### Q10. What is PATH?

PATH is an environment variable containing directories searched by the shell when resolving executable commands.

## Filesystem Questions

### Q11. What is an inode?

An inode stores filesystem metadata and references to file data blocks. Filenames are stored in directory entries that reference inodes.

### Q12. What is the difference between a hard link and a soft link?

A hard link points to the same inode as the original file. A soft link is a separate file containing a path to the target.

### Q13. What is the difference between df and du?

`df` displays filesystem space usage, whereas `du` estimates usage by files and directories.

### Q14. How do you find files larger than 1 GB?

```bash
sudo find / -type f -size +1G 2>/dev/null
```

### Q15. How do you find the largest directories?

```bash
sudo du -xhd1 /var | sort -rh | head
```

### Q16. What is the difference between grep and find?

`grep` searches text content. `find` searches the filesystem for files and directories matching specified criteria.

### Q17. What is the difference between tar and gzip?

`tar` archives files, while `gzip` compresses data.

## Permission Questions

### Q18. Explain 755 permissions.

Owner has read, write and execute. Group and others have read and execute.

### Q19. Explain 644 permissions.

Owner has read and write. Group and others have read-only access.

### Q20. What is SUID?

SUID makes an executable run with the effective user ID of its owner.

### Q21. What is SGID?

SGID changes the effective group for an executable or causes new entries in an SGID directory to inherit the directory group.

### Q22. What is sticky bit?

It restricts deletion or renaming of entries in a shared writable directory to authorized owners or privileged users.

### Q23. What is the difference between chmod and chown?

`chmod` changes permissions. `chown` changes ownership.

### Q24. What is ACL?

ACL provides additional fine-grained permissions for specific users and groups.

## Process Questions

### Q25. What is a process?

A process is an executing instance of a program.

### Q26. What is a thread?

A thread is an execution unit within a process. Threads share many process resources.

### Q27. What is the difference between kill -9 and kill -15?

SIGTERM (15) requests graceful termination. SIGKILL (9) forcibly terminates a process.

### Q28. What is a zombie process?

A zombie is a completed child process whose exit status has not yet been collected by its parent.

### Q29. What is an orphan process?

An orphan process is a running process whose parent has terminated.

### Q30. What is nohup?

`nohup` runs a command so that it ignores the SIGHUP signal, allowing it to continue after a terminal hangup in typical use.

### Q31. What is the difference between restart and reload?

Restart stops and starts a service. Reload asks the service to reread configuration without a complete restart, if supported.

### Q32. What is cron?

Cron is a time-based scheduler used to execute recurring commands and scripts.

## Storage Questions

### Q33. What is LVM?

Logical Volume Manager provides flexible management of storage through physical volumes, volume groups and logical volumes.

### Q34. What is swap?

Swap is disk-backed memory used to hold memory pages that are not currently kept in RAM.

### Q35. What is filesystem mounting?

Mounting attaches a filesystem to a directory in the Linux directory hierarchy.

### Q36. What is /etc/fstab?

It defines filesystems and mount options for automatic mounting.

### Q37. Why does a server show no space left when df -h shows available storage?

Possible causes include inode exhaustion, user or project quotas, or space reserved or unavailable due to filesystem-specific conditions. Check `df -i`, quotas and the relevant filesystem.

## Networking Questions

### Q38. What is SSH?

SSH is an encrypted protocol used for secure remote access and command execution.

### Q39. What is DNS?

DNS resolves human-readable domain names into IP addresses and other DNS records.

### Q40. What is the difference between TCP and UDP?

TCP is connection-oriented and provides reliable, ordered delivery. UDP is connectionless and does not guarantee delivery or ordering.

### Q41. What is a port?

A port identifies an application endpoint on a host.

### Q42. How do you check listening ports?

```bash
sudo ss -tulnp
```

### Q43. How do you identify which process uses port 8080?

```bash
sudo lsof -i :8080
sudo ss -tulnp | grep :8080
```

### Q44. What is the difference between ping and curl?

Ping tests ICMP reachability. Curl tests application-level communication such as HTTP and HTTPS.

### Q45. How do you troubleshoot DNS?

Use `getent hosts`, `dig` and `nslookup`; inspect resolver configuration and test network connectivity to the DNS server.

## Logs and Advanced Questions

### Q46. What is journalctl?

It is a command-line tool for querying the systemd journal.

### Q47. What is logrotate?

It rotates, compresses and manages log retention to prevent unlimited log growth.

### Q48. What is OOM killer?

It is a kernel mechanism that may terminate processes when the system faces severe memory allocation pressure.

### Q49. What is cgroups?

Control groups account for and control resources used by process groups.

### Q50. What are namespaces?

Namespaces isolate system resources and provide the foundation for container isolation.

### Q51. What is SELinux?

SELinux is a mandatory access-control security mechanism that enforces policy-based access restrictions.

### Q52. What is AppArmor?

AppArmor is a Linux security module that applies application-specific security profiles.

### Q53. What is strace?

strace traces system calls and signals made by a process.

### Q54. What is load average?

Load average represents the average number of runnable and uninterruptible tasks over 1, 5 and 15 minutes.

### Q55. Does high memory usage mean Linux has a memory problem?

No. Linux uses RAM for cache and buffers. Investigate available memory, swapping, process memory and OOM events.

---

# 12. Production-Based Scenario Interview Questions

These questions test your ability to think like a DevOps or SRE engineer.

## Q1. A production Linux server is responding very slowly. How do you troubleshoot it?

**Answer:**

I would first understand the scope and impact. Then I would inspect CPU, memory, disk, I/O and network metrics.

Commands:

```bash
uptime
top
free -h
df -h
iostat -xz 1
vmstat 1
ss -s
```

I would identify resource bottlenecks, inspect application and system logs, correlate the issue with recent deployments or traffic changes, and apply a targeted fix.

Finally, I would verify application latency, error rates and system resource utilization.

## Q2. Your application is down, but the Linux server is reachable. What would you do?

**Answer:**

I would check the service status, application process, listening port, application logs, reverse proxy and dependencies.

```bash
systemctl status myapp
ps aux | grep myapp
ss -tulnp
curl -v http://localhost:8080
journalctl -u myapp -n 100
```

I would isolate whether the problem is in the application, proxy, network or a dependency.

## Q3. You receive a disk-full alert at midnight. What would you do?

**Answer:**

I would acknowledge the alert and assess application impact.

```bash
df -h
df -i
du -xhd1 /var | sort -rh
lsof +L1
```

I would identify the actual consumer, check whether logs, temporary files or backups are responsible, and follow the approved cleanup or expansion procedure.

I would not delete application or database files without validating their purpose.

After recovery, I would confirm disk capacity and application health, and document the RCA.

## Q4. Your application works locally but not through its domain name. How would you troubleshoot?

**Answer:**

I would test each layer:

1. Local application endpoint.
2. Listening port.
3. DNS resolution.
4. Network connectivity.
5. Firewall and security groups.
6. Reverse proxy.
7. TLS certificate and configuration.

Commands:

```bash
curl -v http://localhost:8080
ss -tulnp
dig application-domain
curl -vk https://application-domain
```

This helps isolate DNS, network, TLS or application problems.

## Q5. A deployment succeeded, but the application is returning HTTP 502. What do you investigate?

**Answer:**

HTTP 502 generally indicates that a gateway or reverse proxy received an invalid response from its upstream.

I would inspect:
- Nginx or load-balancer logs.
- Application process status.
- Upstream address and port.
- Application health endpoint.
- Backend dependencies.
- Recent deployment changes.

Commands:

```bash
systemctl status nginx
nginx -t
journalctl -u nginx -n 100
ss -tulnp
curl -v http://127.0.0.1:8080
```

I would restore upstream health or perform a safe rollback if required.

## Q6. A service is active according to systemctl, but requests fail. Why?

**Answer:**

An active service only indicates that systemd considers the unit active. It does not necessarily prove that the application is accepting requests or functioning correctly.

I would check:
- Application health endpoint.
- Listening port.
- Logs.
- Dependencies.
- Response codes.
- Network connectivity.

## Q7. A process is consuming high memory. How do you investigate?

**Answer:**

I would identify the process using:

```bash
ps aux --sort=-%mem | head
```

Then inspect:

```bash
cat /proc/<PID>/status
pmap -x <PID>
```

I would monitor memory over time to determine whether usage is stable or growing. If it is growing continuously, I would investigate a possible memory leak or workload-related issue.

## Q8. How would you troubleshoot a database connection timeout from an application server?

**Answer:**

I would check DNS, routing, port connectivity, firewall rules and database availability.

```bash
getent hosts database-host
nc -zv database-host 5432
ip route
```

I would then inspect application and database logs, validate credentials and review connection-pool limits.

## Q9. A deployment user cannot write to an application directory. How would you fix it?

**Answer:**

I would identify the user, group, directory ownership, permissions and ACLs.

```bash
id deployuser
ls -ld /opt/myapp
namei -l /opt/myapp
getfacl /opt/myapp
```

I would apply the minimum necessary ownership or permission changes instead of granting unrestricted access.

## Q10. How do you handle a P1 production incident?

**Answer:**

My approach would be:

1. Acknowledge the incident.
2. Assess severity, impact and affected services.
3. Notify the appropriate on-call and incident stakeholders.
4. Gather logs, metrics and relevant system information.
5. Identify the likely failure domain.
6. Apply a safe mitigation or rollback.
7. Verify recovery.
8. Communicate status.
9. Document timeline, root cause and corrective actions.
10. Add preventive monitoring or automation.

For P1 incidents, restoring service safely and communicating clearly are priorities. Detailed root-cause analysis can continue after stabilization.

## Q11. How do you differentiate a CPU bottleneck from an I/O bottleneck?

**Answer:**

I would inspect CPU utilization, load average, I/O wait and device latency.

```bash
top
uptime
iostat -xz 1
vmstat 1
```

High CPU execution time may indicate CPU-bound workloads. High I/O wait and storage latency may indicate disk bottlenecks. I would correlate these metrics with application performance.

## Q12. How do you investigate an intermittent application failure?

**Answer:**

I would correlate application errors with timestamps, resource metrics, network events and deployment activity.

I would check:
- Application and system logs.
- Request IDs and error codes.
- CPU and memory spikes.
- Network connection failures.
- Dependency availability.
- Scheduled jobs.
- Traffic patterns.

I would avoid restarting the service immediately unless needed for mitigation, because doing so may remove useful evidence.

---

# 13. Hands-on Linux Practical Exercises

**Rule:** Execute these exercises yourself in an Ubuntu Linux VM, WSL2 environment or another authorized Linux lab.

For each exercise, document:
- Objective.
- Commands executed.
- Expected output.
- Actual output.
- Problem encountered.
- Root cause.
- Resolution.
- Verification.

## Exercise 1 – Linux Fundamentals

1. Identify your Linux distribution.
2. Check kernel version.
3. Display hostname.
4. Identify the current shell.
5. Print environment variables.
6. Add a temporary custom variable.
7. Export a variable and access it from a child process.
8. Inspect PATH.
9. Explore `/etc`, `/var`, `/proc` and `/sys`.

Commands to practice:

```bash
cat /etc/os-release
uname -a
hostnamectl
echo $SHELL
env
export APP_ENV=dev
bash -c 'echo $APP_ENV'
```

## Exercise 2 – Filesystem Management

1. Create a directory named `linux-lab`.
2. Create `scripts`, `logs` and `backup` directories.
3. Create five log files.
4. Copy files into the backup directory.
5. Rename a file.
6. Search for a specific file.
7. Find files larger than 1 MB.
8. Create a tar.gz archive.
9. Extract the archive.
10. Create a symbolic link and hard link.
11. Compare inode numbers.

## Exercise 3 – Users and Permissions

1. Create a user named `devuser`.
2. Create a group named `devops`.
3. Add the user to the group.
4. Create a shared directory.
5. Change directory ownership.
6. Apply 750 permissions.
7. Create a file with 640 permissions.
8. Test access as different users.
9. Configure an ACL.
10. Inspect SUID, SGID and sticky-bit permissions.

Commands:

```bash
sudo useradd -m devuser
sudo groupadd devops
sudo usermod -aG devops devuser
sudo mkdir -p /opt/shared
sudo chown root:devops /opt/shared
sudo chmod 2770 /opt/shared
```

Verify:

```bash
ls -ld /opt/shared
id devuser
getfacl /opt/shared
```

## Exercise 4 – Process Management

1. Run a sleep process.
2. Execute it in the background.
3. Find its PID.
4. Display its process state.
5. Send SIGTERM.
6. Create a background job.
7. Test `jobs`, `bg` and `fg`.
8. Use `nohup`.
9. Inspect CPU and memory usage.
10. Investigate a deliberately created high-CPU process in your lab.

Example:

```bash
sleep 300 &
pgrep -a sleep
ps -ef | grep sleep
kill -15 <PID>
```

## Exercise 5 – systemd Services

1. Install Nginx.
2. Start Nginx.
3. Check its status.
4. Enable it at boot.
5. Identify the listening port.
6. Access it using curl.
7. Stop the service.
8. Check its logs.
9. Restart it.
10. Configure a simple custom systemd service for a Python or Bash script.

Example:

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
systemctl status nginx
curl http://localhost
```

## Exercise 6 – Cron Automation

1. Create a Bash script.
2. Make it executable.
3. Configure a cron job to run every five minutes.
4. Write execution timestamps to a log.
5. Check whether it executes.
6. Introduce an incorrect path.
7. Diagnose the failure.
8. Fix it.
9. Verify successful execution.

Example script:

```bash
#!/bin/bash
echo "Executed at $(date)" >> /tmp/cron-test.log
```

## Exercise 7 – Disk and Storage

1. Check disk usage.
2. Check inode usage.
3. Find the largest directories.
4. Create test files.
5. Compress files.
6. Inspect available block devices.
7. Explore mounting using a disposable lab disk.
8. Learn LVM using a disposable virtual disk.
9. Configure a temporary filesystem mount.
10. Verify disk usage after cleanup.

Do not experiment with partitioning or filesystem formatting on your primary system disk.

## Exercise 8 – Linux Networking

1. Display IP addresses.
2. Identify the default gateway.
3. Test DNS resolution.
4. Test internet connectivity.
5. Identify listening ports.
6. Start a local web server.
7. Test the web server using curl.
8. Identify its process ID.
9. Identify which process is using a port.
10. Test a firewall rule in your lab.

Example:

```bash
ip addr
ip route
dig google.com
ss -tulnp
python3 -m http.server 8080
curl http://localhost:8080
```

## Exercise 9 – Logs and Monitoring

1. Explore `/var/log`.
2. Read system logs.
3. Read authentication logs where available.
4. Use journalctl.
5. Follow logs in real time.
6. Identify an error message.
7. Check kernel logs.
8. Inspect logrotate configuration.
9. Create a test logrotate configuration.
10. Simulate a service failure and investigate its logs.

## Exercise 10 – Advanced Linux

1. Explore `/proc/cpuinfo`.
2. Explore `/proc/meminfo`.
3. Inspect process file descriptors.
4. Check `ulimit`.
5. Inspect sysctl parameters.
6. Explore loaded kernel modules.
7. Inspect cgroup information.
8. Learn the available namespaces using `lsns`.
9. Inspect SELinux or AppArmor status where supported.
10. Use strace to trace a simple command.

---

# 14. Linux Production Troubleshooting Cheat Sheet

## System Information

```bash
uname -a
cat /etc/os-release
hostnamectl
uptime
date
```

## CPU

```bash
top
htop
ps aux --sort=-%cpu | head
mpstat 1
```

## Memory

```bash
free -h
vmstat 1
ps aux --sort=-%mem | head
cat /proc/meminfo
```

## Disk

```bash
df -h
df -i
du -sh /var/log
lsblk
iostat -xz 1
```

## Processes

```bash
ps aux
ps -ef
pgrep nginx
kill -15 <PID>
```

## Services

```bash
systemctl status nginx
systemctl restart nginx
systemctl enable nginx
journalctl -u nginx -n 100
```

## Networking

```bash
ip addr
ip route
ping <IP>
dig <DOMAIN>
ss -tulnp
curl -v <URL>
nc -zv <HOST> <PORT>
```

## Logs

```bash
journalctl -f
journalctl -b
journalctl -p err
dmesg -T
tail -f /var/log/syslog
```

## Users and Permissions

```bash
whoami
id
groups
chmod
chown
getfacl
setfacl
sudo -l
```

## File Search

```bash
find /path -name "*.log"
grep -rin "ERROR" /var/log/
find /var -type f -size +100M
```

---

# 15. Linux Interview Revision Checklist

Use this checklist to measure your preparation.

## Fundamentals

- [ ] Explain Linux architecture.
- [ ] Explain the Linux boot process.
- [ ] Understand Linux distributions.
- [ ] Explain kernel vs shell.
- [ ] Understand environment variables.
- [ ] Understand PATH.
- [ ] Explain systemd and PID 1.

## Filesystem

- [ ] Explain Linux directory structure.
- [ ] Understand inode.
- [ ] Explain hard links vs soft links.
- [ ] Use find and grep.
- [ ] Understand awk, sed and cut.
- [ ] Understand pipes and redirection.
- [ ] Create and extract tar.gz archives.

## Users and Permissions

- [ ] Create and delete users.
- [ ] Manage groups.
- [ ] Understand `/etc/passwd` and `/etc/shadow`.
- [ ] Explain chmod and chown.
- [ ] Calculate numeric permissions.
- [ ] Explain SUID, SGID and sticky bit.
- [ ] Understand sudo and ACL.

## Processes and Services

- [ ] Explain process vs thread.
- [ ] Identify CPU-intensive processes.
- [ ] Understand process states.
- [ ] Explain zombie and orphan processes.
- [ ] Understand signals.
- [ ] Manage systemd services.
- [ ] Create a custom service.
- [ ] Configure cron jobs.

## Storage

- [ ] Explain partitions and filesystems.
- [ ] Use df and du.
- [ ] Troubleshoot inode exhaustion.
- [ ] Understand mount and fstab.
- [ ] Explain LVM.
- [ ] Understand swap.
- [ ] Understand NFS basics.

## Networking

- [ ] Understand IP, subnet and gateway.
- [ ] Use ip addr and ip route.
- [ ] Troubleshoot DNS.
- [ ] Understand TCP and UDP.
- [ ] Identify listening ports.
- [ ] Troubleshoot SSH.
- [ ] Understand firewall rules.
- [ ] Use curl, nc and tcpdump.

## Logs and Advanced Linux

- [ ] Use journalctl.
- [ ] Understand dmesg.
- [ ] Configure logrotate.
- [ ] Investigate OOM killer.
- [ ] Understand file descriptors.
- [ ] Understand ulimit.
- [ ] Understand sysctl.
- [ ] Explain cgroups and namespaces.
- [ ] Understand SELinux and AppArmor.
- [ ] Use strace.

## Production Troubleshooting

- [ ] Diagnose SSH failure.
- [ ] Diagnose disk-full incidents.
- [ ] Diagnose high CPU.
- [ ] Diagnose high memory.
- [ ] Troubleshoot application failures.
- [ ] Troubleshoot port conflicts.
- [ ] Diagnose DNS failures.
- [ ] Troubleshoot database connectivity.
- [ ] Investigate permission failures.
- [ ] Investigate service restart loops.
- [ ] Diagnose OOM incidents.
- [ ] Explain a P1 incident response.

---

# Final Preparation Strategy

Do not try to finish all Linux topics in one day.

Follow this sequence:

| Phase | Topics | Expected outcome |
|---|---|---|
| Phase 1 | Fundamentals and filesystem | Understand Linux structure and commands |
| Phase 2 | Users and permissions | Manage users and deployment access |
| Phase 3 | Processes and services | Troubleshoot application processes |
| Phase 4 | Storage and filesystems | Diagnose disk and inode problems |
| Phase 5 | Networking | Troubleshoot connectivity and SSH |
| Phase 6 | Logs and monitoring | Investigate system and application failures |
| Phase 7 | Advanced Linux | Understand kernel and resource management |
| Phase 8 | Production scenarios | Perform end-to-end troubleshooting |
| Phase 9 | Interview revision | Explain concepts without referring to notes |

## How to document this in GitHub

Recommended repository structure:

```text
cloud-devops-sre-interview-preparation/
│
└── 01-linux-administration/
    │
    ├── README.md
    │
    ├── 01-linux-fundamentals.md
    ├── 02-filesystem-management.md
    ├── 03-users-permissions.md
    ├── 04-process-service-management.md
    ├── 05-storage-filesystems.md
    ├── 06-linux-networking.md
    ├── 07-logs-troubleshooting.md
    ├── 08-advanced-linux.md
    ├── 09-performance-monitoring.md
    ├── 10-production-scenarios.md
    ├── 11-interview-questions.md
    ├── 12-hands-on-exercises.md
    │
    └── labs/
        ├── lab-01-linux-basics/
        ├── lab-02-users-permissions/
        ├── lab-03-process-management/
        ├── lab-04-systemd-services/
        ├── lab-05-disk-troubleshooting/
        ├── lab-06-network-troubleshooting/
        └── lab-07-production-incidents/
```

## My recommendation for interview readiness

For every important topic, make sure you can do these four things:

1. Explain the concept in 60–90 seconds without reading.
2. Execute the related commands independently.
3. Troubleshoot at least one realistic failure involving that topic.
4. Explain the root cause, resolution and verification as if you were discussing a production incident with an interviewer.

**Linux completion criteria:**

You should be able to take a terminal-only Linux server, investigate an unfamiliar application failure, identify whether the problem is CPU, memory, disk, networking, permissions, service configuration or an external dependency, restore the service safely, and explain your investigation clearly.

That is the level of practical Linux knowledge to target for your next 1–3 YOE Cloud, DevOps and SRE interviews.