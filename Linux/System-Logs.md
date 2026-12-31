# System Logs

> Learn how Linux records system activity, where log files are stored, and how to inspect messages when understanding or troubleshooting a system.

<p align="center">
  <strong>Read system messages · Find useful events · Understand what happened</strong>
</p>

---

## Contents

- [1. What are system logs?](#1-what-are-system-logs)
- [2. The `/var/log` directory](#2-the-varlog-directory)
- [3. `journalctl` — Read the system journal](#3-journalctl--read-the-system-journal)
- [4. `dmesg` — View kernel messages](#4-dmesg--view-kernel-messages)
- [5. Viewing and searching logs](#5-viewing-and-searching-logs)
- [6. Understanding log entries](#6-understanding-log-entries)
- [7. Useful commands and safe practices](#7-useful-commands-and-safe-practices)

## 1. What are system logs?

**System logs** are records of events and messages produced by the operating system, services, and applications.

They help administrators and users understand what a system has been doing. Logs can record normal activity, warnings, errors, service events, authentication events, and hardware or kernel messages.

Logs are useful for:

- Investigating why a service failed to start.
- Understanding system startup and shutdown events.
- Checking whether a device or driver reported a problem.
- Reviewing authentication and other security-related events.
- Troubleshooting unexpected behaviour.

**Remember:** A log entry is evidence of an event or message, not automatically proof of its cause. Read it in context and compare related entries.

## 2. The `/var/log` directory

On many Linux distributions, `/var/log` is a common location for system and application log files.

The `/var` directory stores variable data that changes while the system is running. The `log` directory contains log data maintained by the system and installed software.

Explore it with:

```bash
ls -lah /var/log
```

Some files and directories you may encounter include:

| Path | Common purpose |
|---|---|
| `/var/log/syslog` | General system messages on systems that use this file. |
| `/var/log/auth.log` | Authentication and authorisation-related messages on some Debian-based systems. |
| `/var/log/kern.log` | Kernel messages on systems that write them to this file. |
| `/var/log/dpkg.log` | Package installation, upgrade, and removal activity recorded by dpkg. |
| `/var/log/apt/` | APT history and terminal records. |
| `/var/log/journal/` | Persistent systemd journal data, when persistent journal storage is enabled. |

**Important:** The exact files depend on the distribution and logging configuration. Some systems use the systemd journal as their main log store and may not have every traditional text log file listed above.

### Reading a log file

You can use the file-viewing commands learned earlier:

```bash
less /var/log/dpkg.log
```

To display the most recent lines:

```bash
tail /var/log/dpkg.log
```

Some logs contain sensitive information and are readable only by root or members of an authorised group. Use elevated privileges only when you have permission and a genuine need.

## 3. `journalctl` — Read the system journal

Many modern Linux distributions use **systemd-journald**, a service that collects and stores log messages in the systemd journal.

The `journalctl` command is used to query and display these journal entries.

### View journal entries

```bash
journalctl
```

This displays available journal entries, usually in a pager.

To display the most recent entries:

```bash
journalctl -n 20
```

To display entries without opening a pager:

```bash
journalctl --no-pager
```

### View logs from the current boot

```bash
journalctl -b
```

The `-b` option selects the current boot. To inspect the previous boot, if its journal data is available:

```bash
journalctl -b -1
```

### Follow new log messages

```bash
journalctl -f
```

This follows the journal and displays new entries as they arrive. Press `Ctrl+C` to stop following.

### Filter by time

```bash
journalctl --since "1 hour ago"
journalctl --since "2026-12-31 09:00:00"
journalctl --since today
```

You can also set an end time:

```bash
journalctl --since "2026-12-31 09:00:00" --until "2026-12-31 10:00:00"
```

Use a date and time appropriate to your system when practising.

### View logs for a service

Use the `-u` option followed by a systemd unit name:

```bash
journalctl -u ssh
```

For recent entries from that service:

```bash
journalctl -u ssh -n 30
```

The unit name varies by distribution and service. If a unit has a different name on your system, use its actual name.

### View kernel messages in the journal

```bash
journalctl -k
```

This filters the journal to kernel messages for the selected boot. You can combine filters, for example:

```bash
journalctl -k -b
```

### Filter by priority

Journal priorities range from 0 (most severe) to 7 (debug):

| Priority | Name | Meaning |
|---:|---|---|
| 0 | `emerg` | System is unusable. |
| 1 | `alert` | Action is required immediately. |
| 2 | `crit` | Critical condition. |
| 3 | `err` | Error condition. |
| 4 | `warning` | Warning condition. |
| 5 | `notice` | Normal but significant event. |
| 6 | `info` | Informational message. |
| 7 | `debug` | Debugging message. |

Show warning messages and more severe priorities:

```bash
journalctl -p warning
```

**Remember:** `journalctl` supports combining filters. For example, you can inspect warning-level messages from a particular service during the current boot.

## 4. `dmesg` — View kernel messages

The **kernel** reports messages about hardware, device drivers, and other low-level system activity. The `dmesg` command displays the kernel's message ring buffer.

View kernel messages:

```bash
dmesg
```

Use human-readable timestamps:

```bash
dmesg -T
```

Show only the most recent lines:

```bash
dmesg | tail
```

Search for a term:

```bash
dmesg | grep -i usb
```

This example searches for messages containing `usb`, without case sensitivity.

### `dmesg` and `journalctl -k`

Both can help you inspect kernel messages, but they are not exactly the same interface:

- `dmesg` reads the kernel message buffer.
- `journalctl -k` queries kernel messages stored in the systemd journal.

Access to kernel messages may be restricted by system security settings. If a command reports that permission is denied, do not try to bypass the restriction; use an authorised administrator account when appropriate.

**Note:** Human-readable timestamps from `dmesg -T` may be unreliable after system suspend or resume. Use journal timestamps when you need to correlate events precisely.

## 5. Viewing and searching logs

Logs can contain thousands of entries. Narrowing the output makes it easier to find relevant information.

### Search a text log with `grep`

```bash
grep -i "error" /var/log/dpkg.log
```

Search recursively through readable log files in a directory:

```bash
grep -Rin "failed" /var/log/
```

Some files may be inaccessible, binary, or compressed. Permission warnings do not necessarily mean the search command itself is broken.

### Combine journal filters

Show recent messages from the current boot:

```bash
journalctl -b -n 50
```

Show errors from the current boot:

```bash
journalctl -b -p err
```

Show messages from a service since a chosen time:

```bash
journalctl -u ssh --since today
```

Follow a service's new messages:

```bash
journalctl -u ssh -f
```

### Read rotated or compressed logs

Log files may be rotated to prevent them from growing indefinitely. Older logs can have suffixes such as `.1` or date-based names. Some rotated logs are compressed and may end in `.gz`.

For a compressed text log, use:

```bash
zless /var/log/example.log.2.gz
```

The actual filename will depend on the system. Do not assume that every log is stored as a plain, uncompressed file.

## 6. Understanding log entries

A log entry usually contains a timestamp, a source or service name, and a message. The exact format depends on the logging system.

Example of a traditional syslog-style entry:

```text
Dec 31 10:15:22 workstation sshd[1420]: Accepted publickey for user
```

Breakdown:

| Part | Meaning |
|---|---|
| `Dec 31 10:15:22` | Date and time when the message was recorded. |
| `workstation` | Hostname of the system. |
| `sshd` | Program or service that produced the message. |
| `[1420]` | Process ID associated with the message. |
| `Accepted publickey for user` | Message describing the event. |

A journal entry can also include structured fields such as the unit name, process ID, priority, and boot ID.

### What to look for

When reading an unfamiliar entry, ask:

1. **When did it happen?** Check the timestamp and time range.
2. **Which component reported it?** Look for the service, process, or kernel source.
3. **What does the message say?** Read the complete message rather than only one keyword.
4. **What is its priority?** A warning or error may need investigation, but its context matters.
5. **Are there related messages?** Check entries immediately before and after it.
6. **Does it happen repeatedly?** Repeated events may help identify a pattern.

### Warnings and errors

A warning does not always mean a system is failing. It may describe a recoverable condition or something that needs attention later.

An error indicates that an operation encountered a problem, but the message alone may not explain the root cause. Check related entries, the service status, and whether the issue can be reproduced.

**Remember:** Use timestamps, source names, priorities, and surrounding messages together. Avoid drawing conclusions from a single log line.

## 7. Useful commands and safe practices

| Command | Purpose |
|---|---|
| `ls -lah /var/log` | Lists log files and directories. |
| `less /var/log/example.log` | Reads a text log using a pager. |
| `tail /var/log/example.log` | Displays the latest lines of a text log. |
| `journalctl` | Displays journal entries. |
| `journalctl -b` | Displays entries from the current boot. |
| `journalctl -u name` | Displays entries for a systemd unit. |
| `journalctl -p warning` | Displays warning-level and more severe entries. |
| `journalctl -f` | Follows new journal entries. |
| `journalctl -k` | Displays kernel messages from the journal. |
| `dmesg -T` | Displays kernel buffer messages with human-readable timestamps. |
| `grep -i "term" file` | Searches a text file without case sensitivity. |
| `zless file.gz` | Reads a compressed text log. |

### Common mistakes

- **Assuming every system has the same log files:** locations and logging configuration vary.
- **Confusing `dmesg` with the entire system log:** it focuses on kernel messages.
- **Treating every warning as a critical failure:** investigate the surrounding context.
- **Ignoring timestamps:** events need to be placed in the correct time order.
- **Assuming old logs are always available:** journal retention and log rotation affect what is stored.
- **Sharing logs without checking them:** logs can contain usernames, hostnames, IP addresses, paths, and other sensitive information.

### Safe practices

- Read logs before making system changes.
- Use narrow time ranges and service filters to reduce unnecessary output.
- Do not edit or delete system logs to hide activity.
- Avoid sharing raw logs publicly without reviewing and removing sensitive information.
- Use administrator privileges only when authorised and necessary.

### Remember

Use `/var/log` to explore traditional log files, `journalctl` to query the systemd journal, and `dmesg` to inspect kernel messages. Read each entry in context before deciding what it means.

---

<p align="center">
  <strong>Observe the messages. Understand the events. Troubleshoot carefully.</strong>
</p>
