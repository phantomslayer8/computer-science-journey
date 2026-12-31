# Resource Monitoring

> Learn how to inspect CPU, memory, disk usage, and running processes on a Linux system.

<p align="center">
  <strong>Monitor resources · Understand processes · Manage tasks safely</strong>
</p>

---

## Contents

- [1. What is resource monitoring?](#1-what-is-resource-monitoring)
- [2. CPU usage](#2-cpu-usage)
- [3. Memory usage](#3-memory-usage)
- [4. Disk usage](#4-disk-usage)
- [5. Running processes](#5-running-processes)
- [6. `ps` — View processes](#6-ps--view-processes)
- [7. `top` — Monitor processes in real time](#7-top--monitor-processes-in-real-time)
- [8. `free` — Check memory](#8-free--check-memory)
- [9. `uptime` — Check system activity](#9-uptime--check-system-activity)
- [10. Basic process management with `kill`](#10-basic-process-management-with-kill)
- [11. Useful commands and safe practices](#11-useful-commands-and-safe-practices)

## 1. What is resource monitoring?

A Linux system uses hardware resources to run programs and services. **Resource monitoring** means checking how those resources are being used.

The main resources to observe are:

- **CPU:** processing capacity used by running tasks.
- **Memory (RAM):** working space used by programs and the kernel.
- **Disk space:** storage available for files and applications.
- **Processes:** running instances of programs.

Monitoring helps you understand system activity, investigate slowdowns, and identify which programs are using resources.

## 2. CPU usage

The **Central Processing Unit (CPU)** executes instructions. When programs perform work, they use CPU time.

CPU usage is commonly shown as a percentage. A process using one full logical CPU core can appear as approximately 100% in some process monitors, even on a multi-core system.

Useful ways to inspect CPU activity include:

```bash
top
```

The `top` display includes an overall CPU summary and per-process CPU usage.

You can also check how many processing units are available:

```bash
nproc
```

High CPU usage is not automatically a problem. A program may temporarily use substantial CPU while performing a task. Look at how long the usage continues and whether the system is responding as expected.

## 3. Memory usage

**RAM (Random Access Memory)** stores data that running programs and the operating system need to access.

Check memory usage with:

```bash
free -h
```

The `-h` option displays values in human-readable units.

Important columns include:

| Column | Meaning |
|---|---|
| `total` | Total recognised memory. |
| `used` | Memory currently used, according to the tool's calculation. |
| `free` | Memory not currently in use. |
| `shared` | Memory mainly used by temporary filesystems such as tmpfs. |
| `buff/cache` | Memory used for buffers and cache. |
| `available` | Estimate of memory available for starting new applications without swapping. |

Linux uses otherwise-unused memory for caching to improve performance. Therefore, a low `free` value by itself does not mean the system is running out of memory. The `available` value is often more useful when judging memory pressure.

## 4. Disk usage

Disk monitoring helps you understand how much storage is used and which directories contain large amounts of data.

### Check filesystem space with `df`

```bash
df -h
```

This shows the space used and available on mounted filesystems in human-readable units.

To check the filesystem containing your current directory:

```bash
df -h .
```

### Check directory sizes with `du`

```bash
du -sh directory_name
```

- `-s` displays a summary for the directory.
- `-h` uses human-readable units.

To see the sizes of items in the current directory:

```bash
du -h --max-depth=1 .
```

Remember: `df` reports filesystem space, while `du` estimates space used by files and directories. Their results can differ because of filesystem details, deleted-but-open files, and permissions.

## 5. Running processes

A **process** is an instance of a program being executed. Each process has a Process ID (PID), which the operating system uses to identify it.

Processes can be started by users, services, or the operating system. They may run in the foreground or background.

Some useful process concepts:

- **PID:** unique process identifier while the process exists.
- **PPID:** process ID of the parent process.
- **Foreground process:** connected to the current terminal session.
- **Background process:** runs without occupying the terminal prompt in the usual way.
- **Process state:** indicates whether a process is running, sleeping, stopped, or in another state.

### Process vs thread

A **process** is a running program with its own virtual address space and resources. A **thread** is an execution path within a process. Threads in the same process share much of that process's memory and resources, while each thread has its own execution state and stack.

A process can contain one or more threads. This distinction matters when monitoring applications because a tool may show process-level information or individual threads, depending on its options.

A process listing can help you identify what is running and how much CPU or memory it is using.

## 6. `ps` — View processes

The `ps` command displays information about processes.

Show processes associated with the current terminal:

```bash
ps
```

Show a detailed list of processes:

```bash
ps aux
```

Common columns include:

| Column | Meaning |
|---|---|
| `USER` | User account associated with the process. |
| `PID` | Process ID. |
| `%CPU` | CPU usage percentage. |
| `%MEM` | Percentage of physical memory used. |
| `STAT` | Process state. |
| `COMMAND` | Command that started the process. |

Search the process list for a name:

```bash
ps aux | grep firefox
```

This is a simple text search; it may also match the `grep` command itself. Another option is:

```bash
pgrep -a firefox
```

Replace `firefox` with the process name you want to inspect.

## 7. `top` — Monitor processes in real time

The `top` command provides a live, updating view of system activity.

```bash
top
```

It displays information such as:

- System uptime and load averages.
- Number of running and other processes.
- CPU activity.
- Memory and swap usage.
- Per-process CPU and memory consumption.

Useful keys while `top` is running:

| Key | Action |
|---|---|
| `q` | Quit `top`. |
| `P` | Sort by CPU usage. |
| `M` | Sort by memory usage. |
| `k` | Open the process-kill prompt. Use carefully. |

You can also start with a specific process view or use other monitoring tools, but `top` is a useful built-in starting point.

## 8. `free` — Check memory

The `free` command reports physical memory and swap usage.

```bash
free
free -h
free -h -s 2
```

The final command refreshes the display every two seconds. Press `Ctrl+C` to stop it.

Swap is disk-backed space that Linux can use to support memory management when needed. Swap usage does not necessarily mean there is a problem; consider it alongside available RAM and overall system performance.

## 9. `uptime` — Check system activity

The `uptime` command displays how long the system has been running, the number of logged-in users, and the load averages.

```bash
uptime
```

Example:

```text
10:30:00 up 2 days,  3:15,  1 user,  load average: 0.42, 0.35, 0.28
```

The three load averages represent approximate system load over the last 1, 5, and 15 minutes.

Load average is not the same as CPU percentage. It reflects tasks running or waiting for CPU time, and on Linux also tasks in certain uninterruptible states. Interpret it in relation to the number of available CPU cores and the system's workload.

## 10. Basic process management with `kill`

The `kill` command sends a signal to a process. Despite its name, it does not always immediately terminate a process.

First, identify the process and its PID:

```bash
ps aux
```

Then, ask a process you own to terminate normally:

```bash
kill PID
```

Replace `PID` with the actual process ID. Without an explicit signal, `kill` sends **SIGTERM**, which gives the process an opportunity to shut down cleanly.

Check signal names:

```bash
kill -l
```

A process may take a little time to exit. Check whether it is still present:

```bash
ps -p PID
```

**Important safety points:**

- Only signal processes you own or are authorised to manage.
- Confirm the PID before sending a signal; PIDs can change and may refer to a different process later.
- Prefer the normal `kill PID` request first, allowing the program to clean up.
- Avoid forceful termination unless there is a clear reason and you understand the consequences. It can cause unsaved work to be lost.
- Do not use `sudo` to terminate system processes unless you understand the service and have permission to administer the machine.

## 11. Useful commands and safe practices

| Command | What it does |
|---|---|
| `top` | Displays live process and resource information. |
| `ps aux` | Lists detailed process information. |
| `pgrep -a name` | Finds processes by name and shows their commands. |
| `free -h` | Displays memory and swap information. |
| `df -h` | Displays filesystem space usage. |
| `du -sh directory` | Displays a directory's total size. |
| `uptime` | Shows uptime and load averages. |
| `nproc` | Shows the number of available processing units. |
| `kill PID` | Sends the default termination signal to a process. |
| `kill -l` | Lists available signal names. |

### Common mistakes

- **Treating high CPU usage as automatically bad:** identify the process and understand what work it is doing.
- **Assuming low free RAM means memory is exhausted:** check the `available` value.
- **Confusing disk capacity with directory size:** use `df` for filesystems and `du` for directories.
- **Misreading load average as CPU percentage:** load average is a different measure.
- **Sending a signal to the wrong PID:** verify the process before using `kill`.
- **Forcefully stopping programs too quickly:** allow normal termination first.

### Remember

Use `top` and `ps` to inspect processes, `free` to check memory, `df` and `du` to inspect storage, and `uptime` to understand system activity. Use `kill` carefully when a process needs to be asked to stop.

---

*Observe the system before changing it.*
