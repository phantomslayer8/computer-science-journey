# Package Management

> Understand how Linux software is packaged, installed, updated, searched for, and removed.

<p align="center">
  <strong>Understand packages · Use APT · Manage software safely</strong>
</p>

---

## Contents

- [1. What are software packages?](#1-what-are-software-packages)
- [2. Package managers](#2-package-managers)
- [3. APT — The package management tool](#3-apt--the-package-management-tool)
- [4. Updating package lists and packages](#4-updating-package-lists-and-packages)
- [5. Installing software](#5-installing-software)
- [6. Searching for packages](#6-searching-for-packages)
- [7. Removing packages](#7-removing-packages)
- [8. Useful APT commands](#8-useful-apt-commands)
- [9. Common mistakes and safe practices](#9-common-mistakes-and-safe-practices)

## 1. What are software packages?

A **software package** is a collection of files and information organised so that software can be installed and managed by a package management system.

A package may contain:

- Program files and executable commands.
- Libraries required by the program.
- Configuration files.
- Metadata such as the package name and version.
- Information about dependencies.

On Debian-based distributions, packages commonly use the `.deb` format.

For example, installing a text editor may also require other packages that provide libraries or supporting components.

## 2. Package managers

A **package manager** is a tool that helps install, update, configure, and remove software.

Instead of manually finding program files and placing them in different system directories, a package manager handles much of this work.

Package managers can:

- Find software in configured repositories.
- Download and install packages.
- Check and install dependencies.
- Keep track of installed packages.
- Upgrade software to newer versions.
- Remove packages cleanly.

Different Linux distributions use different package management systems. Debian and Ubuntu use APT with `.deb` packages. Other distributions use tools such as DNF or Pacman.

## 3. APT — The package management tool

**APT (Advanced Package Tool)** is the package management interface used on Debian-based systems.

APT works with software repositories: servers that provide packages and information about available package versions.

On Debian, common APT commands include:

| Command | Purpose |
|---|---|
| `apt` | General package management interface. |
| `apt-get` | Traditional command-line package management interface, often used in scripts. |
| `apt-cache` | Queries package metadata and the local package cache. |
| `dpkg` | Works directly with local Debian package files and package records. |

For everyday interactive use, `apt` is usually the simplest starting point.

## 4. Updating package lists and packages

APT keeps a local list of package information from the repositories configured on your system.

### Update the package lists

```bash
sudo apt update
```

This downloads the latest package information from configured repositories. It does **not** itself upgrade the installed software.

### Upgrade installed packages

```bash
sudo apt upgrade
```

This upgrades installed packages. APT may install new packages when they are needed as dependencies for an upgrade, but it will not remove currently installed packages as part of a normal `upgrade`. If an upgrade would require removing packages, those packages may be kept back.

### The usual sequence

```bash
sudo apt update
sudo apt upgrade
```

Run `apt update` first so APT has current information before checking for upgrades.

## 5. Installing software

Use `apt install` followed by the package name.

```bash
sudo apt install tree
```

APT checks the package and its dependencies, then shows what it plans to install. Review the proposed changes and confirm when you are ready.

You can install more than one package in a command:

```bash
sudo apt install tree curl
```

To install a package from a local `.deb` file, APT can also resolve dependencies:

```bash
sudo apt install ./package-name.deb
```

Only install local packages from sources you trust.

## 6. Searching for packages

You can search the package information available to APT.

### Search by name or description

```bash
apt search editor
```

This searches package names and descriptions for matching terms.

### Show information about a package

```bash
apt show tree
```

This displays details such as the package description, version, dependencies, and other metadata.

### Check whether a package is installed

```bash
dpkg -s tree
```

If the package is installed, this displays its package status and information.

## 7. Removing packages

APT provides different ways to remove software.

### Remove a package

```bash
sudo apt remove tree
```

This removes the package but generally leaves its system-wide configuration files behind.

### Purge a package

```bash
sudo apt purge tree
```

This removes the package and its system-wide configuration files managed by the package.

### Remove automatically installed unused dependencies

```bash
sudo apt autoremove
```

APT identifies packages that were installed automatically as dependencies and are no longer needed by installed packages.

Review the list before confirming. Do not approve a removal if you do not understand what will be removed.

## 8. Useful APT commands

| Command | What it does |
|---|---|
| `sudo apt update` | Refreshes package lists. |
| `sudo apt upgrade` | Upgrades installed packages. |
| `sudo apt install name` | Installs a package. |
| `sudo apt remove name` | Removes a package, usually keeping system-wide configuration files. |
| `sudo apt purge name` | Removes a package and its system-wide configuration files. |
| `sudo apt autoremove` | Offers to remove unused automatically installed dependencies. |
| `apt search term` | Searches available package information. |
| `apt show name` | Displays package details. |
| `dpkg -l` | Lists package records known to dpkg. |
| `dpkg -s name` | Displays the status of a package. |

Replace `name` or `term` with the package name or search term you need.

## 9. Common mistakes and safe practices

- **Confusing `apt update` with upgrading software:** `apt update` refreshes package lists; `apt upgrade` upgrades installed packages.
- **Skipping the confirmation summary:** read which packages will be installed, upgraded, or removed before accepting.
- **Removing packages without checking:** dependencies may be used by other software.
- **Installing from unknown sources:** prefer your distribution's trusted repositories and verify other sources before using them.
- **Interrupting package operations:** allow installation or upgrade processes to finish normally.

### Remember

APT manages packages using repository information. `update` refreshes that information, `install` adds software, `upgrade` updates installed packages, and `remove` or `purge` uninstalls software.

---

*Learn what your system installs, where it comes from, and how it is maintained.*
