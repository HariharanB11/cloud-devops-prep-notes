# LINUX – COMPLETE DEVOPS, CLOUD & SRE INTERVIEW NOTES

**Target roles:** DevOps Engineer | Cloud Engineer | SRE | Linux System Administrator  
**Experience:** 1–3 Years  
**Focus:** Linux fundamentals, commands, administration, networking, performance troubleshooting and production incidents.

---

# 1. LINUX FUNDAMENTALS

## 1.1 What is Linux?

Linux is an open-source, Unix-like operating system widely used in servers, cloud infrastructure, containers and DevOps environments.

### Important Linux distributions

- Ubuntu
- Amazon Linux
- Red Hat Enterprise Linux (RHEL)
- CentOS Stream
- Debian
- Rocky Linux
- AlmaLinux

### Linux architecture

```text
User
  |
Applications / Commands
  |
Shell
  |
System Libraries
  |
Kernel
  |
Hardware
```

- **Kernel:** Manages CPU, memory, processes, devices and system resources.
- **Shell:** Interface between user and operating system.
- **File System:** Organizes files and directories.
- **Process:** Running instance of a program.

## 1.2 Linux commands – basics

```bash
whoami                  # Current user
hostname                # Hostname
uname -a                # Kernel and system information
date                    # Current date and time
uptime                  # System uptime and load average
pwd                     # Current directory
clear                   # Clear terminal
history                 # Command history
man ls                  # Command manual
command --help          # Command help
```

## 1.3 Linux filesystem structure

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/etc` | Configuration files |
| `/var` | Logs and frequently changing data |
| `/var/log` | System and application logs |
| `/tmp` | Temporary files |
| `/opt` | Optional application software |
| `/usr` | User applications and utilities |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/sys` | Kernel and device information |
| `/boot` | Boot-related files |
| `/mnt` | Temporary mount points |
| `/media` | Removable media mount points |

## 1.4 File and directory commands

```bash
ls                      # List files
ls -l                   # Detailed listing
ls -la                  # Include hidden files
cd /var/log             # Change directory
mkdir test              # Create directory
mkdir -p a/b/c           # Create nested directories
touch file.txt          # Create empty file
cp file.txt backup.txt  # Copy file
mv old.txt new.txt      # Rename or move
rm file.txt             # Delete file
rm -r directory         # Delete directory
find /var/log -name "*.log"
```

**Important:** Be careful with `rm -rf`, especially when using root privileges. Verify the target path before executing.

## 1.5 Viewing and searching files

```bash
cat file.txt
less file.txt
head -n 20 file.txt
tail -n 20 file.txt
tail -f application.log

grep "ERROR" application.log
grep -i "error" application.log
grep -rn "connection refused" /var/log/
grep -v "INFO" application.log
```

Useful combinations:

```bash
# Search errors in logs
grep -i "error" /var/log/syslog

# Follow application logs
tail -f /var/log/application.log

# Display last 100 lines
tail -n 100 application.log

# Search recursively
grep -rn "failed" /var/log/
```

---

# 2. FILE PERMISSIONS AND OWNERSHIP

## 2.1 Linux permissions

Linux has three permission categories:

- `r` – Read
- `w` – Write
- `x` – Execute

Three permission groups:

- Owner
- Group
- Others

Example:

```bash
-rwxr-xr--
```

| Permission | Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

### Common permission values

| Permission | Meaning |
|---|---|
| 777 | Everyone has full permissions |
| 755 | Owner full, others read and execute |
| 750 | Owner full, group read and execute |
| 644 | Owner read/write, others read |
| 600 | Owner read/write only |
| 700 | Owner full permissions |

## 2.2 chmod

Changes file permissions.

```bash
chmod 755 script.sh
chmod 644 file.txt
chmod 600 private.key
chmod +x script.sh
chmod -R 755 directory/
```

## 2.3 chown

Changes file ownership.

```bash
chown user file.txt
chown user:group file.txt
chown -R user:group directory/
```

## 2.4 chgrp

Changes group ownership.

```bash
chgrp developers file.txt
```

## 2.5 umask

Defines default permission restrictions when creating files and directories.

```bash
umask
umask 022
```

Typical default permissions before umask:

- Files: `666`
- Directories: `777`

For umask `022`:

- Files: `644`
- Directories: `755`

## 2.6 Special permissions

- **SUID:** Executable runs with the file owner's effective permissions.
- **SGID:** Executable runs with the file group's effective permissions; on directories, new files inherit the directory's group.
- **Sticky bit:** On directories, users generally can delete only files they own or have appropriate elevated permissions for.

Commands:

```bash
chmod u+s file
chmod g+s directory
chmod +t directory

# Common example
ls -ld /tmp
```

## 2.7 ACL

Access Control Lists provide additional permissions for individual users or groups beyond normal owner/group/others permissions.

```bash
getfacl file.txt
setfacl -m u:hari:rwx file.txt
setfacl -m g:developers:rx file.txt
setfacl -x u:hari file.txt
```

---

# 3. USERS AND GROUP MANAGEMENT

## Important files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hashes and password aging |
| `/etc/group` | Group information |
| `/etc/sudoers` | Sudo permissions |

## Common commands

```bash
whoami
id
who
w
last

# Create user
sudo useradd -m hari

# Set password
sudo passwd hari

# Create group
sudo groupadd developers

# Add user to group
sudo usermod -aG developers hari

# Check groups
groups hari

# Delete user
sudo userdel -r hari
```

## Sudo

Allows authorized users to execute commands with elevated privileges.

```bash
sudo systemctl restart nginx
sudo -i
sudo visudo
```

Use `visudo` to safely edit sudoers configuration.

**Best practice:** Avoid giving unrestricted root access. Grant only required administrative privileges.

---

# 4. PROCESS MANAGEMENT

## 4.1 What is a process?

A process is a running instance of a program.

Important process identifiers:

- PID: Process ID.
- PPID: Parent Process ID.
- UID: User ID.
- GID: Group ID.

## 4.2 Process commands

```bash
ps aux
ps -ef
top
htop
pgrep nginx
pidof nginx
pstree
```

Find high CPU processes:

```bash
ps aux --sort=-%cpu | head
```

Find high memory processes:

```bash
ps aux --sort=-%mem | head
```

## 4.3 Kill processes

```bash
kill <PID>
kill -15 <PID>
kill -9 <PID>
pkill nginx
```

- `SIGTERM (15)`: Requests graceful termination.
- `SIGKILL (9)`: Forcefully terminates a process.

Prefer graceful termination before using SIGKILL.

## 4.4 Background and foreground processes

```bash
command &
jobs
fg %1
bg %1
nohup command &
```

## 4.5 Nice and renice

Controls process scheduling priority.

```bash
nice -n 10 command
renice 5 -p <PID>
```

Lower nice values generally indicate higher scheduling priority.

## 4.6 Process states

| State | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep, commonly waiting on I/O |
| T | Stopped |
| Z | Zombie process |

A zombie process has exited, but its parent has not yet collected its exit status.

---

# 5. SYSTEMD AND SERVICE MANAGEMENT

## 5.1 What is systemd?

Systemd is an initialization and service management system used by many modern Linux distributions.

It manages:
- Services.
- Startup processes.
- System targets.
- Dependencies.
- Logging integration.

## 5.2 systemctl commands

```bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

### Difference between commands

- `start`: Starts the service now.
- `stop`: Stops the service.
- `restart`: Stops and starts again.
- `reload`: Reloads configuration without a full restart, if supported.
- `enable`: Configures service to start at boot.
- `disable`: Removes automatic startup configuration.

## 5.3 Service logs

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -u nginx --since "1 hour ago"
journalctl -xe
```

## 5.4 Service troubleshooting

```bash
systemctl status nginx
journalctl -u nginx -n 100
ss -tulnp
nginx -t
```

Always check configuration syntax before restarting production services.

---

# 6. LINUX STORAGE AND FILESYSTEM

## 6.1 Disk usage

```bash
df -h
df -Th
du -sh /var/log
du -sh /*
du -ah /var/log | sort -rh | head
lsblk
blkid
```

- `df`: Shows filesystem-level disk usage.
- `du`: Shows directory/file space usage.
- `lsblk`: Shows block devices.
- `blkid`: Shows filesystem UUIDs and types.

## 6.2 Mounting filesystems

```bash
mount
mount /dev/sdb1 /mnt/data
umount /mnt/data
```

Persistent mount configuration:

```bash
cat /etc/fstab
```

Use UUIDs in `/etc/fstab` where appropriate to avoid device-name changes. Validate entries carefully before rebooting.

## 6.3 Inodes

An inode stores file metadata such as ownership, permissions, timestamps and pointers to file data.

Check inode usage:

```bash
df -i
```

A filesystem can run out of inodes even when disk space is available.

## 6.4 LVM

Logical Volume Manager provides flexible storage management.

Components:

- PV: Physical Volume.
- VG: Volume Group.
- LV: Logical Volume.

```text
Physical Disk
     |
Physical Volume
     |
Volume Group
     |
Logical Volume
     |
Filesystem
     |
Mount Point
```

Common commands:

```bash
pvs
vgs
lvs
pvdisplay
vgdisplay
lvdisplay
```

## 6.5 Swap

Swap is disk space used as virtual memory when physical memory pressure requires it.

```bash
free -h
swapon --show
cat /proc/swaps
```

Swap is not a replacement for sufficient RAM. Heavy swapping can severely affect performance.

---

# 7. MEMORY AND PERFORMANCE MONITORING

## Important commands

```bash
free -h
vmstat 1
top
htop
sar -r 1 5
uptime
```

Important memory concepts:

- Total RAM.
- Used memory.
- Available memory.
- Buffers and cache.
- Swap.
- OOM (Out Of Memory).

Linux uses available memory for caching. High memory usage alone does not prove a memory problem. Check `available`, swap activity and application behavior.

## OOM Killer

The Linux kernel may terminate processes when memory cannot be allocated under memory pressure.

Check:

```bash
dmesg -T | grep -i -E "oom|out of memory|killed process"
journalctl -k | grep -i oom
```

## Load average

```bash
uptime
```

Load average represents the average number of tasks running or waiting for CPU and tasks in uninterruptible sleep over 1, 5 and 15 minutes.

Compare load average with CPU core count and inspect CPU, I/O and process states before concluding the system is overloaded.

---

# 8. LINUX NETWORKING

## 8.1 IP address and interfaces

```bash
ip addr
ip link
hostname -I
```

## 8.2 Routing

```bash
ip route
ip route get 8.8.8.8
```

The routing table determines where packets are sent.

## 8.3 DNS

DNS resolves domain names into IP addresses.

```bash
nslookup google.com
dig google.com
cat /etc/resolv.conf
getent hosts google.com
```

## 8.4 Connectivity testing

```bash
ping <IP>
traceroute <hostname>
tracepath <hostname>
nc -vz <hostname> 443
curl -Iv https://example.com
```

## 8.5 Listening ports

```bash
ss -tulnp
ss -lntp
netstat -tulnp
lsof -i :8080
```

`ss` is generally preferred on modern Linux systems.

## 8.6 Firewall

Depending on the distribution and configuration:

```bash
sudo ufw status
sudo ufw allow 22
sudo ufw allow 80
sudo ufw deny 8080

sudo firewall-cmd --list-all
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
```

Do not assume UFW or firewalld is installed or active. Also check cloud security groups, NSGs and network firewalls.

## 8.7 SSH

SSH provides secure remote login.

```bash
ssh user@server-ip
ssh -i key.pem user@server-ip
scp file.txt user@server:/tmp/
rsync -avz directory/ user@server:/backup/
```

Important files:

```text
/etc/ssh/sshd_config
~/.ssh/authorized_keys
~/.ssh/known_hosts
```

Permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 key.pem
```

Validate SSH configuration before restarting:

```bash
sudo sshd -t
sudo systemctl status ssh
```

Some distributions use `sshd` instead of `ssh` as the service name.

---

# 9. LOG MANAGEMENT AND TROUBLESHOOTING

## Important log locations

| File/location | Purpose |
|---|---|
| `/var/log/syslog` | General system logs on Debian/Ubuntu |
| `/var/log/messages` | General system logs on many RHEL-based systems |
| `/var/log/auth.log` | Authentication logs on Debian/Ubuntu |
| `/var/log/secure` | Authentication logs on many RHEL-based systems |
| `/var/log/kern.log` | Kernel logs on systems that maintain it |
| `/var/log/dmesg` | Boot/kernel messages where maintained |
| `journalctl` | Systemd journal |

Actual paths vary by distribution and logging configuration.

## Important commands

```bash
journalctl -xe
journalctl -f
journalctl -u nginx
dmesg -T
tail -f /var/log/syslog
grep -i error /var/log/syslog
```

## Log rotation

Logrotate manages log files to prevent unlimited log growth.

Configuration:

```bash
cat /etc/logrotate.conf
ls /etc/logrotate.d/
```

Test configuration:

```bash
sudo logrotate -d /etc/logrotate.conf
```

---

# 10. CRON AND SCHEDULING

Cron schedules recurring tasks.

```bash
crontab -l
crontab -e
```

Example:

```cron
*/5 * * * * /opt/scripts/health-check.sh
0 2 * * * /opt/scripts/backup.sh
0 9 * * 1 /opt/scripts/report.sh
```

Format:

```text
Minute Hour Day Month Weekday Command
```

Important:
- Cron uses a limited environment.
- Use absolute paths.
- Redirect output to logs.
- Verify permissions.
- Check cron service status and logs.

Example:

```cron
*/5 * * * * /opt/scripts/check.sh >> /var/log/check.log 2>&1
```

---

# 11. ADVANCED LINUX CONCEPTS – INTERVIEW ESSENTIALS

## 11.1 File descriptors

File descriptors are integer references used by processes to access open files and I/O streams.

Standard descriptors:

| FD | Meaning |
|---|---|
| 0 | stdin |
| 1 | stdout |
| 2 | stderr |

Redirection:

```bash
command > output.log
command 2> error.log
command > output.log 2>&1
command >> output.log 2>&1
```

## 11.2 ulimit

Controls resource limits for a shell or process.

```bash
ulimit -a
ulimit -n
```

`ulimit -n` displays the open-file descriptor limit.

A process can fail to accept new connections if it exhausts its file descriptors.

## 11.3 /proc and /sys

- `/proc`: Virtual filesystem exposing process and kernel information.
- `/sys`: Exposes device and kernel subsystem information.

Useful files:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/loadavg
cat /proc/uptime
cat /proc/<PID>/status
```

## 11.4 sysctl

Used to inspect and modify kernel parameters.

```bash
sysctl -a
sysctl net.ipv4.ip_forward
```

Temporary change:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persistent settings are commonly configured under `/etc/sysctl.conf` or `/etc/sysctl.d/`.

## 11.5 cgroups and namespaces

**Namespaces:** Isolate resources such as process IDs, network interfaces and mount points.

**cgroups:** Control and account for resource usage such as CPU and memory.

They are foundational technologies used by containers.

## 11.6 SELinux and AppArmor

Linux security frameworks that enforce mandatory access control.

- SELinux is commonly associated with RHEL-based systems.
- AppArmor is commonly associated with Ubuntu and other distributions.

Check status:

```bash
getenforce
sestatus
aa-status
```

A permission failure may be caused by security policy even when ordinary file permissions look correct.

---

# 12. LINUX INTERVIEW QUESTIONS AND ANSWERS

## LINUX FUNDAMENTALS

### Question 1: What happens when you execute a Linux command?

**Interviewer:**

> What happens internally when you execute a command in Linux?

### Answer

> The shell receives the command and parses it. It checks whether it is a shell built-in, alias, function or external executable.
>
> For an external executable, the shell creates a child process and executes the program using the appropriate system call, commonly through an `exec` family function.
>
> The operating system schedules the process, manages its resources and returns the exit status to the shell.

### Question 2: What is the difference between Linux and Unix?

**Interviewer:**

> What is the difference between Linux and Unix?

### Answer

> Unix is a family of operating systems with historical commercial and standards-based implementations. Linux is an open-source Unix-like operating system built around the Linux kernel.
>
> Linux is widely used in cloud servers, containers and DevOps infrastructure.

### Question 3: What is the difference between hard link and soft link?

**Interviewer:**

> Explain hard links and soft links.

### Answer

> A hard link is another directory entry pointing to the same inode and file data. A symbolic link stores a path to another file.
>
> A hard link generally cannot cross filesystems and normally cannot be created for directories. A symbolic link can point across filesystems and can point to directories.
>
> If the original filename is removed, a hard link can still access the data. A symbolic link can become broken if its target disappears.

```bash
ln file.txt hardlink.txt
ln -s file.txt softlink.txt
ls -li
```

### Question 4: What is the difference between `df` and `du`?

**Interviewer:**

> What is the difference between df and du?

### Answer

> `df` displays filesystem-level space usage, while `du` calculates the disk usage of files and directories.
>
> I use `df -h` to identify a full filesystem and `du -sh` to identify which directory is consuming space.

### Question 5: What is an inode?

**Interviewer:**

> What is an inode in Linux?

### Answer

> An inode stores file metadata such as permissions, ownership, timestamps and pointers to data blocks. It does not store the filename itself.
>
> If a filesystem runs out of inodes, new files cannot be created even if disk space is still available. I check inode usage using `df -i`.

### Question 6: What is the difference between `kill -15` and `kill -9`?

**Interviewer:**

> What is the difference between SIGTERM and SIGKILL?

### Answer

> SIGTERM requests a process to terminate gracefully, allowing it to clean up resources. SIGKILL immediately terminates the process and cannot be handled or ignored.
>
> I prefer SIGTERM first and use SIGKILL only when the process does not terminate and it is safe to force termination.

### Question 7: What is a zombie process?

**Interviewer:**

> What is a zombie process and how do you handle it?

### Answer

> A zombie process has completed execution, but its parent has not collected its exit status.
>
> I identify it using `ps aux` or `ps -ef` and inspect its parent process. The parent generally needs to reap the child. Killing the zombie PID itself does not solve the problem because the process has already exited.

### Question 8: What is the difference between a process and a thread?

**Interviewer:**

> Explain process vs thread.

### Answer

> A process is an independent running program with its own virtual address space and resources. Threads are execution units within a process that share the process's memory and resources.
>
> Threads are generally lighter than separate processes, but a failure or memory corruption within a process can affect its threads.

### Question 9: What is load average?

**Interviewer:**

> What does load average mean in Linux?

### Answer

> Load average shows the average number of tasks that are running or waiting for CPU, along with tasks in uninterruptible sleep, over 1, 5 and 15 minutes.
>
> I compare load average with CPU core count and inspect CPU usage, I/O wait and process states before determining whether the server is overloaded.

### Question 10: What is swap?

**Interviewer:**

> What is swap memory?

### Answer

> Swap is disk space used as virtual memory when the system needs to move memory pages out of RAM.
>
> It helps handle memory pressure, but excessive swapping can cause performance degradation because disk access is slower than RAM.

## PERMISSIONS AND USERS

### Question 11: Explain chmod 755.

**Interviewer:**

> What does chmod 755 mean?

### Answer

> The owner receives read, write and execute permissions, while the group and others receive read and execute permissions.
>
> It is commonly used for executable directories and scripts where users need execution but should not modify the files.

### Question 12: What is the difference between chmod and chown?

**Interviewer:**

> Explain chmod vs chown.

### Answer

> `chmod` changes file permissions, while `chown` changes file ownership.
>
> I use chmod to control read, write and execute access and chown to assign the correct user and group ownership.

### Question 13: What is sudo?

**Interviewer:**

> Why do we use sudo?

### Answer

> Sudo allows authorized users to execute commands with elevated privileges without logging in directly as root.
>
> It improves security and accountability when configured with least privilege.

## PROCESS AND SERVICES

### Question 14: How do you check whether a service is running?

**Interviewer:**

> How do you check the status of Nginx?

### Answer

> I use `systemctl status nginx` to check the service state. If it is not running, I inspect its journal logs and configuration before attempting a restart.

```bash
systemctl status nginx
journalctl -u nginx -n 100
nginx -t
```

### Question 15: What is the difference between restart and reload?

**Interviewer:**

> Explain systemctl restart vs reload.

### Answer

> Restart stops and starts the service, while reload asks the service to reload its configuration without a full restart, if supported.
>
> For configuration changes, I prefer a validated reload where possible to reduce service disruption.

## STORAGE AND NETWORKING

### Question 16: How do you check disk usage?

**Interviewer:**

> How do you check disk usage on a Linux server?

### Answer

> I use `df -h` to identify filesystem usage, `df -i` to check inode consumption and `du -sh` to identify large directories.
>
> I also check whether logs, temporary files or application data are consuming unexpected space.

### Question 17: How do you check open ports?

**Interviewer:**

> How do you identify which process is listening on port 8080?

### Answer

> I use `ss -tulnp` or `lsof -i :8080` to identify the listening process and its PID.
>
> Then I inspect the process and its service configuration before making changes.

### Question 18: What happens when DNS resolution fails?

**Interviewer:**

> How do you troubleshoot a DNS resolution issue?

### Answer

> I verify whether the hostname resolves using `nslookup`, `dig` or `getent hosts`.
>
> I inspect resolver configuration, DNS server reachability and the DNS record. I also test connectivity using the resolved IP to distinguish DNS failure from application connectivity failure.

### Question 19: Explain SSH.

**Interviewer:**

> How does SSH work?

### Answer

> SSH is a secure protocol used for remote administration. It uses encryption and host authentication, with user authentication commonly performed using passwords or public-key authentication.
>
> I check SSH service status, port 22 connectivity, firewall rules, credentials and key permissions when troubleshooting access.

### Question 20: What is the difference between stdout and stderr?

**Interviewer:**

> Explain standard output and standard error.

### Answer

> Standard output is file descriptor 1 and carries normal command output. Standard error is file descriptor 2 and carries error messages.
>
> I redirect them separately or together when capturing application and script logs.

```bash
command > output.log 2> error.log
command > output.log 2>&1
```

---

# 13. PRODUCTION TROUBLESHOOTING SCENARIOS

For each scenario, follow this order:

1. Understand impact and scope.
2. Check metrics and system health.
3. Identify the affected process or resource.
4. Inspect logs and recent changes.
5. Apply a safe mitigation.
6. Verify recovery.
7. Perform RCA and prevention.

## SCENARIO 1: CPU SUDDENLY REACHES 100%

### Interviewer:

> Production CPU suddenly reaches 100%. What will you do?

### Answer

> First, I would determine whether the issue affects one instance or multiple instances and whether users are experiencing increased latency or errors.
>
> I would check monitoring metrics and identify when the spike started.
>
> Then I would inspect processes on the affected server:

```bash
top
ps aux --sort=-%cpu | head
uptime
```

> I would investigate whether the cause is:
>
> - Traffic spike.
> - Application process.
> - Infinite loop.
> - Background job.
> - CPU-intensive query.
> - Unexpected or malicious process.
> - Insufficient instance capacity.
>
> If the application is stateless and traffic has increased, I could scale horizontally using Auto Scaling or the relevant cloud scaling mechanism.
>
> If one process is responsible, I would investigate that process and application logs.
>
> For immediate service protection, I might scale out or move traffic to healthy instances rather than simply killing processes without understanding the cause.
>
> Then I would perform RCA and introduce monitoring or capacity improvements.

### Commands to know

```bash
top
htop
uptime
mpstat -P ALL 1
ps aux --sort=-%cpu | head
```

## SCENARIO 2: MEMORY USAGE REACHES 100%

### Interviewer:

> A production Linux server is running out of memory. What will you do?

### Answer

> First, I would check whether the issue is affecting the entire server or a particular application.
>
> I would inspect memory and swap usage:

```bash
free -h
top
ps aux --sort=-%mem | head
vmstat 1
```

> I would investigate whether memory consumption is caused by a memory leak, traffic increase, application cache, background process or insufficient RAM.
>
> I would also check whether the kernel has invoked the OOM Killer:

```bash
dmesg -T | grep -i -E "oom|killed process"
journalctl -k | grep -i oom
```

> If the application is leaking memory, I would work with the application team to identify the issue and safely restart or recover the affected workload if necessary.
>
> I would verify memory recovery and monitor the system to ensure the issue does not return.

## SCENARIO 3: DISK USAGE REACHES 100%

### Interviewer:

> A production server disk is 100% full. How will you troubleshoot?

### Answer

> First, I would identify which filesystem is full and determine whether the issue is disk capacity or inode exhaustion.

```bash
df -h
df -i
lsblk
```

> Then I would identify the largest directories:

```bash
du -xhd1 /var 2>/dev/null | sort -rh | head
du -ah /var/log 2>/dev/null | sort -rh | head
```

> Common causes include:
>
> - Application logs growing continuously.
> - Old backup files.
> - Temporary files.
> - Large application data.
> - Unrotated logs.
> - Deleted files still held open by processes.
>
> I would check logrotate and application retention policies.
>
> I would not blindly delete files from production. I would confirm ownership and retention requirements, then archive, rotate or remove approved files.
>
> If storage capacity is genuinely insufficient, I would extend the disk or filesystem through the appropriate storage procedure.
>
> Finally, I would verify free space and configure alerts and log rotation.

## SCENARIO 4: DISK SPACE IS AVAILABLE BUT FILE CREATION FAILS

### Interviewer:

> Disk space is available, but the application cannot create new files. What could be wrong?

### Answer

> One possibility is inode exhaustion. A filesystem can have free disk space but no available inodes.
>
> I would check:

```bash
df -h
df -i
```

> If inodes are exhausted, I would identify directories containing large numbers of small files.
>
> I would inspect temporary files, application caches and old session files. After validating retention requirements, I would safely clean up unnecessary files and verify inode availability.

## SCENARIO 5: SSH CONNECTION TO SERVER FAILS

### Interviewer:

> You cannot SSH into a production Linux server. How will you troubleshoot?

### Answer

> First, I would identify whether the issue affects one user or all users and whether the server is reachable.
>
> I would check:
>
> - VM or server status.
> - Public/private IP.
> - Network connectivity.
> - Port 22 accessibility.
> - Firewall and cloud security rules.
> - SSH service status.
> - Authentication and key permissions.
>
> From an accessible machine, I would test:

```bash
ping <server-ip>
nc -vz <server-ip> 22
ssh -vvv user@<server-ip>
```

> If console access is available, I would inspect the server:

```bash
systemctl status ssh
ss -tulnp | grep :22
journalctl -u ssh -n 100
```

> I would also inspect SSH configuration and authentication logs.
>
> If the issue is caused by an incorrect configuration, I would validate and correct it using console access or the approved recovery mechanism.
>
> After restoring access, I would verify SSH connectivity and review the root cause.

## SCENARIO 6: APPLICATION SERVICE IS NOT STARTING

### Interviewer:

> Nginx or an application service is failing to start. What will you do?

### Answer

> I would first inspect the service status and logs to identify the failure reason.

```bash
systemctl status nginx
journalctl -u nginx -n 100
```

> I would check for:
>
> - Configuration syntax errors.
> - Port conflicts.
> - Missing files.
> - Permission issues.
> - Incorrect environment variables.
> - Missing dependencies.
> - Disk or memory exhaustion.
>
> For Nginx, I would validate the configuration:

```bash
nginx -t
```

> After identifying the root cause, I would correct the configuration or dependency, restart or reload the service as appropriate, and verify application health.

## SCENARIO 7: PORT 8080 IS ALREADY IN USE

### Interviewer:

> Your application cannot start because port 8080 is already in use. How will you troubleshoot?

### Answer

> I would identify which process is using port 8080.

```bash
ss -tulnp | grep :8080
lsof -i :8080
```

> I would inspect the process ID and determine whether it belongs to another application instance or an unrelated service.
>
> I would not immediately kill the process. I would verify its ownership and service requirements.
>
> Depending on the application design, I would either stop the unnecessary service gracefully or configure the application to use the correct available port.
>
> Finally, I would verify the listener and application health.

## SCENARIO 8: APPLICATION IS RUNNING BUT USERS CANNOT ACCESS IT

### Interviewer:

> The application process is running, but users cannot access the application. What will you check?

### Answer

> I would separate the issue into application, server and network layers.
>
> First, I would confirm that the application is listening on the expected port.

```bash
ss -tulnp
curl -Iv http://localhost:8080
```

> Then I would check:
>
> - Application logs.
> - Binding address.
> - Host firewall.
> - Cloud security group or NSG.
> - Load balancer health checks.
> - DNS resolution.
> - Routing.
>
> If localhost works but remote access fails, I would focus on the network path, firewall rules and listening address.
>
> I would verify access from both inside and outside the server after correcting the issue.

## SCENARIO 9: SERVER IS VERY SLOW

### Interviewer:

> A Linux production server is responding very slowly. How will you investigate?

### Answer

> First, I would check whether the slowness affects the entire server or only one application.
>
> I would inspect system load, CPU, memory, disk and I/O activity.

```bash
uptime
top
free -h
vmstat 1
iostat -xz 1
```

> I would investigate:
>
> - High CPU utilization.
> - Memory pressure and swapping.
> - Disk I/O wait.
> - High load average.
> - Too many processes.
> - Network latency.
> - Slow database queries.
> - Application dependency failures.
>
> Based on the evidence, I would mitigate the bottleneck and verify response times before completing RCA.

## SCENARIO 10: PROCESS IS IN D STATE

### Interviewer:

> A process is stuck in D state. What does it mean and how will you investigate?

### Answer

> D state means uninterruptible sleep, commonly while waiting for I/O operations.
>
> I would identify the process and investigate the associated storage or I/O operation.

```bash
ps -eo pid,stat,wchan:32,cmd | grep " D"
iostat -xz 1
dmesg -T | tail -100
```

> Possible causes include storage latency, an unavailable network filesystem or device problems.
>
> SIGKILL generally cannot immediately terminate a process while it remains in uninterruptible sleep. I would investigate the underlying I/O issue rather than repeatedly sending signals.

## SCENARIO 11: CRON JOB IS NOT RUNNING

### Interviewer:

> A scheduled backup cron job is not executing. How will you troubleshoot?

### Answer

> I would verify that the cron entry exists and that the cron service is running.

```bash
crontab -l
systemctl status cron
```

> On some distributions the service is called `crond`.
>
> I would check:
>
> - Cron expression.
> - Script permissions.
> - Absolute command paths.
> - Environment variables.
> - User permissions.
> - Script output and logs.
> - Whether the script runs manually.
>
> I would redirect output to a log file and verify the next scheduled execution.

## SCENARIO 12: LOG FILES ARE GROWING CONTINUOUSLY

### Interviewer:

> Application logs are growing rapidly and filling the disk. What will you do?

### Answer

> First, I would identify which log files are growing and whether the application is generating excessive errors.

```bash
du -sh /var/log/*
tail -f /var/log/application.log
```

> I would investigate the source of repetitive log messages and fix the underlying application issue.
>
> I would check logrotate configuration and retention policies.
>
> I would not delete an active log file without considering whether the application has it open. If space must be reclaimed urgently, I would use an approved rotation or truncation procedure and verify application logging afterward.

## SCENARIO 13: FILE PERMISSION DENIED

### Interviewer:

> An application is getting Permission Denied while accessing a file. What will you check?

### Answer

> I would inspect the file's ownership, permissions and parent directory permissions.

```bash
ls -l file.txt
namei -l /path/to/file.txt
id application-user
getfacl file.txt
```

> I would check whether the application user has the required access.
>
> If normal permissions are correct, I would also investigate ACLs and SELinux or AppArmor policies.
>
> I would apply the minimum required permission rather than using `chmod 777`.

## SCENARIO 14: SERVER SHOWS READ-ONLY FILESYSTEM

### Interviewer:

> A production filesystem has unexpectedly become read-only. What will you do?

### Answer

> I would first confirm the mount state and identify which filesystem is affected.

```bash
mount
findmnt
df -h
dmesg -T | tail -100
```

> Possible causes include filesystem errors, underlying disk problems or storage failures.
>
> I would inspect kernel and storage logs, protect application data and follow the approved recovery process.
>
> I would not immediately remount it as read-write without understanding why the filesystem became read-only. Filesystem repair may require an unmounted filesystem and an appropriate recovery window.
>
> After recovery, I would verify data integrity and application health.

## SCENARIO 15: DELETED LOG FILE STILL CONSUMES DISK SPACE

### Interviewer:

> You deleted a large log file, but disk usage has not reduced. Why?

### Answer

> A running process may still have the deleted file open. Linux retains the file's disk blocks until the final file descriptor is closed.
>
> I would identify deleted files still held open:

```bash
sudo lsof +L1
```

> Then I would identify the owning process and arrange a safe log reopen, rotation or service restart according to the application's requirements.
>
> I would verify disk usage afterward.

## SCENARIO 16: TOO MANY OPEN FILES ERROR

### Interviewer:

> An application reports Too Many Open Files. How will you troubleshoot?

### Answer

> This usually indicates that the process has reached its file descriptor limit.
>
> I would inspect system and process limits:

```bash
ulimit -n
cat /proc/<PID>/limits
ls /proc/<PID>/fd | wc -l
```

> I would check for file descriptor leaks, excessive connections or application resource handling issues.
>
> I would correct the application behavior and adjust limits only when justified by workload requirements.

## SCENARIO 17: DNS IS WORKING BUT APPLICATION CONNECTION FAILS

### Interviewer:

> DNS resolves correctly, but the application connection still fails. What will you check?

### Answer

> I would separate name resolution from network and application connectivity.
>
> I would check the resolved IP, route, destination port, firewall and whether the service is listening.

```bash
getent hosts <hostname>
ip route
nc -vz <hostname> 443
curl -Iv https://<hostname>
```

> I would also inspect TLS errors, proxy configuration, load balancer health and application logs.
>
> This helps determine whether the failure is caused by routing, firewall, TLS or the application itself.

---

# 14. IMPORTANT COMMANDS – QUICK REVISION

| Task | Command |
|---|---|
| Current user | `whoami` |
| System information | `uname -a` |
| Uptime/load | `uptime` |
| CPU processes | `top` |
| High CPU | `ps aux --sort=-%cpu \| head` |
| High memory | `ps aux --sort=-%mem \| head` |
| Memory | `free -h` |
| Disk space | `df -h` |
| Inodes | `df -i` |
| Directory usage | `du -sh *` |
| Block devices | `lsblk` |
| Mounts | `findmnt` |
| IP addresses | `ip addr` |
| Routes | `ip route` |
| Listening ports | `ss -tulnp` |
| DNS | `dig` |
| Port test | `nc -vz host port` |
| HTTP test | `curl -Iv URL` |
| Service status | `systemctl status service` |
| Service logs | `journalctl -u service` |
| Kernel logs | `dmesg -T` |
| Process details | `ps -ef` |
| Open files | `lsof` |
| SSH | `ssh user@host` |
| Scheduled tasks | `crontab -l` |
| User identity | `id` |
| File permissions | `ls -l` |
| ACL | `getfacl` |
| Kernel parameters | `sysctl -a` |

---

# 15. HANDS-ON LINUX INTERVIEW PRACTICE

Practise these on a Linux VM or a disposable lab environment.

## Lab 1 – Linux basics

- Create directories and files.
- Copy and move files.
- Search for files using `find`.
- Search text using `grep`.
- View logs using `tail` and `less`.

## Lab 2 – Users and permissions

- Create a user and group.
- Add the user to the group.
- Configure file ownership.
- Configure permissions using chmod.
- Test ACL permissions.
- Explain why permission denied occurs.

## Lab 3 – Process management

- Start a background process.
- Find its PID.
- Inspect CPU and memory consumption.
- Terminate it gracefully.
- Explain process states.

## Lab 4 – Service management

- Install Nginx.
- Start and enable Nginx.
- Inspect service logs.
- Introduce a configuration syntax error in a lab.
- Observe service failure.
- Fix and verify.

## Lab 5 – Disk and storage

- Inspect disk usage.
- Create a test filesystem if your environment allows it.
- Mount and unmount it.
- Understand `/etc/fstab`.
- Inspect inode usage.
- Learn LVM commands.

## Lab 6 – Linux networking

- Inspect IP addresses.
- Inspect routing.
- Resolve DNS names.
- Check listening ports.
- Test HTTP and TCP connectivity.
- Diagnose a deliberately blocked test port.

## Lab 7 – SSH

- Configure SSH access between two lab VMs.
- Configure key-based authentication.
- Inspect authorized_keys.
- Troubleshoot incorrect key permissions.
- Inspect SSH service logs.

## Lab 8 – Cron

- Create a shell script.
- Schedule it using cron.
- Redirect output to a log.
- Test execution.
- Troubleshoot an incorrect path or permission.

## Lab 9 – CPU and memory troubleshooting

- Observe CPU usage with `top`.
- Identify resource-intensive processes.
- Inspect memory with `free`.
- Understand swap and OOM logs.
- Write a short incident report.

## Lab 10 – Production incident simulation

Simulate these failures in a disposable environment:

1. Nginx is stopped.
2. Application listens on the wrong port.
3. Disk becomes full using a small disposable filesystem.
4. File permissions prevent application access.
5. DNS resolution fails using a controlled test configuration.
6. Cron job fails.
7. A service fails due to invalid configuration.
8. A process consumes excessive CPU.

For each exercise, document:

```text
Incident:
Symptoms:
Impact:
Commands executed:
Observations:
Root cause:
Immediate mitigation:
Permanent fix:
Verification:
Prevention:
```

---

# 16. HOW TO ANSWER LINUX PRODUCTION QUESTIONS

Use this framework for every production incident:

**1. Impact:** Are users affected? Is the whole server or one application affected?

**2. Scope:** One VM, multiple VMs, one process or an entire service?

**3. Evidence:** Check CPU, memory, disk, network, logs and metrics.

**4. Root cause:** Identify the actual failure instead of guessing.

**5. Mitigation:** Restore service safely while protecting data.

**6. Verification:** Confirm application health and user access.

**7. RCA:** Document the timeline, cause, fix and preventive action.

**Interview rule:** Never say you would immediately reboot the server, kill a process, delete logs or grant `777` permissions without investigating the cause and impact.

---

# 17. FINAL LINUX INTERVIEW CHECKLIST

- [ ] Linux architecture and filesystem
- [ ] Essential commands and file operations
- [ ] File permissions and ownership
- [ ] Users, groups and sudo
- [ ] Processes, signals and process states
- [ ] systemd and service management
- [ ] CPU, memory and load average
- [ ] Disk space, inodes and LVM
- [ ] Mounts and swap
- [ ] Linux networking and DNS
- [ ] SSH and firewall
- [ ] Logs and logrotate
- [ ] Cron and scheduling
- [ ] File descriptors and ulimit
- [ ] `/proc`, `/sys` and sysctl
- [ ] cgroups and namespaces
- [ ] SELinux and AppArmor
- [ ] Production troubleshooting scenarios
- [ ] Hands-on terminal exercises
- [ ] Incident reports and RCA

**Preparation target:** You should be able to explain each essential concept, execute its commands independently, interpret the output and solve the production scenarios without relying on memorized answers.