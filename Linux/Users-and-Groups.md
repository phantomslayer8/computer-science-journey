# Users and Groups

> Understand Linux user accounts, groups, identity information, and the basic tools used to manage access.

<p align="center">
  <strong>Understand users · Manage groups · Use sudo carefully</strong>
</p>

---

## Contents

- [1. User accounts](#1-user-accounts)
- [2. Groups](#2-groups)
- [3. User identification](#3-user-identification)
- [4. Creating users](#4-creating-users)
- [5. Managing groups](#5-managing-groups)
- [6. User permissions](#6-user-permissions)
- [7. Basic sudo usage](#7-basic-sudo-usage)
- [8. Useful commands](#8-useful-commands)
- [9. Common mistakes and safe practices](#9-common-mistakes-and-safe-practices)

## 1. User accounts

Linux is a multi-user operating system. A **user account** represents an identity that can own files, run processes, and access system resources.

Each user has a unique **user ID (UID)**. Linux uses this numeric ID when checking ownership and permissions.

Common account types include:

- **Root:** the system's administrator account, with UID 0.
- **Regular users:** accounts used for everyday work.
- **System users:** accounts used by services and background processes.

User account information is stored in system account databases. The local account file is:

```text
/etc/passwd
```

Despite its name, `/etc/passwd` does not normally contain users' password hashes. Password information is kept separately in the protected `/etc/shadow` file.

View account entries with:

```bash
cat /etc/passwd
```

Each line contains fields separated by colons, including the username, UID, primary group ID, home directory, and login shell.

## 2. Groups

A **group** is a collection of users. Groups make it easier to manage access for several users without setting permissions for each account separately.

Every user has a primary group. A user can also belong to additional supplementary groups.

Group information is stored in:

```text
/etc/group
```

View group entries:

```bash
cat /etc/group
```

For example, a shared project directory could be associated with a group named `developers`. Group permissions can then grant access to members of that group.

## 3. User identification

Linux provides commands to identify the current user and inspect group membership.

### `whoami` — Show the effective username

```bash
whoami
```

Prints the username associated with the current effective user identity.

### `id` — Show user and group IDs

```bash
id
```

Example output:

```text
uid=1000(phantom) gid=1000(phantom) groups=1000(phantom),27(sudo)
```

The values identify the user, primary group, and supplementary groups. Your output will depend on your system.

Useful forms:

| Command | Purpose |
|---|---|
| `id -u` | Print the current user's UID. |
| `id -g` | Print the primary GID. |
| `id -G` | Print all group IDs. |
| `id username` | Show identity information for a specified user. |
| `groups` | Show the current user's group memberships. |
| `groups username` | Show the groups of a specified user. |

You can also look up an account or group by name:

```bash
getent passwd username
getent group groupname
```

Replace the example names with actual account or group names.

## 4. Creating users

On Debian, `adduser` provides a friendly interactive way to create a user.

```bash
sudo adduser learner
```

It creates the account and, by default, a home directory, then prompts you to set a password and optional account details.

The lower-level `useradd` command is also available:

```bash
sudo useradd -m learner
sudo passwd learner
```

- `useradd` creates the account.
- `-m` requests creation of a home directory.
- `passwd` sets or changes the account password.

Check the new account:

```bash
id learner
getent passwd learner
```

Only create accounts on systems you administer or have permission to manage.

## 5. Managing groups

### Create a group

Use `groupadd`:

```bash
sudo groupadd developers
```

### Add a user to a supplementary group

Use `usermod -aG`:

```bash
sudo usermod -aG developers learner
```

- `-a` means append the group rather than replacing the user's supplementary group list.
- `-G` specifies supplementary groups.

**Important:** Do not omit `-a` when you intend to add one supplementary group. Using `-G` without `-a` can replace the existing supplementary group list.

### Check group membership

```bash
groups learner
id learner
```

A user may need to start a new login session for updated group membership to appear in their session.

### Remove a user from a supplementary group

On Debian, `deluser` can remove a user from a group:

```bash
sudo deluser learner developers
```

### Delete a group

```bash
sudo groupdel developers
```

Do not delete a group until you have checked whether it is still used by accounts or files.

## 6. User permissions

Linux permissions determine what users can do with files and directories. The permission system distinguishes:

- **Owner:** the user who owns the file or directory.
- **Group:** the group associated with it.
- **Others:** all other users.

The basic permission types are:

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | Read a file or list directory entries. |
| Write | `w` | Modify a file or change directory entries. |
| Execute | `x` | Execute a file or traverse a directory. |

View ownership and permissions:

```bash
ls -l
```

Change the owner and group of a file with `chown`:

```bash
sudo chown learner:developers project.txt
```

Change permissions with `chmod`:

```bash
chmod 640 project.txt
```

These commands connect user and group management to the permissions covered in the previous chapter. Changing ownership or permissions does not automatically grant every user access; the applicable permission checks still matter.

## 7. Basic sudo usage

`sudo` allows an authorised user to run a command with another user's privileges, normally the root account.

For example:

```bash
sudo apt update
```

This runs the command with administrative privileges.

Useful commands:

| Command | Purpose |
|---|---|
| `sudo command` | Run a command with elevated privileges when authorised. |
| `sudo -l` | List the commands the current user may run with sudo. |
| `sudo -v` | Validate or refresh the sudo authentication timestamp. |
| `sudo -u username command` | Run a command as the specified user, if permitted. |

On many Debian installations, users in the `sudo` group are allowed to use sudo, subject to the system's sudo configuration.

Check whether your current account belongs to that group:

```bash
groups
```

**Use sudo only when a task requires administrative privileges.** Read commands before running them, especially commands copied from the internet. Avoid running unfamiliar scripts or commands as root.

## 8. Useful commands

| Command | What it does |
|---|---|
| `whoami` | Displays the effective username. |
| `id` | Displays UID, GID, and group membership. |
| `groups` | Displays group membership. |
| `getent passwd username` | Looks up a user account. |
| `getent group groupname` | Looks up a group. |
| `sudo adduser username` | Creates a user interactively on Debian. |
| `sudo useradd -m username` | Creates a user with a home directory. |
| `sudo passwd username` | Sets or changes a user's password. |
| `sudo groupadd groupname` | Creates a group. |
| `sudo usermod -aG groupname username` | Adds a user to a supplementary group. |
| `sudo deluser username groupname` | Removes a user from a group on Debian. |
| `sudo groupdel groupname` | Deletes a group. |
| `sudo -l` | Shows the current user's sudo permissions. |

## 9. Common mistakes and safe practices

- **Confusing UID and username:** the username is readable; the UID is the numeric identity used by the system.
- **Forgetting `-a` with `usermod -G`:** this can replace existing supplementary group memberships.
- **Expecting group changes immediately:** start a new login session if the current session has not picked up the change.
- **Using sudo unnecessarily:** ordinary commands should usually run as your regular user.
- **Deleting accounts or groups without checking ownership:** files may remain and services may depend on those accounts.
- **Editing account files manually:** use account-management commands unless you know exactly why a manual change is required.

### Remember

Users provide identities, groups organise users, and permissions control access. Commands such as `id`, `adduser`, `groupadd`, and `usermod` help manage accounts, while `sudo` provides controlled administrative access.

---

*Understand who can access a system, what they can do, and why.*
