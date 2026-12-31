# Chapter 22: The Operating System

## 1. From Hardware to a Working Computer

A computer needs software as well as hardware. When power is first applied, RAM does not automatically contain a useful program. The processor begins executing instructions from a particular starting address, so a working system needs a way to place valid instructions there.

Early computers could use a hardware control panel to enter machine-code bytes manually. This worked, but it was slow and inconvenient.

The chapter builds up a more useful system:
- Initialization code prepares the computer after reset.
- A keyboard handler responds to key presses.
- A command processor interprets commands typed by the user.
- ROM keeps essential startup code when power is off.
- Disk storage keeps programs and data for later use.

## 2. Initialization and Keyboard Handling

When the processor is reset, initialization code prepares the system.

Typical tasks include:
- Setting the stack pointer to a valid memory location.
- Clearing video memory so random characters disappear.
- Setting the cursor to its starting position.
- Enabling interrupts so the processor can respond to keyboard events.

When a key is pressed, the keyboard sends an interrupt. The processor runs a keyboard handler, which reads the scan code and interprets it.

The handler can:
- Convert a key and its modifier state into an ASCII character.
- Display the character at the cursor position (often called echoing).
- Move the cursor forward.
- Process Backspace by replacing the previous character with a space and moving the cursor back.
- Treat Enter as the end of a command line.

## 3. A Simple Command Processor

The chapter's example command processor understands commands for working with memory:

| Command | Purpose |
|---|---|
| W | Write bytes to memory at a specified address. |
| D | Display bytes stored at an address. |
| R | Run a program starting at an address. |

This turns the computer into an interactive system: a person can type commands and see the computer respond.

The command processor can later gain commands to store memory contents on disk and load them back. Without a file system, however, a person must manually track which disk sectors contain each program.

## 4. ROM, PROM, and EPROM

Essential startup code must remain available when the computer is switched off.

- ROM (Read-Only Memory) retains its contents without power.
- PROM can be programmed once.
- EPROM can be erased using ultraviolet light and programmed again.

A small bootstrap program in ROM can start the process of loading a larger operating system from disk into RAM. This process is called booting.

## 5. Why a File System Is Needed

A file system organizes disk data into named files.

A file:
- Contains related data.
- Occupies one or more disk sectors.
- Has a name that makes it easier to identify.
- Can use nonconsecutive sectors, so files can still be stored when free disk space is fragmented.

A file system keeps track of where file contents are located, removing the need for people to manage sector locations manually.

## 6. CP/M

CP/M (Control Program for Microcomputers) was an important operating system for 8-bit processors such as the Intel 8080.

Its disk file system uses a directory containing an entry for each file. The directory records information such as the file name and the disk blocks belonging to it.

### File names and file types

CP/M used the 8.3 naming convention:
- Up to eight characters for the filename.
- Up to three characters for the file type, after a period.

Examples: MYLETTER.TXT and CALC.COM.

A text file contains readable character codes, commonly ASCII. A binary file contains data that is not necessarily readable as text, such as machine instructions.

### Loading and running programs

CP/M includes a command processor that displays a prompt and accepts commands. It can list files, erase or rename them, display text files, and load programs.

When a user enters a program name, CP/M can load the corresponding program file into the Transient Program Area (TPA) in memory and begin executing it.

The system itself is loaded from disk during startup by a small bootstrap loader stored in ROM.

## 7. The Main Parts of CP/M

The chapter describes CP/M as three main software components:

| Component | Responsibility |
|---|---|
| BIOS | Communicates with the computer's actual hardware. |
| BDOS | Provides disk and file-system services. |
| CCP | Provides the command prompt and processes user commands. |

The Application Programming Interface (API) is the set of functions that programs can use to request common services.

For example, a program can ask the operating system to read a key, display a character, or work with a file. It does not need to know the detailed hardware operations or disk-sector layout.

This separation makes programs more portable: different computers can run the same program if they provide a compatible operating system interface.

## 8. MS-DOS and the FAT File System

The chapter traces MS-DOS back to QDOS and 86-DOS, and describes its adoption for the IBM PC.

MS-DOS used the File Allocation Table (FAT) file system:
- Disk space is divided into clusters.
- A file occupies one or more clusters.
- The directory entry identifies the file's starting cluster.
- The FAT records how the clusters belonging to a file link together.

Early MS-DOS also used the 8.3 filename convention. Its command processor was COMMAND.COM.

MS-DOS provided operating-system services, but many programs accessed PC hardware directly for speed or capabilities that the operating system did not provide. This made compatibility with the original IBM PC hardware especially important.

## 9. Directories and Hierarchical File Systems

As disks grew and held more files, a single flat list became difficult to manage.

MS-DOS 2.0 introduced a hierarchical file system:
- The root directory is the starting directory.
- Subdirectories are directories inside other directories.
- Directories group related files and can contain further directories.

This creates a tree-like organization. The chapter notes that this approach was influenced by UNIX.

## 10. UNIX, Multitasking, and Virtual Memory

UNIX was developed at Bell Labs in the early 1970s, with major contributions from Ken Thompson and Dennis Ritchie.

Important ideas discussed in the chapter include:

- Portability: UNIX was designed to be adapted to different types of computers.
- Text-based tools: Many utilities read text, process it, and produce text output. Utilities can be connected into pipelines.
- Time-sharing: A computer can serve multiple users at terminals by rapidly switching between their work.
- Multitasking: The operating system manages multiple programs that are active concurrently.
- Memory management: The operating system must allocate memory among programs and keep their use from interfering.
- Virtual memory: When RAM is insufficient, some memory contents can be temporarily kept in storage and brought back when needed.

Multitasking and multiple users make the operating system's work more complex, especially when programs need memory or access the same files.

## 11. GNU, Linux, and Graphical Systems

The chapter introduces the GNU project, founded by Richard Stallman, which aimed to create a UNIX-compatible software environment that could be freely shared and modified.

It also discusses Linux, developed initially by Linus Torvalds, as the kernel used with GNU and other software to form operating systems.

The chapter closes by noting the growth of graphical operating systems, including Microsoft Windows and the Apple Macintosh. These systems use visual interfaces to make computers and applications easier to operate.

## Key Takeaways

- Hardware needs startup software before a computer can do useful work.
- Initialization code prepares memory, the display, the stack, and interrupts.
- Keyboard handlers and command processors make a computer interactive.
- A bootstrap loader starts the process of loading an operating system.
- A file system organizes data into named files and tracks their disk locations.
- CP/M separated hardware access, disk services, and command processing into BIOS, BDOS, and CCP.
- An API lets programs request operating-system services without directly controlling every device.
- FAT links the clusters that make up files.
- Hierarchical directories organize files into folders and subfolders.
- UNIX introduced influential ideas around portability, text tools, and time-sharing.
- Multitasking requires careful memory and file management; virtual memory helps when RAM is limited.
- GNU tools and the Linux kernel became important parts of UNIX-compatible computing environments.
