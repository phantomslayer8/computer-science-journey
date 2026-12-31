# Remote Management with SSH

> Learn how to connect to Linux systems remotely, understand SSH authentication, and manage basic client and server configuration safely.

<p align="center">
  <strong>Connect securely · Understand authentication · Manage remote systems</strong>
</p>

---

## Contents

- [1. What is SSH?](#1-what-is-ssh)
- [2. SSH client and server](#2-ssh-client-and-server)
- [3. SSH authentication](#3-ssh-authentication)
- [4. SSH keys](#4-ssh-keys)
- [5. Connecting to remote systems](#5-connecting-to-remote-systems)
- [6. Basic SSH configuration](#6-basic-ssh-configuration)
- [7. Useful commands and safe practices](#7-useful-commands-and-safe-practices)

## 1. What is SSH?

**SSH (Secure Shell)** is a network protocol used to securely access and manage another computer over an untrusted network.

It provides an encrypted connection between an SSH client and an SSH server. This protects the contents of the session from being read or modified in transit.

SSH is commonly used to:
- Open a command-line session on a remote Linux machine.
- Administer servers without being physically present.
- Transfer files securely using related tools such as SCP and SFTP.
- Run a command on a remote system.

SSH commonly uses TCP port **22** by default, although an administrator can configure a different port.

## 2. SSH client and server

SSH communication involves two main parts:

| Component | Role |
|---|---|
| SSH client | The program used on the computer initiating the connection. |
| SSH server | The service running on the computer accepting SSH connections. |

On Linux, the common OpenSSH programs are:

- `ssh`: the client used to connect to another system.
- `sshd`: the server daemon that listens for incoming SSH connections.
- `ssh-keygen`: creates and manages SSH key pairs.
- `ssh-agent`: can hold private-key credentials for use by client programs.
- `ssh-add`: adds keys to an SSH agent.

The client and server are separate roles. A Linux computer can have only the client installed, only the server installed, or both.

### Checking the client

Check whether the SSH client is available:

```
ssh -V
```

### OpenSSH server on Debian or Ubuntu

On Debian-based systems, the server package is commonly named `openssh-server`. Install it only on a machine you administer and intend to make reachable over SSH:

```
sudo apt install openssh-server
```

Check the service status:

```
sudo systemctl status ssh
```

The service unit is commonly called `ssh` on Debian and Ubuntu. Other distributions may use a different service name.

## 3. SSH authentication

**Authentication** is the process of verifying the identity of the person or system attempting to connect.

SSH supports multiple authentication methods. Common examples include:

### Password authentication

The client connects using an account name and the account's password.

- Easy to understand and set up.
- Passwords must be protected from disclosure.
- Server policy may disable password-based login.

### Public-key authentication

The client proves that it possesses a private key corresponding to a public key trusted by the server.

- The private key stays on the client side.
- The public key can be placed in the remote account's authorised keys file.
- A passphrase can protect the private key.

### Host verification

Authentication also involves checking that the client is connecting to the intended server.

The first time you connect, SSH may display the server's host-key fingerprint and ask whether you trust it. Verify the fingerprint through a trusted channel with the system administrator before accepting it. This helps protect against connecting to an impersonated server.

SSH stores accepted host keys in the user's `~/.ssh/known_hosts` file.

**Important:** User authentication answers “Who are you?” Host verification helps answer “Is this the server I intended to reach?”

## 4. SSH keys

SSH public-key authentication uses a **key pair**:

- **Private key:** kept secret on the client device. Never share it.
- **Public key:** copied to the remote account that is allowed to authenticate.

A commonly recommended modern key type is Ed25519.

### Generate an SSH key pair

On your own device, run:

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

The command asks where to save the key and whether to protect it with a passphrase. For a normal personal setup, accepting the default file location is usually appropriate if you do not already have a key there.

The default files are commonly:

| File | Purpose |
|---|---|
| `~/.ssh/id_ed25519` | Private key. Keep it secret. |
| `~/.ssh/id_ed25519.pub` | Public key. This can be shared with the server administrator or installed on your own server account. |

### View your public key

```
cat ~/.ssh/id_ed25519.pub
```

Only display or share the file ending in `.pub`. Never share the private key file without the `.pub` suffix.

### Install a public key for an authorised account

If the server administrator has approved your access, the public key can be added to the remote account's:

```
~/.ssh/authorized_keys
```

The file contains one authorised public key per line. Correct ownership and restrictive permissions are important; otherwise, the SSH server may reject key-based login.

A common secure permissions setup for the account is:

```
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Do not change permissions on accounts or systems you do not administer.

### SSH agent

An SSH agent can keep an unlocked key available for client use during a login session, so you do not need to enter its passphrase repeatedly.

Common commands:

```
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

Use an agent only on a trusted device and protect your login session.

## 5. Connecting to remote systems

To connect, you need:
- The remote system's hostname or IP address.
- A valid username on that system.
- Permission to access the account.
- An authentication method accepted by the server.

Basic syntax:

```
ssh username@hostname
```

For example, using a documentation-only example hostname:

```
ssh student@example.com
```

You can also connect using an IP address:

```
ssh student@192.0.2.10
```

The address `192.0.2.10` belongs to a range reserved for documentation and is only an example, not a real server to connect to.

### Connect using a different port

If the administrator has configured SSH to listen on another port:

```
ssh -p 2222 username@hostname
```

Use the port provided by the administrator. Do not assume that every SSH server uses a non-default port.

### Run one command remotely

SSH can execute a command on a remote system and then return to the local shell:

```
ssh username@hostname "hostname"
```

Only run commands on remote systems where you have permission. Be careful with commands that change files, services, accounts, or system settings.

### Ending a session

To close an interactive SSH session, use:

```
exit
```

You can also press `Ctrl+D` at the shell prompt.

## 6. Basic SSH configuration

OpenSSH has separate configuration files for the client and server.

| File | Purpose |
|---|---|
| `~/.ssh/config` | Per-user SSH client configuration. |
| `/etc/ssh/ssh_config` | System-wide SSH client configuration. |
| `/etc/ssh/sshd_config` | SSH server configuration. |
| `~/.ssh/authorized_keys` | Public keys authorised for a particular account. |
| `~/.ssh/known_hosts` | Host keys remembered by the client. |

### User client configuration

The client configuration file can save connection settings so you do not need to type them every time.

Example `~/.ssh/config` entry:

```
Host lab-server
    HostName 192.0.2.10
    User student
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

After saving the entry, connect using the alias:

```
ssh lab-server
```

This example uses a documentation-only IP address. Replace it with the details of a server you are authorised to access.

Protect the configuration file with suitable permissions:

```
chmod 600 ~/.ssh/config
```

### Server configuration

The SSH server configuration is commonly stored at:

```
/etc/ssh/sshd_config
```

Administrators use this file to configure server behaviour, such as the listening port and which authentication methods are allowed.

Some settings you may encounter include:

| Setting | Purpose |
|---|---|
| `Port` | Specifies the SSH listening port. |
| `PermitRootLogin` | Controls direct root login over SSH. |
| `PasswordAuthentication` | Controls password-based authentication. |
| `PubkeyAuthentication` | Controls public-key authentication. |

Do not change server authentication settings casually. Before applying a server configuration change, keep an existing authorised session available, validate the configuration, and make sure you have another approved way to recover access.

An administrator can check the server configuration syntax with:

```
sudo sshd -t
```

If the check succeeds, it normally produces no output. Apply changes using the service-management procedure appropriate for the distribution, and verify that a new authorised connection works before closing the existing session.

## 7. Useful commands and safe practices

| Command | Purpose |
|---|---|
| `ssh -V` | Displays the SSH client version. |
| `ssh username@hostname` | Connects to a remote system. |
| `ssh -p 2222 username@hostname` | Connects using a specified port. |
| `ssh-keygen -t ed25519` | Generates an Ed25519 key pair. |
| `ssh-add -l` | Lists identities held by the SSH agent. |
| `ssh lab-server` | Connects using a client configuration alias. |
| `sudo systemctl status ssh` | Checks the SSH server service on Debian/Ubuntu. |
| `sudo sshd -t` | Checks server configuration syntax. |

### Common mistakes

- **Sharing the private key:** only the public key should be copied to the server.
- **Ignoring a changed host-key warning:** stop and verify the server identity with its administrator.
- **Confusing client and server configuration:** `ssh_config` is for clients; `sshd_config` is for the server daemon.
- **Changing server settings without a recovery plan:** an incorrect setting can prevent future logins.
- **Assuming port 22 is always used:** the server may be configured differently.
- **Using the wrong username or hostname:** check the connection details supplied by the administrator.

### Safe practices

- Connect only to systems you own or are explicitly authorised to administer.
- Keep private keys secret and protect them with a passphrase.
- Verify host-key fingerprints through a trusted channel.
- Do not disable host-key checking to bypass identity warnings.
- Make a backup before editing server configuration.
- Validate configuration before applying changes.
- Keep an existing working session open until a new connection has been tested.
- Remove access for keys and accounts that are no longer authorised.

### Remember

SSH provides encrypted remote access. The client initiates the connection, the server accepts it, and authentication verifies the user. Public-key authentication uses a private key kept secret on the client and a matching public key trusted by the server. Verify server identity and make configuration changes carefully.

---

<p align="center">
  <strong>Connect with permission. Verify identity. Protect your keys.</strong>
</p>
