# Week 1 Trainer Guide — Additions to Days 3, 4, and 5

The trainer's Week 1 guide has three classes: Linux fundamentals (Day 3), user management and monitoring (Day 4), and Bash scripting (Day 5). This file holds the material from that guide that the day notes do not yet cover, grouped by the day it belongs to.

---

## Day 3 Additions — Linux Fundamentals

### Background worth having

Linux is an open-source, Unix-like operating system **kernel**, created by Linus Torvalds in 1991. The kernel alone is not a usable system, so a **distribution** bundles it with software, a package manager, and defaults: Ubuntu, Debian, CentOS, and Arch are examples. It dominates servers, cloud infrastructure, and embedded devices, which is why a DevOps course is built on it.

The virtual machines used in this course are **Type 2 hypervisors**. The two kinds:

| | Type 1 (bare metal) | Type 2 (hosted) |
|---|---|---|
| Runs on | Directly on the hardware | On top of a normal operating system |
| Examples | VMware ESXi, Microsoft Hyper-V | VirtualBox, VMware Workstation |
| Typical use | Data centers and production servers | Laptops, labs, learning |

A VM is made of a virtual CPU, RAM, a disk image file, and a virtual network adapter. Its **snapshot** feature saves the whole machine state so it can be restored later, which is why a clean baseline snapshot is taken before experiments.

### Commands missing from the day notes

| Command | What it does |
|---|---|
| `touch file` | Creates an empty file if it does not exist. If it does exist, it only updates the modification time. |
| `cat file` | Prints a file's entire contents. Suited to small files. |
| `less file` | Opens a file one screen at a time. `Space` moves down a page, `b` up, `/word` searches, `n` jumps to the next match, `q` quits. The right tool for long files such as logs. |
| `ls -R dir` | Lists a directory and everything beneath it, recursively. |
| `cp -r src dst` | Copies a directory and its contents. Without `-r`, `cp` refuses to copy a directory. |
| `cd ~` | Goes to the home directory from anywhere (plain `cd` does the same). |

### `find` — searching by name, type, size, and age

```bash
find /var/log -name '*.log'                 # files whose name ends in .log
find /var/log -name '*.log' -mtime -7       # ...modified within the last 7 days
find ~ -type f -size +50M                   # regular files larger than 50 MB
find . -iname 'readme*'                     # case-insensitive name match
```

The first argument is where to start looking; the rest are tests that a file must pass. Common tests: `-name` (pattern, case-sensitive; `-iname` ignores case), `-type f` or `-type d` (files or directories), `-size +N` (larger than N, with `K`, `M`, `G` suffixes), `-mtime -N` (modified less than N days ago). Quote the pattern (`'*.log'`) so the shell does not expand the `*` before `find` sees it. Output can be redirected into a file like any command: `find ... > results.txt`.

### Creating several directories at once: brace expansion

```bash
mkdir -p ~/labs/week1/{scripts,data,logs}
```

Bash expands `{scripts,data,logs}` into three separate paths before `mkdir` runs, so this single command creates `~/labs/week1/scripts`, `~/labs/week1/data`, and `~/labs/week1/logs`, with `-p` creating the parent folders. There must be no spaces inside the braces. Ranges work too: `touch file{1..5}.txt` creates `file1.txt` through `file5.txt`. This is one of the shell's expansions, in the same family as `$(...)` and `${...}` from the scripting notes.

### Octal permissions worth memorizing

| Mode | Symbolic | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | Executables, scripts, and directories that others may enter |
| `644` | `rw-r--r--` | Ordinary files: the owner edits, everyone else reads |
| `600` | `rw-------` | Private files, such as SSH private keys |
| `700` | `rwx------` | Private directories, such as `~/.ssh` |

The 600 and 700 cases matter later in this course: SSH refuses to use a private key whose permissions let other users read it, which is why `~/.ssh/id_ed25519` must be `600`.

Reading a full permission string such as `-rwxr-xr--`: the first character is the type (`-` file, `d` directory, `l` symbolic link), followed by three triplets for owner, group, and others. Here the owner has `rwx`, the group has `r-x`, and others have only `r--`, which is mode `754`.

---

## Day 4 Additions — Users, Monitoring, and Process Control

### Users and groups

```bash
sudo useradd -m -s /bin/bash john      # -m creates the home directory, -s sets the login shell
sudo passwd john                       # set the password (interactive prompt)
sudo usermod -aG sudo john             # add john to the sudo group: administrator rights
sudo userdel -r john                   # delete the user AND their home directory (permanent)
sudo gpasswd -a alice devteam          # add alice to devteam (gpasswd -d removes)
```

The `-s /bin/bash` flag matters: without it, `useradd` on Ubuntu can leave a new account with the basic `/bin/sh` shell, which lacks the comforts of Bash.

Commands for looking at who is on the system:

| Command | What it shows |
|---|---|
| `id username` | UID, primary group, and every group the user belongs to |
| `who` | Who is logged in right now, from which terminal, and since when |
| `w` | Same, plus what each person is currently running and the load average |
| `last` | Login history, read from `/var/log/wtmp`; `last reboot` shows past reboots |

Listing every username on the machine by cutting the first field out of `/etc/passwd`:

```bash
cut -d: -f1 /etc/passwd
```

`-d:` sets the delimiter to a colon and `-f1` selects the first field, which is exactly the username in the seven-field line format covered earlier.

### Extra monitoring tools

| Command | Purpose |
|---|---|
| `htop` | A friendlier `top` with colors, mouse support, and scrolling. Install with `sudo apt install htop`. |
| `pgrep nginx` | Prints just the PID(s) of processes named `nginx`; `pgrep -a` also shows the command line. |
| `lscpu` | Detailed CPU information: architecture, cores, threads, cache sizes. `lscpu \| grep 'CPU(s)'` isolates the core count. |
| `vmstat 2 5` | Prints system statistics every 2 seconds, 5 times. |

Keys inside `top`: `q` quits, `k` kills a process (it prompts for the PID), `M` sorts by memory, `P` sorts by CPU, and `1` splits the CPU line per core.

Sorting `ps` output by CPU, two ways:

```bash
ps aux --sort=-%cpu | head -6          # header line plus the 5 busiest processes
ps aux | sort -k3 -rn | head -10       # same idea, using sort
```

In the second form, `-k3` sorts by the third column (`%CPU` in `ps aux` output), `-n` treats it as a number rather than text, and `-r` reverses the order so the largest comes first.

A `vmstat` line looks like this, and its columns group naturally:

```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
```

- `r` and `b`: processes running or waiting for CPU, and processes blocked (usually on disk).
- `swpd`, `free`, `buff`, `cache`: memory figures.
- `si` and `so`: memory swapped in from and out to disk. Sustained non-zero values mean the machine is short of RAM.
- `bi` and `bo`: blocks read from and written to disks.
- `in` and `cs`: interrupts and context switches per second.
- `us`, `sy`, `id`, `wa`, `st`: CPU time spent in user code, kernel code, idle, waiting on I/O, and stolen by the hypervisor. A high `wa` points at a slow disk; a high `st` on a VM means the host is oversubscribed.

The first line of `vmstat` output is an average since boot; the following lines are the live readings.

### Process control

**Signals** are messages sent to a process. `kill` sends them, despite its name:

| Signal | Number | Meaning |
|---|---|---|
| `SIGTERM` | 15 | A polite request to terminate. The process can catch it, clean up, and exit. This is the default for `kill`. |
| `SIGKILL` | 9 | Immediate termination by the kernel. The process cannot catch or ignore it, so nothing is cleaned up. |
| `SIGHUP` | 1 | "Hangup." Many daemons treat it as a request to reload their configuration. |
| `SIGINT` | 2 | What `Ctrl+C` sends. |

The standing rule: send `kill PID` (SIGTERM) first, and use `kill -9 PID` only if the process refuses to exit. `killall name` and `pkill name` act on every process with that name.

**Background jobs:**

```bash
sleep 300 &        # the trailing & runs the command in the background
jobs               # list this shell's background jobs, numbered [1], [2]...
fg %1              # bring job 1 to the foreground
bg %1              # resume a stopped job in the background
kill %1            # signal a job by its job number instead of its PID
```

`Ctrl+Z` suspends the foreground program, after which `bg` lets it continue in the background.

**Priority:** the "niceness" value of a process, from -20 (highest priority) to 19 (lowest), defaults to 0. A higher number is "nicer": the process yields CPU time to others. Only root can assign a negative value.

```bash
nice -n 10 ./heavy_job.sh        # start a command at lower priority
renice -n 5 -p 1234              # change the priority of a running process
```

**Surviving logout:** a process started from a terminal normally receives SIGHUP when the session closes and dies with it. `nohup` makes it ignore that signal:

```bash
nohup ./long_job.sh > output.log 2>&1 &
```

Without the redirection, output goes to a file called `nohup.out`.

---

## Day 5 Additions — Bash Scripting

### `for` loops

```bash
# over a list of words
for FRUIT in apple banana cherry; do
    echo "I like $FRUIT"
done

# C-style counting loop (a Bash feature)
for (( i=1; i<=5; i++ )); do
    echo "Count: $i"
done

# over files matching a pattern
for FILE in ~/labs/week1/data/*.txt; do
    echo "Processing: $FILE"
    wc -l "$FILE"
done
```

In the third form, the shell expands the `*.txt` pattern into the list of matching filenames before the loop starts. Quoting `"$FILE"` inside the loop keeps filenames with spaces from being split apart, as in the earlier notes on spaces in filenames. `wc -l` counts the lines in a file.

### Script arguments and exit codes

A script can receive values on the command line, available through special variables:

| Variable | Holds |
|---|---|
| `$0` | The script's own name |
| `$1`, `$2`, ... | The first, second, ... argument |
| `$#` | How many arguments were given |
| `$@` | All the arguments |
| `$?` | The exit status of the most recent command: `0` means success, anything else means failure |

```bash
#!/bin/bash
if [ $# -eq 0 ]; then
    echo "Usage: $0 <filename>"
    exit 1                    # a non-zero exit code signals failure to whoever called the script
fi
echo "Processing $1"
```

Running `./script.sh report.txt` sets `$1` to `report.txt`. Exit codes are how pipelines (including Jenkins and GitHub Actions) learn whether a script succeeded: a job fails when a step exits non-zero.

### Functions

```bash
greet_user() {
    local NAME=$1                       # $1 here is the function's first argument
    echo "Hello, $NAME! Welcome to the system."
}

greet_user "Alice"
greet_user "Bob"
```

Rules worth knowing: a function must be defined before the line that calls it; `$1`, `$2` inside a function refer to the arguments passed to the function, not the script; and `local` restricts a variable to the function, so it does not leak into or overwrite the rest of the script. A function reports back in two ways: through its exit status (`return 0`), or by printing a value that the caller captures with `RESULT=$(my_function)`.

### Reading a number out of a command: the disk-check pipeline

The guide's disk-check function relies on this one line:

```bash
USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
```

Taking it apart, with sample output at each stage:

1. `df /` reports on the root filesystem:
   ```
   Filesystem     1K-blocks    Used Available Use% Mounted on
   /dev/sda1       41152736 5120000  34000000  14% /
   ```
2. `awk 'NR==2 {print $5}'` selects text from that output. `NR` is the current line number, so `NR==2` means "only the second line" (skipping the header), and `{print $5}` prints the fifth whitespace-separated field, which gives `14%`.
3. `tr -d '%'` deletes every `%` character, leaving `14`.
4. `$(...)` captures the result into `USAGE`, and now `[ $USAGE -gt 80 ]` works, because it is a plain number. A value with a `%` sign could not be compared numerically.

The full function:

```bash
check_disk() {
    local THRESHOLD=$1
    USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
    if [ $USAGE -gt $THRESHOLD ]; then
        echo "WARNING: Disk at ${USAGE}% (threshold: ${THRESHOLD}%)"
    else
        echo "OK: Disk at ${USAGE}%"
    fi
}

check_disk 80
```

The braces in `${USAGE}%` keep the variable name separate from the literal `%` that follows it.

### The class project: a system report script

```bash
#!/bin/bash
# system_report.sh - Simple System Health Check

REPORT_FILE=~/labs/week1/logs/system_report_$(date +%Y%m%d_%H%M%S).txt

print_header() {
    echo '===============================' >> $REPORT_FILE
    echo "  $1" >> $REPORT_FILE
    echo '===============================' >> $REPORT_FILE
}

print_header 'SYSTEM INFORMATION'
echo "Hostname    : $(hostname)" >> $REPORT_FILE
echo "OS          : $(uname -o)" >> $REPORT_FILE
echo "Kernel      : $(uname -r)" >> $REPORT_FILE
echo "Date/Time   : $(date)" >> $REPORT_FILE
echo "Uptime      : $(uptime -p)" >> $REPORT_FILE
echo "Logged In   : $(who | wc -l) user(s)" >> $REPORT_FILE

print_header 'CPU LOAD'
uptime >> $REPORT_FILE

print_header 'MEMORY USAGE'
free -h >> $REPORT_FILE

print_header 'DISK USAGE'
df -h >> $REPORT_FILE

print_header 'TOP 5 PROCESSES BY CPU'
ps aux --sort=-%cpu | head -6 >> $REPORT_FILE

echo "Report saved to: $REPORT_FILE"
cat $REPORT_FILE
```

The pieces worth understanding:

- **`>` versus `>>`.** A single `>` overwrites the file each time, so only the last line written would survive. `>>` appends, which is what a report built up line by line needs. The report is the one place where nothing should be overwritten.
- **Timestamped filename.** `$(date +%Y%m%d_%H%M%S)` produces something like `20260115_143022`, so every run creates a new file instead of replacing the last one.
- **`print_header` is a function used three ways.** It takes the title as `$1` and prints it between two rows of `=` characters, which keeps the section headings consistent without repeating the three lines each time.
- **`uptime -p`** prints uptime in plain words ("up 3 hours, 12 minutes"). **`uname -o`** gives the operating system name and **`uname -r`** the kernel version.
- **`who | wc -l`** counts the lines `who` prints, which is the number of logged-in sessions.
- **`head -6`** keeps six lines because the first line of `ps` output is the column header, leaving the five busiest processes.
- The final `cat` shows the finished report on screen after it has been saved.
