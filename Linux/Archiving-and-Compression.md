# Archiving and Compression

> Learn how to group files into archives, compress data, and extract files using common Linux command-line tools.

<p align="center">
  <strong>Organize files · Reduce file size · Extract data safely</strong>
</p>

---

## Contents

- [1. Archiving and compression](#1-archiving-and-compression)
- [2. TAR](#2-tar)
- [3. GZIP and GUNZIP](#3-gzip-and-gunzip)
- [4. ZIP and UNZIP](#4-zip-and-unzip)
- [5. XZ](#5-xz)
- [6. Choosing a format](#6-choosing-a-format)
- [7. Useful commands and safe practices](#7-useful-commands-and-safe-practices)

## 1. Archiving and compression

Archiving and compression are related, but they are not the same thing.

- **Archiving** combines multiple files and directories into one archive.
- **Compression** reduces the amount of space needed to store data.

For example, `tar` can combine a directory into one archive without compressing it. It can also work with compression tools such as gzip and xz.

Common formats include:

| Format | Typical use |
|---|---|
| `.tar` | Archive containing files and directories; not necessarily compressed. |
| `.tar.gz` or `.tgz` | TAR archive compressed with gzip. |
| `.zip` | Archive format that supports compression. |
| `.xz` | Compressed file, commonly used for efficient compression. |
| `.tar.xz` | TAR archive compressed with xz. |

## 2. TAR

**TAR** (Tape Archive) is a tool for collecting files and directories into a single archive.

### Create an archive

Basic syntax:

```
tar -cf archive.tar file1 file2 directory/
```

- `-c`: create an archive.
- `-f`: specify the archive file name.

Example:

```
tar -cf project.tar project/
```

This creates `project.tar` containing the `project/` directory.

### List archive contents

```
tar -tf project.tar
```

The `-t` option lists the contents without extracting them.

### Extract an archive

```
tar -xf project.tar
```

The `-x` option extracts the archive into the current directory.

### Extract into a chosen directory

```
mkdir extracted
tar -xf project.tar -C extracted/
```

The `-C` option selects the directory where the archive is extracted. The destination directory should already exist.

## 3. GZIP and GUNZIP

**gzip** compresses files. **gunzip** decompresses gzip-compressed files.

### Compress a file

```
gzip report.txt
```

This normally replaces `report.txt` with `report.txt.gz`.

To keep the original file, use `-k`:

```
gzip -k report.txt
```

### Decompress a gzip file

```
gunzip report.txt.gz
```

This restores the uncompressed file.

### View compression information

```
gzip -l report.txt.gz
```

This displays information about the compressed file.

### Create a compressed TAR archive

A common use is combining TAR and gzip:

```
tar -czf project.tar.gz project/
```

- `-c`: create an archive.
- `-z`: use gzip compression.
- `-f`: specify the archive file.

List its contents:

```
tar -tzf project.tar.gz
```

Extract it:

```
tar -xzf project.tar.gz
```

## 4. ZIP and UNZIP

**zip** creates ZIP archives, and **unzip** lists or extracts their contents. ZIP is commonly used when sharing files across different operating systems.

### Create a ZIP archive

```
zip files.zip report.txt notes.txt
```

### Compress a directory

Use `-r` to include a directory and its contents:

```
zip -r project.zip project/
```

### List ZIP contents

```
unzip -l project.zip
```

### Extract a ZIP archive

```
unzip project.zip
```

### Extract into a chosen directory

```
mkdir extracted
unzip project.zip -d extracted/
```

The `-d` option specifies the extraction destination.

## 5. XZ

**xz** is a compression tool that often achieves a smaller file size than gzip, though compression can take more time and resources.

### Compress a file

```
xz report.txt
```

This normally replaces the original with `report.txt.xz`.

To keep the original file:

```
xz -k report.txt
```

### Decompress an XZ file

```
unxz report.txt.xz
```

### Create a TAR archive compressed with XZ

```
tar -cJf project.tar.xz project/
```

The `-J` option tells TAR to use xz compression.

List its contents:

```
tar -tJf project.tar.xz
```

Extract it:

```
tar -xJf project.tar.xz
```

## 6. Choosing a format

| Tool or format | Best understood as |
|---|---|
| `tar` | Combines files and directories into one archive. |
| `gzip` / `gunzip` | Compresses and decompresses individual gzip files. |
| `zip` / `unzip` | Creates, lists, and extracts ZIP archives. |
| `xz` | Compresses and decompresses files using the XZ format. |
| `tar.gz` | A TAR archive compressed with gzip. |
| `tar.xz` | A TAR archive compressed with xz. |

### Quick comparison

- Use `tar` when you want to bundle multiple files or directories.
- Use `tar.gz` when you want a widely supported compressed TAR archive.
- Use `zip` when sharing a ZIP archive with users on different operating systems.
- Use `xz` when a smaller compressed file is useful and the extra compression time is acceptable.

## 7. Useful commands and safe practices

| Command | Purpose |
|---|---|
| `tar -cf archive.tar folder/` | Creates an uncompressed TAR archive. |
| `tar -tf archive.tar` | Lists TAR archive contents. |
| `tar -xf archive.tar` | Extracts a TAR archive. |
| `tar -czf archive.tar.gz folder/` | Creates a gzip-compressed TAR archive. |
| `tar -xzf archive.tar.gz` | Extracts a gzip-compressed TAR archive. |
| `gzip file` | Compresses a file with gzip. |
| `gunzip file.gz` | Decompresses a gzip file. |
| `zip -r archive.zip folder/` | Creates a ZIP archive from a directory. |
| `unzip -l archive.zip` | Lists ZIP archive contents. |
| `unzip archive.zip -d folder/` | Extracts a ZIP archive into a directory. |
| `xz file` | Compresses a file with xz. |
| `unxz file.xz` | Decompresses an XZ file. |

### Common mistakes

- **Confusing archiving with compression:** a plain `.tar` file is not automatically compressed.
- **Forgetting the TAR options:** `-c` creates, `-t` lists, and `-x` extracts.
- **Overwriting or replacing the original:** gzip and xz normally remove the uncompressed input after successful compression; use `-k` to keep it.
- **Extracting into the wrong directory:** check where you are and choose an extraction destination deliberately.
- **Assuming an archive is safe because it is compressed:** archives can contain unexpected paths or files.

### Safe practices

- List archive contents before extracting files from an unfamiliar source.
- Extract unfamiliar archives into a new, empty directory.
- Check available disk space before extracting large archives.
- Do not run files or scripts just because they came from an archive.
- Keep backups of important data before replacing or overwriting files.
- Use trusted sources and verify checksums or signatures when they are provided.
- Be careful with extraction paths and archive contents, especially when working with system directories.

### Remember

Archiving groups files together, while compression reduces their size. TAR is commonly combined with gzip or xz, while ZIP provides an archive format with built-in compression. Inspect unfamiliar archives and choose the extraction location carefully.

---

<p align="center">
  <strong>Archive carefully. Compress efficiently. Extract safely.</strong>
</p>