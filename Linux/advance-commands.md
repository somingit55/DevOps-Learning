#### df (Disk Free)
- df (Disk Free) is used to check available and used disk space in a Linux file system.

#### df -h
- **-h** means Human readable format that shows the size of disk in KB MB GB
- ubuntu@ip-172-31-9-48:~$ df -h
- Filesystem       Size  Used Avail Use% Mounted on
- /dev/root        8.7G  3.0G  5.7G  35% /
- tmpfs            953M     0  953M   0% /dev/shm

#### Important options

Command	Use
df	    Disk space check
df -h	Disk space in GB/MB
df -T	File system type check
df -i	Inode usage check
df -h /	Root directory disk space check

**Meaning**
- Size = Total disk space (8 GB)
- Used = Used space (3 GB)
- Avail = Available space (5 GB)
- Use% = Used percentage (35%)
- Mounted on = Disk kis location par mounted hai (/)

#### du (Disk Usage)
- du (Disk Usage) is used to check the disk space used by files and directories in Linux.
- **du -sh foldername**

**Command Use**
- du	    Disk usage check
- du -h	    Size in KB, MB, GB
- du -s	    Total size only
- du -sh	Total size in readable format
- du -ah	Files aur folders ka size
- du -h --max-depth=1	Current directory ke first-level folders ka size

#### **df vs du**
df	                                du
Disk free space check karta hai.	File/folder disk usage check karta hai.
Filesystem ki information deta hai.	Directory aur files ka size batata hai.
df -h	                            du -sh foldername

**-h** means Human readable format that shows the size of disk in KB MB GB

#### Processes in Linux
- **Definition:** A process is a running instance of a program in Linux.
- Simple words mein: Jab aap koi command ya application run karte ho, to Linux uska ek process create karta hai.

#### PID (Process ID)
- Every running process has a unique process identification number.
- Example: **ps aux**

**Output:**

- USER    PID  %CPU  COMMAND
- root      1   0.0  systemd
- ubuntu  500   0.0  bash
- ubuntu  650   0.0  nginx

**Where:**
- PID 1 = Process ID 1
- PID 500 = Process ID 500
- PID 650 = Process ID 650

#### Important Process Commands

**Command Use**

ps	    Running processes show karta hai.
ps aux	All running processes show karta hai.
top	    Live processes monitor karta hai.
htop	Interactive process monitoring.
kill	Process ko stop karta hai.
kill -9	Forcefully process terminate karta hai.
pgrep	Process ID search karta hai.
pidof	Program ka process ID batata hai.
jobs	Background jobs show karta hai.
bg	    Job ko background mein run karta hai.
fg	    Job ko foreground mein laata hai.

#### Interview definitions:
- Process: A running instance of a program.
- PID: A unique identification number assigned to a process.
- Foreground: A process that runs in the foreground.
- Background: A process that runs in the background.
- Kill: A command used to terminate a process.

#### ps (Process Status)
- **Definition:** ps is used to display running processes.
- Use: Current terminal ke processes show karta hai.

#### top
- **Definition:** top is used to monitor running processes in real time.
- Use: CPU, RAM aur running processes live check karta hai.
- Exit: press q

#### htop
- **Definition:** htop is an interactive process monitoring tool.
- Use: Processes ko interactive way mein monitor aur manage karta hai.
**for Install**
- sudo apt install htop -y

#### fuser
- **Definition:** fuser is used to identify which processes are using a file or directory.
- Use: Check karta hai ki kaunsa process kisi file ko use kar raha hai.

#### ps aux
- **Definition:** ps aux displays all running processes in detail.
- Use: System ke sabhi users ke processes ki information show karta hai.

#### free -h
- Definition: free is used to check used and available RAM.
- Use: RAM aur Swap memory check karta hai.

**ubuntu@ip-172-31-9-48:~$ free -h**
               total        used        free      shared  buff/cache   available
Mem:           1.9Gi       496Mi       355Mi       2.7Mi       1.2Gi       1.4Gi
Swap:             0B          0B          0B

#### nohup
- Definition: nohup is used to run a command even after logging out from the terminal.
- Use: Terminal se logout hone ke baad bhi process run karta rehta hai.

#### kill
- Definition: kill is used to send a signal to a process.
- Use: PID 1234 wale process ko terminate karne ka request bhejta hai.

#### vmstat (Virtual Memory Statistics)
- Definition: vmstat is used to display system memory, CPU and process statistics.
- Use: Memory, CPU, swap aur system performance check karta hai.
- Har 2 seconds mein update dekhne ke liye: **vmstat 2**
- For Stop Ctrl + C.

### vmstat -a

**ubuntu@ip-172-31-9-48:~/linux-for-devops$ vmstat -a**

procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free  inact active   si   so    bi    bo   in   cs us sy id wa st gu
 2  0      0 361232 923676 332784    0    0     0    23  254    1  0  0 100  0  0  0


**vmstat Options:**
 -a, --active           active/inactive memory
 -f, --forks            number of forks since boot
 -m, --slabs            slabinfo
 -n, --one-header       do not redisplay header
 -s, --stats            event counter statistics
 -d, --disk             disk statistics
 -D, --disk-sum         summarize disk statistics
 -p, --partition <dev>  partition specific statistics
 -S, --unit <char>      define display unit
 -w, --wide             wide output
 -t, --timestamp        show timestamp
 -y, --no-first         skips first line of output
 -h, --help             display this help and exit
 -V, --version          output version information and exit

#### uname
- Displays basic information about the operating system and kernel.
- uname -a    # All system information
- uname -r    # Kernel version
- uname -m    # Machine architecture

#### uptime
- Shows how long the system has been running.

**uptime**
- 12:30:10 up 2 hours, 3 users, load average: 0.10, 0.20, 0.15

- up 2 hours = System 2 hours se running hai.
- 3 users = 3 users logged in hain.
- load average = System load information.

#### date
- Displays the current date and time.

#### who 
- Shows users currently logged into the system.
**Example output:**
- ubuntu  pts/0  2026-12-02 10:30

#### whoami
- Displays the username of the current login user.

**Difference:**
- who = Kaun-kaun logged in hai?
- whoami = Main kis user ke naam se logged in hoon?

#### which 
- Shows the location of an executable command.
**which python3**
**Example output:**
- /usr/bin/python3

#### id
- Displays user ID (UID), group ID (GID), and group membership.

**id**
**Example output:**
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)

- UID = User ID
- GID = Group ID
- Groups = User kin groups ka member hai.

#### sudo
- Runs a command with elevated privileges (usually as root).
- Example: sudo apt update
- Yahan sudo administrator permission ke saath command run karta hai.

#### shutdown
- Shuts down the system.
**Useful examples:**
- sudo shutdown -h now       # Immediately shutdown
- sudo shutdown +5           # Shutdown after 5 minutes
- sudo shutdown -c           # Cancel scheduled shutdown

#### reboot
- Restarts the system.
- Careful: shutdown aur reboot actual system ko band ya restart kar dete hain.

#### apt 
- It is for **Ubuntu / Debian**
- Advanced Package Tool; manages software packages.

- sudo apt update              # Update package list
- sudo apt upgrade             # Upgrade installed packages
- sudo apt install nginx       # Install software
- sudo apt remove nginx        # Remove software

#### yum 
- It is for **Older RHEL / CentOS systems**
- Yellowdog Updater Modified; package manager.

- sudo yum check-update
- sudo yum install nginx
- sudo yum remove nginx
- sudo yum update

#### dnf 
- It is used for **Fedora / Newer RHEL-based systems**
- Dandified YUM; modern package manager.

- sudo dnf check-update
- sudo dnf install nginx
- sudo dnf remove nginx
- sudo dnf upgrade
