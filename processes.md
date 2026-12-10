# Linux Administration – Notes 02: Process Administration

## 1. What is a process?
A **process** is a program that is currently running. Every process has a unique Process ID (PID).

Examples: a running browser, `python app.py`, or a background system service.

## 2. PID and PPID
- **PID (Process ID):** Identifies a process.
- **PPID (Parent Process ID):** Identifies the process's parent.

Example:
```text
PID    PPID   COMMAND
1200   900    bash
2500   1200   sleep
```
Here, `bash` started `sleep`; the `sleep` process has PID `2500` and PPID `1200`.

Useful commands:
```bash
ps
ps -ef
ps aux
pstree -p
pgrep sleep
pidof brave
```
- `ps`: Show processes.
- `ps -ef` / `ps aux`: Show detailed process lists.
- `pstree -p`: Show process hierarchy with PIDs.
- `pgrep`: Find process IDs by name.
- `pidof`: Find the PID(s) of a program.

## 3. Parent, child, orphan and zombie processes
- **Parent:** Starts another process.
- **Child:** A process started by another process.
- **Orphan:** A child whose parent exits while it is still running. It is reparented to an appropriate subreaper, usually PID 1 (`systemd`).
- **Zombie:** A process that has exited, but whose parent has not collected its exit status using `wait()` or a related call.

A zombie is already finished; it is not actively consuming CPU.

## 4. Process states
Inspect states with:
```bash
ps -eo pid,ppid,stat,comm
```

| State | Meaning |
|---|---|
| `R` | Running or ready to run |
| `S` | Interruptible sleep; waiting for an event |
| `D` | Uninterruptible sleep; commonly waiting for I/O |
| `T` | Stopped or traced |
| `Z` | Zombie |

Notes:
- `S` is normal for many processes that are waiting.
- `D` can occur while waiting for disk or other I/O.
- A process in `D` state may not disappear immediately after `SIGKILL`; it must first leave the uninterruptible wait.

## 5. Signals and process termination
The `kill` command sends a signal; it does not always mean “terminate.”

| Signal | Number | Purpose |
|---|---:|---|
| `SIGHUP` | 1 | Hangup; some programs use it to reload configuration |
| `SIGTERM` | 15 | Requests graceful termination |
| `SIGKILL` | 9 | Forces termination; cannot be caught or ignored |
| `SIGSTOP` | 19 on common Linux architectures | Stops a process |
| `SIGCONT` | 18 on common Linux architectures | Resumes a stopped process |

Examples:
```bash
kill 2500
kill -TERM 2500
kill -9 2500
kill -STOP 2500
kill -CONT 2500
```

Recommended approach:
1. Try `kill PID` (sends `SIGTERM` by default).
2. Check whether the process stopped.
3. Use `kill -9 PID` only if graceful termination does not work and force is appropriate.

## 6. Foreground and background jobs
- **Foreground:** Runs attached to the current terminal and occupies the shell until it finishes or is suspended.
- **Background:** Runs without occupying the shell prompt.

```bash
sleep 300
sleep 300 &
```
The first runs in the foreground; the second starts in the background.

| Command / shortcut | Purpose |
|---|---|
| `jobs` | List jobs started by the current shell |
| `Ctrl + Z` | Suspend the foreground job |
| `bg` | Resume a suspended job in the background |
| `fg` | Bring a job to the foreground |
| `command &` | Start a command in the background |

Example:
```bash
sleep 300
# Press Ctrl + Z
jobs
bg
jobs
fg
```

## 7. CPU and memory monitoring

| Command | Purpose |
|---|---|
| `top` | Live process and resource monitor |
| `htop` | Interactive monitor, if installed |
| `free -h` | RAM and swap usage |
| `ps aux` | Detailed process list |
| `uptime` | Uptime and load averages |
| `vmstat` | System, memory and CPU statistics |
| `nproc` | Number of available processing units |

Find CPU-heavy processes:
```bash
ps aux --sort=-%cpu | head
```

Find memory-heavy processes:
```bash
ps aux --sort=-%mem | head
```

Inspect one process:
```bash
ps -fp 2500
ps -p 2500 -o pid,ppid,user,%cpu,%mem,stat,cmd
```

### Important `top` fields

| Field | Meaning |
|---|---|
| `PID` | Process ID |
| `USER` | Process owner |
| `%CPU` | CPU usage |
| `%MEM` | Memory usage as a percentage of physical RAM |
| `RES` | Resident physical memory used |
| `VIRT` | Virtual memory size |
| `S` | Process state |
| `COMMAND` | Process name / command |

Useful keys inside `top`:
- `P`: Sort by CPU usage.
- `M`: Sort by memory usage.
- `k`: Send a signal to a process.
- `q`: Quit.

**Memory tip:** In `free -h`, check `available`, not only `free`. Linux uses otherwise-unused RAM for cache, which can be reclaimed when needed.

## 8. Load average
Check it with:
```bash
uptime
```

Example:
```text
load average: 2.50, 3.10, 2.80
```
The values represent average system load over 1, 5 and 15 minutes.

Load average is **not CPU percentage**. It reflects tasks that are runnable or waiting for CPU, as well as tasks in uninterruptible sleep (`D` state).

Interpret it in relation to the number of CPU cores. For example, a load average of `8` on a 4-core system may indicate more work than the CPUs can handle. Check CPU usage and I/O wait before concluding that CPU is the bottleneck.

Check available processing units:
```bash
nproc
```

## 9. Basic process troubleshooting workflow
If a server or application is slow, investigate before killing or restarting anything:

```bash
uptime
free -h
top
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

Then inspect a suspicious process:
```bash
ps -p PID -o pid,ppid,user,%cpu,%mem,stat,cmd
```

A sensible approach:
1. Check system load.
2. Check RAM and swap usage.
3. Identify CPU-heavy and memory-heavy processes.
4. Inspect the process and determine whether its resource usage is expected.
5. Take an appropriate action; do not kill a process just because its usage is high.

## 10. Practical exercise
Start a test process:
```bash
sleep 500 &
```

Find its PID:
```bash
pgrep sleep
```

Inspect it:
```bash
ps -eo pid,ppid,stat,%cpu,%mem,comm | grep sleep
```

Stop it gracefully (replace `PID` with the actual process ID):
```bash
kill PID
```

Verify that it stopped:
```bash
pgrep sleep
```
No output from `pgrep` means no matching `sleep` process was found.

## Commands worth memorising
```bash
ps aux
ps -ef
ps -eo pid,ppid,stat,comm
pstree -p
pgrep sleep
ps -fp PID
top
free -h
uptime
nproc
kill PID
jobs
```

**Next topic:** Services and Boot Administration — `systemd`, `systemctl`, `journalctl`, service management and boot troubleshooting.
