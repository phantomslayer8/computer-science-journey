# Permissions and Ownership

> Understand how Linux controls access to files and directories, identifies users and groups, and assigns permissions.

<p align="center">
  <strong>Understand access · Manage permissions · Know file ownership</strong>
</p>

---

## Contents

- [1. Understanding Linux permissions](#1-understanding-linux-permissions)
- [2. Read, write, and execute permissions](#2-read-write-and-execute-permissions)
- [3. Understanding users and groups](#3-understanding-users-and-groups)
- [4. `whoami` — Identify the current user](#4-whoami--identify-the-current-user)
- [5. `id` — View user and group IDs](#5-id--view-user-and-group-ids)
- [6. `chmod` — Change permissions](#6-chmod--change-permissions)
- [7. Numeric (octal) permission values](#7-numeric-octal-permission-values)
- [8. `chown` — Change ownership](#8-chown--change-ownership)
- [9. `chgrp` — Change group ownership](#9-chgrp--change-group-ownership)
- [10. `umask` — Set default permission restrictions](#10-umask--set-default-permission-restrictions)
- [11. Common mistakes and useful commands](#11-common-mistakes-and-useful-commands)

## 1. Understanding Linux permissions

Linux is a multi-user operating system. More than one user can have an account on the same system, so Linux needs a way to control who can access files and directories.

Every file and directory has an owner and an associated group. Permissions define what the owner, members of the group, and other users are allowed to do.

View permissions with:

```bash
ls -l
```

Example output:

```text
-rwxr-xr-- 1 phantom developers 1200 Dec 31 10:00 script.sh
```

The first part, `-rwxr-xr--`, describes the file type and permissions.

| Part | Meaning |
|---|---|
| `-` | Regular file. |
| `rwx` | Owner permissions. |
| `r-x` | Group permissions. |
| `r--` | Permissions for others. |
| `phantom` | File owner. |
| `developers` | Group associated with the file. |

The permission characters are grouped into three sets:

1. **User (u):** the file's owner.
2. **Group (g):** users who belong to the file's associated group.
3. **Others (o):** everyone else.

The first character identifies the file type. For example, `-` means a regular file and `d` means a directory.

## 2. Read, write, and execute permissions

Linux uses three basic permission types:

| Permission | Symbol | For a file | For a directory |
|---|---|---|---|
| Read | `r` | View file contents. | List directory entries. |
| Write | `w` | Modify file contents. | Create, remove, or rename entries inside the directory, subject to other restrictions. |
| Execute | `x` | Run the file as a program or script, when applicable. | Enter or traverse the directory and access items when other permissions allow. |

### Understanding file permissions

Suppose a file has these permissions:

```text
-rw-r--r--
```

- Owner can read and write.
- Group can read.
- Others can read.
- No one has execute permission through these permission bits.

### Understanding directory permissions

Directory permissions work differently from file permissions.

- **Read (`r`):** allows listing the names of entries in the directory.
- **Write (`w`):** allows changing directory entries, usually together with execute permission.
- **Execute (`x`):** allows traversing the directory, such as accessing an item by its path, subject to permissions on the path and item.

A directory often needs both read and execute permission to list its contents and access entries normally.

**Important:** Being able to read a file and being able to enter its parent directory are separate permission checks.

## 3. Understanding users and groups

Each Linux user has a user ID (UID). Groups have group IDs (GIDs). The operating system uses these numeric IDs when checking ownership and permissions.

A file is associated with:

- An owning user.
- An owning group.

Groups make it possible to share access among several users without assigning permissions to every user individually.

For example, a shared project directory might be owned by user `phantom` and group `developers`. Its group permissions can then control access for members of that group.

## 4. `whoami` — Identify the current user

The `whoami` command prints the effective user name associated with the current process.

```bash
whoami
```

Example output:

```text
phantom
```

This is useful when you need to confirm which user account is running a command.

## 5. `id` — View user and group IDs

The `id` command displays user and group identity information.

```bash
id
```

Example output:

```text
uid=1000(phantom) gid=1000(phantom) groups=1000(phantom),100(users)
```

Useful forms:

| Command | Purpose |
|---|---|
| `id` | Shows your UID, primary GID, and group memberships. |
| `id -u` | Prints your numeric user ID. |
| `id -g` | Prints your primary group ID. |
| `id -G` | Prints all group IDs for the user. |
| `id username` | Shows identity information for a specified user. |

**Remember:** `whoami` gives the effective user name. `id` provides more detailed user and group information.

## 6. `chmod` — Change permissions

The `chmod` command changes the permission bits of a file or directory.

The name comes from **change mode**.

There are two common ways to use it:

- Symbolic mode — uses letters such as `u`, `g`, `o`, `r`, `w`, and `x`.
- Numeric (octal) mode — uses numbers such as `644` and `755`.

### Symbolic mode

Syntax:

```bash
chmod who operator permissions file
```

| Symbol | Meaning |
|---|---|
| `u` | Owner (user). |
| `g` | Group. |
| `o` | Others. |
| `a` | All three classes. |
| `+` | Add a permission. |
| `-` | Remove a permission. |
| `=` | Set the permissions for the selected class exactly. |

Examples:

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Remove write permission from others:

```bash
chmod o-w notes.txt
```

Add read permission for the group:

```bash
chmod g+r report.txt
```

Set owner permissions to read and write, and group and others to read only:

```bash
chmod u=rw,go=r report.txt
```

### Apply permissions to directory contents

The `-R` option applies a permission change recursively to a directory and its contents:

```bash
chmod -R g+r project/
```

Use recursive permission changes carefully. Files and directories often need different permissions, so applying one setting to everything can make a project unusable or expose more access than intended.

## 7. Numeric (octal) permission values

Numeric permissions represent read, write, and execute using numbers:

| Permission | Value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |
| No permission | 0 |

Add the values together to get a permission digit.

| Permission | Calculation | Value |
|---|---:|---:|
| `---` | 0 | 0 |
| `--x` | 1 | 1 |
| `-w-` | 2 | 2 |
| `-wx` | 2 + 1 | 3 |
| `r--` | 4 | 4 |
| `r-x` | 4 + 1 | 5 |
| `rw-` | 4 + 2 | 6 |
| `rwx` | 4 + 2 + 1 | 7 |

A three-digit permission value represents:

1. Owner permissions.
2. Group permissions.
3. Others' permissions.

### Common numeric values

| Value | Permissions | Meaning |
|---|---|---|
| `777` | `rwxrwxrwx` | Everyone has read, write, and execute permissions. |
| `755` | `rwxr-xr-x` | Owner has all permissions; group and others can read and execute. |
| `700` | `rwx------` | Only the owner has permissions. |
| `644` | `rw-r--r--` | Owner can read and write; group and others can read. |
| `600` | `rw-------` | Only the owner can read and write. |
| `664` | `rw-rw-r--` | Owner and group can read and write; others can read. |

Examples:

Set a script to `755`:

```bash
chmod 755 script.sh
```

Set a private text file to `600`:

```bash
chmod 600 private.txt
```

Set a regular shared text file to `644`:

```bash
chmod 644 notes.txt
```

**Important:** `777` gives every user write access. Avoid using it as a quick fix for permission problems. Choose only the access that is actually required.

## 8. `chown` — Change ownership

The `chown` command changes the owner of a file or directory. It can also change the associated group.

Syntax:

```bash
chown new-owner file
```

Example:

```bash
chown alex report.txt
```

This changes the owner of `report.txt` to `alex`, if you have the required privileges.

Change both owner and group:

```bash
chown alex:developers report.txt
```

Change only the group using `chown`:

```bash
chown :developers report.txt
```

A normal user can generally change ownership only when permitted by the system. Changing a file's owner usually requires administrator privileges.

### Recursive ownership changes

The `-R` option applies the change to a directory and its contents:

```bash
chown -R alex:developers project/
```

Be especially careful with recursive ownership changes. Applying them to system directories or broad paths can affect important system files.

## 9. `chgrp` — Change group ownership

The `chgrp` command changes the group associated with a file or directory.

Syntax:

```bash
chgrp group file
```

Example:

```bash
chgrp developers report.txt
```

This changes the group of `report.txt` to `developers`, if you have the required permissions.

To change a directory and its contents recursively:

```bash
chgrp -R developers project/
```

A file owner can generally change the file's group to a group they belong to, subject to system permissions and policies. Administrator privileges may be needed for other changes.

### `chown` vs `chgrp`

| Command | Main purpose |
|---|---|
| `chown` | Changes the owner; can also change the group. |
| `chgrp` | Changes the group. |

## 10. `umask` — Set default permission restrictions

The `umask` command controls which permission bits are removed from the default permissions when new files and directories are created.

It is a **permission mask**, not a command that directly sets permissions on existing files.

View the current mask:

```bash
umask
```

You may see:

```text
0022
```

The leading zero is part of the octal representation. For ordinary permission calculations, the final three digits are the main ones to understand.

### How umask works

Typical base permissions used for creation are:

- Regular files: `666` (read and write; execute is not enabled by default).
- Directories: `777` (read, write, and execute).

The umask removes permissions from these base modes.

For example, with a umask of `022`:

| Type | Base mode | Umask | Result |
|---|---:|---:|---:|
| Regular file | `666` | `022` | `644` |
| Directory | `777` | `022` | `755` |

This means newly created regular files normally start with `rw-r--r--`, while new directories normally start with `rwxr-xr-x`, subject to the application and filesystem.

### Changing umask

Set the mask for the current shell:

```bash
umask 027
```

With this mask, newly created regular files typically receive `640` and directories typically receive `750`.

Check it again:

```bash
umask
```

**Remember:** The umask affects newly created files and directories. It does not change permissions on items that already exist.

## 11. Common mistakes and useful commands

### Common mistakes

1. **Mixing up owner, group, and others:** Always read permission bits in three groups after the file-type character.
2. **Thinking directory permissions work exactly like file permissions:** Directory execute permission controls traversal, not running a program.
3. **Using `777` to fix everything:** This can grant unnecessary write access to every local user.
4. **Forgetting that `chmod` changes existing permissions:** `umask` affects the permissions used when new items are created.
5. **Using recursive changes without checking the target:** A recursive command can affect many files and directories.
6. **Assuming every ownership change is allowed:** Linux checks the user's privileges before changing owners or groups.

### Quick reference

| Command | Purpose |
|---|---|
| `ls -l` | View file types, permissions, owners, and groups. |
| `whoami` | Display the effective user name. |
| `id` | Display user and group IDs. |
| `chmod 644 file` | Set permissions using numeric mode. |
| `chmod u+x file` | Add execute permission for the owner. |
| `chown user file` | Change the owner. |
| `chown user:group file` | Change owner and group. |
| `chgrp group file` | Change the group. |
| `umask` | Display the current permission mask. |
| `umask 027` | Set the permission mask for the current shell. |

---

## A beginner's learning tip

Practise inside a test directory in your home directory, not on system files.

1. Create a sample file and directory.
2. Use `ls -l` to inspect their permissions.
3. Try adding and removing one permission with symbolic `chmod`.
4. Set a file to `644` and then to `600`; inspect the difference.
5. Run `whoami` and `id` to see your account and group information.
6. Check your current umask and observe the permissions of newly created sample files and directories.

Focus on understanding what each permission allows, especially the difference between file access and directory traversal.

---

<p align="center">
  <strong>Understand ownership. Set permissions carefully. Control access.</strong>
</p>
