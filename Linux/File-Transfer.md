# File Transfer

> Learn how to move files between Linux systems securely and synchronize directories using SSH-based tools.

<p align="center">
  <strong>Transfer files · Synchronize directories · Protect data in transit</strong>
</p>

---

## Contents

- [1. What is file transfer?](#1-what-is-file-transfer)
- [2. SCP](#2-scp)
- [3. Rsync](#3-rsync)
- [4. Transferring files between systems](#4-transferring-files-between-systems)
- [5. Synchronizing directories](#5-synchronizing-directories)
- [6. Understanding secure file transfers](#6-understanding-secure-file-transfers)
- [7. Useful commands and safe practices](#7-useful-commands-and-safe-practices)

## 1. What is file transfer?

File transfer means copying files from one computer to another over a network.

For Linux systems, two commonly used command-line tools are:

- `scp`: copies files and directories between systems using SSH.
- `rsync`: transfers and synchronizes files efficiently. It can use SSH for secure remote transfers.

Both tools are useful when working with a computer you own or a remote system you are authorised to access.

## 2. SCP

**SCP (Secure Copy Protocol)** is a command-line tool for copying files between local and remote systems over an SSH connection.

It uses SSH to protect the transfer while data travels across the network.

### Basic syntax

Local to remote:

```
scp source_file username@hostname:/remote/directory/
```

Remote to local:

```
scp username@hostname:/remote/path/file destination/
```

### Copy a file to a remote system

```
scp notes.txt student@example.com:/home/student/
```

This copies `notes.txt` from the local machine to the remote user's home directory.

### Copy a file from a remote system

```
scp student@example.com:/home/student/notes.txt .
```

The dot (`.`) means the current local directory.

### Copy a directory

Use the recursive option `-r` to copy a directory and its contents:

```
scp -r project/ student@example.com:/home/student/
```

### Use a specific SSH port

Use `-P` (uppercase P) to specify the remote SSH port:

```
scp -P 2222 notes.txt student@example.com:/home/student/
```

The port must match the SSH server configuration.

## 3. Rsync

**Rsync** is a tool for copying and synchronizing files and directories.

It is especially useful when a directory changes over time because it can transfer only the parts that need updating instead of copying everything again.

Rsync can work locally or use SSH to communicate with a remote system.

### Basic syntax

```
rsync [options] source destination
```

### Copy a local file to a remote system

```
rsync notes.txt student@example.com:/home/student/
```

### Copy a remote file to the local system

```
rsync student@example.com:/home/student/notes.txt .
```

### Common options

| Option | Purpose |
|---|---|
| `-a` | Archive mode; preserves common file attributes and copies directories recursively. |
| `-v` | Displays details about the transfer. |
| `-h` | Shows sizes in a human-readable format. |
| `-z` | Compresses data during transfer. |
| `-n` | Dry run; shows what would happen without making changes. |
| `--progress` | Displays transfer progress. |
| `--delete` | Deletes destination files that are absent from the source. Use with great care. |

Options can be combined. For example:

```
rsync -avh --progress notes/ backup/
```

This synchronizes the contents of the local `notes/` directory into `backup/`, showing details and progress.

## 4. Transferring files between systems

Both SCP and Rsync can transfer files over SSH.

### SCP example

```
scp report.txt student@192.0.2.10:/home/student/
```

### Rsync example

```
rsync -avh report.txt student@192.0.2.10:/home/student/
```

The address `192.0.2.10` is reserved for documentation examples. Replace it with the address of a system you are authorised to access.

### Use a different SSH port with Rsync

Rsync accepts SSH options through `-e`:

```
rsync -avh -e "ssh -p 2222" report.txt student@example.com:/home/student/
```

This tells rsync to use SSH on port 2222.

## 5. Synchronizing directories

Directory synchronization keeps a destination directory updated with the contents of a source directory.

For example, you may want to keep a backup directory on another computer up to date.

### Synchronize a directory

```
rsync -avh project/ student@example.com:/home/student/project/
```

The trailing slash after `project/` means “copy the contents of this directory.” Without that trailing slash, rsync treats the source directory itself as the item to place at the destination.

### Preview changes with a dry run

Before performing a transfer, use `-n` to see what rsync would do:

```
rsync -avhn project/ student@example.com:/home/student/project/
```

A dry run does not make the planned changes. It is a useful check before synchronizing important data.

### Understand the delete option

The `--delete` option removes destination files that do not exist in the source.

```
rsync -avhn --delete project/ student@example.com:/home/student/project/
```

First review the dry-run output carefully. Only remove `-n` when you fully understand and intend the changes. A mistaken source or destination path combined with `--delete` can remove files you wanted to keep.

## 6. Understanding secure file transfers

Secure file transfer is about protecting data and ensuring that it reaches the intended system.

### How SSH helps

When SCP or Rsync uses SSH:

- The connection is encrypted in transit.
- The remote system's identity can be checked using SSH host keys.
- Access is controlled by SSH authentication, such as passwords or public keys.
- File permissions and account permissions still apply on the destination.

### SCP vs Rsync

| Feature | SCP | Rsync |
|---|---|---|
| Main purpose | Copy files and directories | Copy and synchronize files |
| SSH support | Uses SSH | Can use SSH |
| Efficient repeated updates | Less suited to synchronization | Designed for efficient updates |
| Dry run | No equivalent built-in preview mode | Supports `-n` |
| Delete destination extras | No synchronization delete option | Supports `--delete` |

Choose SCP for straightforward copying. Choose Rsync when you need repeatable synchronization or want to preview changes.

### Important distinction

Encryption protects data while it travels across the network. It does not automatically protect files after they arrive. Destination permissions, account security, backups, and storage protection remain important.

## 7. Useful commands and safe practices

| Command | Purpose |
|---|---|
| `scp file user@host:/path/` | Copies a local file to a remote location. |
| `scp user@host:/path/file .` | Copies a remote file to the current directory. |
| `scp -r folder user@host:/path/` | Copies a directory recursively. |
| `scp -P 2222 file user@host:/path/` | Uses a specified SSH port. |
| `rsync -avh source/ destination/` | Synchronizes directory contents. |
| `rsync -avhn source/ destination/` | Previews a synchronization. |
| `rsync -avh --progress source destination` | Shows transfer progress. |

### Common mistakes

- **Confusing SCP's port option:** SCP uses uppercase `-P`; SSH uses lowercase `-p`.
- **Forgetting the trailing slash:** `source/` and `source` have different directory-copy behaviour in rsync.
- **Using `--delete` without checking:** destination files can be removed.
- **Choosing the wrong destination:** verify the remote path before transferring.
- **Assuming a transfer succeeded:** check the command result and verify the destination file.
- **Ignoring permissions:** the remote account needs permission to write to the destination.

### Safe practices

- Transfer files only between systems you own or are authorised to use.
- Verify the remote hostname and SSH host key.
- Check source and destination paths before running a command.
- Use an rsync dry run before important synchronizations.
- Be especially careful with `--delete`.
- Keep backups of important data.
- Protect SSH private keys and use appropriate account permissions.
- Verify important files after the transfer.

### Remember

SCP is useful for straightforward file copying over SSH. Rsync is useful for efficient transfers and directory synchronization. Always check the destination, understand the options you use, and preview potentially destructive synchronization operations.

---

<p align="center">
  <strong>Transfer carefully. Verify the destination. Protect your data.</strong>
</p>
