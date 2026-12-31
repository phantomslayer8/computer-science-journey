# Bash Fundamentals

> Understand how Bash stores information, passes values to programs, remembers commands, and provides shortcuts for working in the terminal.

<p align="center">
  <strong>Understand variables · Work with the shell · Use Bash efficiently</strong>
</p>

---

## Contents

- [1. Understanding Bash variables](#1-understanding-bash-variables)
- [2. Shell variables](#2-shell-variables)
- [3. Environment variables](#3-environment-variables)
- [4. Special variables](#4-special-variables)
- [5. Bash history](#5-bash-history)
- [6. Useful keyboard shortcuts](#6-useful-keyboard-shortcuts)
- [7. Common mistakes and important notes](#7-common-mistakes-and-important-notes)
- [8. Useful commands](#8-useful-commands)

## 1. Understanding Bash variables

A **variable** is a named place where the shell can store a value. Variables let you reuse information in commands and scripts instead of typing the same value repeatedly.

### Creating a variable

Basic syntax:

```bash
name=value
```

Example:

```bash
username=phantom
```

This creates a variable named `username` and stores the text `phantom` in it.

To read the value, put a dollar sign (`$`) before the variable name:

```bash
echo "$username"
```

Output:

```text
phantom
```

### Important syntax rules

- Do not put spaces around the `=` sign when assigning a variable.
- Variable names are case-sensitive: `name` and `NAME` are different.
- Names can contain letters, numbers, and underscores, but cannot begin with a number.
- Use quotes when a value contains spaces or may be interpreted by the shell.

Correct:

```bash
project_name="Linux Learning"
```

Incorrect:

```bash
project_name = "Linux Learning"
```

### Reading variable values

| Syntax | Meaning |
|---|---|
| `$name` | Expands to the value of `name`. |
| `${name}` | Expands the variable with an explicit boundary. |
| `"$name"` | Expands the value while preserving spaces as part of one quoted string. |
| `'$name'` | Keeps the text literal; the variable is not expanded. |

Example:

```bash
first="Linux"
second="Fundamentals"

echo "$first $second"
echo "${first}_notes"
```

Output:

```text
Linux Fundamentals
Linux_notes
```

**Remember:** Double quotes allow variable expansion. Single quotes preserve the characters literally.

### Removing a variable

Use `unset` to remove a variable from the current shell:

```bash
unset username
```

After this, the variable no longer has a value assigned in the current shell.

## 2. Shell variables

A **shell variable** is a variable maintained by the current shell. It is available to commands and scripts running in that shell, but it is not automatically passed to child processes.

Example:

```bash
project="Computer Science Journey"
echo "$project"
```

The variable `project` is available in the current Bash session.

### Viewing shell variables

Use:

```bash
set
```

This displays shell variables, functions, and other shell settings. The output can be lengthy.

To inspect one variable:

```bash
declare -p project
```

### Read-only variables

You can make a variable read-only with `readonly`:

```bash
readonly system_name="Linux"
```

A read-only variable cannot be reassigned or unset in the current shell.

### Shell variable vs environment variable

A shell variable belongs to the current shell unless it is exported. An environment variable is made available to child processes through the process environment.

The next section explains how this works.

## 3. Environment variables

An **environment variable** is a variable that the shell passes to programs it starts. Programs can use these values to understand their environment and configuration.

Common examples include:

| Variable | Purpose |
|---|---|
| `HOME` | Path to the current user's home directory. |
| `PATH` | Directories searched when locating commands. |
| `USER` | User name associated with the session on many systems. |
| `SHELL` | Path to the user's configured login shell. |
| `PWD` | Current working directory maintained by the shell. |
| `LANG` | Default language and locale setting. |
| `TERM` | Terminal type information used by terminal applications. |

### Viewing environment variables

Use `printenv` to display environment variables:

```bash
printenv
```

To display one:

```bash
printenv HOME
```

You can also use `echo`:

```bash
echo "$HOME"
echo "$PATH"
```

### Creating an environment variable with export

The `export` command marks a shell variable to be included in the environment of subsequently started child processes.

```bash
project="Linux Learning"
export project
```

You can also assign and export in one command:

```bash
export editor="emacs"
```

Now child processes started from this shell can receive the variable.

### A simple example

Create a shell variable:

```bash
course="Linux"
```

Check whether it is in the environment:

```bash
printenv course
```

It will normally print nothing because the variable has not been exported.

Now export it:

```bash
export course
printenv course
```

The value should now be displayed.

### Temporary environment variables for one command

You can set an environment variable for a single command:

```bash
EDITOR=nano some-command
```

The variable is supplied to that command's environment. It does not permanently change the variable in your current shell.

**Remember:** Exporting a variable makes it available to child processes. It does not automatically make it permanent across new terminal sessions. Persistent settings are commonly placed in shell startup files such as `~/.bashrc` or appropriate login configuration files.

## 4. Special variables

Bash provides special parameters that contain information about the current shell, script, or command execution.

These are useful in interactive commands and especially important when you begin writing Bash scripts.

| Variable | Meaning |
|---|---|
| `$0` | Name used to invoke the current shell or script. |
| `$1`, `$2`, ... | First, second, and later positional arguments. |
| `$#` | Number of positional arguments. |
| `$@` | All positional arguments, treated as separate words when quoted as `"$@"`. |
| `$*` | All positional arguments; quoted as `"$*"`, they are joined into one word using the first character of `IFS`. |
| `$?` | Exit status of the most recently completed command. |
| `$$` | Process ID (PID) of the current Bash process. |
| `$!` | PID of the most recently started background job. |
| `$USER` | Common environment variable containing the user name; it is not a Bash special parameter. |

### Understanding the exit status: `$?`

Commands return an exit status to indicate whether they completed successfully.

- `0` usually means success.
- A non-zero value usually indicates an error or another unsuccessful outcome.

Example:

```bash
ls
echo "$?"
```

If `ls` succeeds, the status displayed will normally be `0`.

Now try a command that refers to a path that does not exist:

```bash
ls missing-directory
echo "$?"
```

The status will normally be non-zero.

**Important:** `$?` refers to the most recently completed command. Running `echo "$?"` displays the previous command's status, but the status after `echo` will be different.

### Positional parameters

When a Bash script is run with arguments, the arguments are available through positional parameters.

For example, if a script is started like this:

```bash
bash example.sh Linux Bash
```

Inside the script:

- `$0` refers to `example.sh` (the invocation name may include a path).
- `$1` refers to `Linux`.
- `$2` refers to `Bash`.
- `$#` is `2`.

### `"$@"` and `"$*"`

When forwarding arguments in scripts, `"$@"` is generally the form you want because it preserves each argument as a separate word, including arguments that contain spaces.

For example, if the arguments are `"Linux basics"` and `"Bash"`, quoted `"$@"` passes two arguments. Quoted `"$*"` combines them into one word.

## 5. Bash history

**Bash history** is a record of commands entered in an interactive Bash session. It helps you revisit and reuse commands without typing them again.

### Viewing command history

Use:

```bash
history
```

Bash displays numbered entries from the history list.

To display a limited number of recent commands:

```bash
history 10
```

### Re-running previous commands

| Syntax | What it does |
|---|---|
| `!!` | Repeats the most recent command. |
| `!number` | Runs the command with that history number. |
| `!text` | Runs the most recent command beginning with that text. |
| `Ctrl + R` | Searches backward through command history interactively. |

Be careful with history expansion: review a recalled command before executing it, especially if it changes or removes files.

### The history file

Bash commonly stores command history in:

```text
~/.bash_history
```

The history file is normally written when an interactive shell exits, though behaviour can vary with configuration and session settings.

To inspect it:

```bash
less ~/.bash_history
```

### Useful history settings

| Variable | Purpose |
|---|---|
| `HISTFILE` | File used to save command history. |
| `HISTSIZE` | Maximum number of commands kept in the current session's history list. |
| `HISTFILESIZE` | Maximum number of lines kept in the history file. |
| `HISTCONTROL` | Controls which commands are added to history, such as handling duplicates or leading spaces. |

Example settings for `~/.bashrc`:

```bash
HISTSIZE=2000
HISTFILESIZE=4000
```

These settings control history size; they do not make history a secure storage system.

**Security note:** Do not type passwords, access tokens, private keys, or other secrets directly into commands. They may be saved in shell history or exposed through process information, logs, or other mechanisms. Avoid relying on history settings to protect secrets.

## 6. Useful keyboard shortcuts

Bash uses keyboard shortcuts to help you edit the command line, move through text, search history, and manage terminal input.

Many of these shortcuts use the Readline library.

### Moving around the command line

| Shortcut | What it does |
|---|---|
| `Ctrl + A` | Moves the cursor to the beginning of the line. |
| `Ctrl + E` | Moves the cursor to the end of the line. |
| `Alt + B` | Moves backward one word. |
| `Alt + F` | Moves forward one word. |
| `Ctrl + B` | Moves backward one character. |
| `Ctrl + F` | Moves forward one character. |

### Editing the command line

| Shortcut | What it does |
|---|---|
| `Ctrl + U` | Deletes from the cursor to the beginning of the line. |
| `Ctrl + K` | Deletes from the cursor to the end of the line. |
| `Ctrl + W` | Deletes the word before the cursor. |
| `Alt + D` | Deletes the word after the cursor. |
| `Ctrl + Y` | Pastes the text most recently removed by a Readline editing command. |
| `Ctrl + L` | Clears the terminal display. |

### History and command control

| Shortcut | What it does |
|---|---|
| `Ctrl + R` | Searches backward through command history. |
| `Ctrl + G` | Cancels an active history search. |
| `Ctrl + P` | Moves to the previous history entry. |
| `Ctrl + N` | Moves to the next history entry. |
| `Ctrl + C` | Sends an interrupt signal to the foreground process. |
| `Ctrl + D` | Sends end-of-file (EOF); at an empty interactive prompt, it normally exits the shell. |
| `Ctrl + Z` | Suspends the foreground process by sending it a terminal stop signal. |

**Good to know:** Some terminals, desktop environments, and keyboard layouts may handle certain key combinations differently. For example, `Alt` shortcuts may require pressing `Esc` first in some terminal setups.

## 7. Common mistakes and important notes

1. **Spaces around assignments:** Write `name=value`, not `name = value`.
2. **Forgetting the dollar sign:** Use `$name` or `${name}` when reading a variable.
3. **Confusing shell and environment variables:** A variable is not passed to child processes unless it is exported.
4. **Forgetting quotes:** Use `"$variable"` when you want its value to remain one argument even if it contains spaces.
5. **Assuming variables are permanent:** Variables created in a terminal session normally disappear when that shell ends unless they are set again by startup configuration.
6. **Treating history as secret storage:** Command history can contain sensitive information. Never use it to store credentials.
7. **Re-running commands without checking:** History shortcuts can execute commands immediately. Review commands that may modify files or system settings.

## 8. Useful commands

| Command | Purpose |
|---|---|
| `name=value` | Creates or assigns a shell variable. |
| `echo "$name"` | Displays a variable's value. |
| `unset name` | Removes a variable. |
| `export name` | Exports a shell variable to child processes. |
| `printenv` | Displays environment variables. |
| `printenv HOME` | Displays a selected environment variable. |
| `set` | Displays shell variables, functions, and shell settings. |
| `declare -p name` | Displays information about a variable. |
| `readonly name=value` | Creates a read-only variable. |
| `history` | Displays command history. |
| `history 10` | Displays the latest 10 history entries. |

---

## A beginner's learning tip

Practise with a few harmless variables first. Create a shell variable, display it, export it, and compare what a child process can see. Then inspect your command history and practise moving around a long command with keyboard shortcuts.

Understand what each variable represents rather than memorising every name. These fundamentals will become useful when you start writing Bash scripts and automating Linux tasks.

---

<p align="center">
  <strong>Understand your variables. Control your shell. Work efficiently.</strong>
</p>
