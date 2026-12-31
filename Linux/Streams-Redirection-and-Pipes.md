# Streams, Redirection, and Pipes

> Understand how Linux commands receive input, produce output, report errors, and connect to other commands.

<p align="center">
  <strong>Understand streams · Redirect output · Build command pipelines</strong>
</p>

---

## Contents

- [1. Understanding standard streams](#1-understanding-standard-streams)
- [2. Standard input — stdin](#2-standard-input--stdin)
- [3. Standard output — stdout](#3-standard-output--stdout)
- [4. Standard error — stderr](#4-standard-error--stderr)
- [5. Output redirection: `>`](#5-output-redirection-)
- [6. Append redirection: `>>`](#6-append-redirection-)
- [7. Input redirection: `<`](#7-input-redirection-)
- [8. Error redirection: `2>`](#8-error-redirection-2)
- [9. Pipes: `|`](#9-pipes-)
- [10. `tee` — Display and save output](#10-tee--display-and-save-output)
- [11. Combining streams](#11-combining-streams)
- [12. Common mistakes and useful patterns](#12-common-mistakes-and-useful-patterns)

## 1. Understanding standard streams

When a command runs, it normally works with three standard data streams:

| Stream | Name | File descriptor | Purpose |
|---|---|---:|---|
| Standard input | stdin | `0` | Receives input. |
| Standard output | stdout | `1` | Sends normal output. |
| Standard error | stderr | `2` | Sends error and diagnostic messages. |

A **file descriptor** is a number that a process uses to refer to an open input or output stream.

By default, a command usually receives input from the terminal and sends both normal output and error messages to the terminal. Redirection lets you change where these streams go.

## 2. Standard input — stdin

**Standard input (stdin)** is the stream from which a command reads data. Its file descriptor is `0`.

For many interactive commands, stdin comes from the keyboard. It can also come from a file or another command.

Example:

```bash
cat
```

Type a few lines and press `Ctrl + D` on an empty line to signal end-of-file (EOF).

You can also provide input from a file using `<`:

```bash
sort < names.txt
```

Here, `sort` reads the contents of `names.txt` through standard input.

## 3. Standard output — stdout

**Standard output (stdout)** is where a command sends its normal results. Its file descriptor is `1`.

Example:

```bash
echo "Hello, Linux"
```

The message is sent to stdout, which normally appears in the terminal.

You can redirect stdout to a file with `>` or append it with `>>`.

## 4. Standard error — stderr

**Standard error (stderr)** is used for error messages and diagnostic information. Its file descriptor is `2`.

Example:

```bash
ls missing-file
```

The command reports that the file cannot be found. This message is sent to stderr.

Keeping stderr separate from stdout is useful because you can save normal results without mixing them with error messages.

**Remember:** A command can produce stdout, stderr, both, or neither. An error message appearing in the terminal does not necessarily mean it was sent to stdout.

## 5. Output redirection: `>`

The `>` operator redirects standard output to a file.

Syntax:

```bash
command > file.txt
```

Example:

```bash
echo "Linux is powerful" > notes.txt
```

The output is written to `notes.txt` instead of being displayed in the terminal.

**Important:** If the file already exists, `>` normally truncates it before writing the new output. Be careful when redirecting to important files.

You can make the file descriptor explicit:

```bash
echo "Hello" 1> output.txt
```

This is equivalent to `echo "Hello" > output.txt` because stdout is file descriptor `1`.

## 6. Append redirection: `>>`

The `>>` operator appends standard output to the end of a file instead of replacing its existing contents.

Syntax:

```bash
command >> file.txt
```

Example:

```bash
echo "First entry" > notes.txt
echo "Second entry" >> notes.txt
```

The file now contains both entries:

```text
First entry
Second entry
```

Use `>` when you intend to replace a file's contents and `>>` when you intend to add to the end.

## 7. Input redirection: `<`

The `<` operator makes a command read standard input from a file.

Syntax:

```bash
command < file.txt
```

Example:

```bash
sort < names.txt
```

This sends the contents of `names.txt` to `sort` as stdin.

Compare these forms:

```bash
sort < names.txt
sort names.txt
```

Both sort the file's contents, but the first supplies the file through stdin, while the second gives the filename as an argument to `sort`.

## 8. Error redirection: `2>`

Use `2>` to redirect standard error (file descriptor `2`) to a file.

Example:

```bash
ls missing-file 2> errors.txt
```

The error message is written to `errors.txt` instead of appearing in the terminal.

To append error messages:

```bash
ls another-missing-file 2>> errors.txt
```

### Redirecting output and errors separately

You can send stdout and stderr to different files:

```bash
some-command > output.txt 2> errors.txt
```

- Normal output goes to `output.txt`.
- Error messages go to `errors.txt`.

Replace `some-command` with a command you want to test.

## 9. Pipes: `|`

A **pipe** connects the standard output of one command to the standard input of another command.

Syntax:

```bash
command1 | command2
```

The first command produces data, and the second command receives that data as input.

Example:

```bash
ls | less
```

The output from `ls` is passed to `less`, allowing you to view it page by page.

### Combining multiple commands

You can connect more than two commands:

```bash
cat names.txt | sort | uniq
```

This sends the file contents to `sort`, then sends the sorted output to `uniq`.

A pipeline is processed from left to right: each pipe connects one command's stdout to the next command's stdin.

**Important:** A normal pipe connects stdout, not stderr. Error messages generally continue to go to the terminal unless you redirect them separately or explicitly combine the streams.

## 10. `tee` — Display and save output

The `tee` command reads from stdin, writes the data to stdout, and also saves it to one or more files.

It is useful when you want to see a command's output and keep a copy at the same time.

Example:

```bash
ls | tee listing.txt
```

The output is displayed in the terminal and written to `listing.txt`.

### Append with tee

By default, `tee` overwrites the target file. Use `-a` to append:

```bash
echo "New entry" | tee -a notes.txt
```

### Using tee in a pipeline

```bash
cat names.txt | sort | tee sorted-names.txt | less
```

The sorted output is saved to `sorted-names.txt` and also passed to `less`.

**Remember:** `tee` is a convenient way to save an intermediate result without breaking the pipeline.

## 11. Combining streams

Sometimes you want stdout and stderr to go to the same destination.

### Send both streams to one file

In Bash:

```bash
some-command > all-output.txt 2>&1
```

This redirects stdout to `all-output.txt`, then redirects stderr to the same destination as stdout.

The order matters. The shell processes redirections from left to right.

### A shorter Bash form

Bash also supports:

```bash
some-command &> all-output.txt
```

This sends both stdout and stderr to the same file.

To append both streams:

```bash
some-command &>> all-output.txt
```

These `&>` and `&>>` forms are Bash syntax; other shells may use different syntax.

### Send both streams to the same pipe

Bash provides `|&` to pipe stdout and stderr together to the next command:

```bash
some-command |& less
```

This is a Bash shorthand for redirecting stderr to the same destination as stdout and then piping the combined output.

### Discard output

Sometimes you do not need a command's output. Linux provides a special file called `/dev/null`, often described as a data sink.

Discard normal output:

```bash
some-command > /dev/null
```

Discard error messages:

```bash
some-command 2> /dev/null
```

Discard both:

```bash
some-command > /dev/null 2>&1
```

Use this only when you intentionally do not need the output or error information.

## 12. Common mistakes and useful patterns

### Redirection order matters

These commands are not equivalent:

```bash
some-command > all.txt 2>&1
some-command 2>&1 > output.txt
```

In the first command, stdout is sent to `all.txt`, then stderr is sent to the same destination.

In the second command, stderr is first connected to the current stdout (normally the terminal). Then stdout is redirected to `output.txt`. As a result, stdout goes to the file while stderr still goes to the terminal.

### A pipe does not automatically include errors

```bash
some-command | grep "warning"
```

This searches the command's stdout. It does not normally search stderr.

In Bash, to send both streams through the pipe:

```bash
some-command |& grep "warning"
```

### Quick reference

| Syntax | Purpose |
|---|---|
| `command < input.txt` | Read stdin from a file. |
| `command > output.txt` | Write stdout to a file, replacing its contents. |
| `command >> output.txt` | Append stdout to a file. |
| `command 2> errors.txt` | Write stderr to a file, replacing its contents. |
| `command 2>> errors.txt` | Append stderr to a file. |
| `command > all.txt 2>&1` | Send stdout and stderr to the same file. |
| `command &> all.txt` | Bash: send stdout and stderr to the same file. |
| `command1 | command2` | Send stdout of the first command to stdin of the second. |
| `command1 |& command2` | Bash: pipe stdout and stderr together. |
| `command | tee output.txt` | Display stdout and save a copy. |
| `command > /dev/null` | Discard stdout. |

---

## A beginner's learning tip

Practise with harmless commands and sample files:

1. Redirect the output of `ls` to a file, then view that file.
2. Run `sort` with input redirection.
3. Append another line to a text file with `>>`.
4. Send an error from a deliberately missing filename to a separate error file.
5. Connect `ls` to `less` using a pipe.
6. Use `tee` to display and save the output of a command.

Focus on understanding which stream each operator changes. Once stdin, stdout, and stderr make sense, redirection and pipelines become much easier to reason about.

---

<p align="center">
  <strong>Connect commands. Control streams. Build useful pipelines.</strong>
</p>
