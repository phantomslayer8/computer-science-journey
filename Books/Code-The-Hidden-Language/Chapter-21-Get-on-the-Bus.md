# Chapter 21: Get on the Bus

## 1. A Computer Needs More Than a Processor

A microprocessor needs other components to form a complete computer:

- **RAM** holds the machine instructions and data currently being used.
- **Input devices** provide information to the computer.
- **Output devices** show or communicate the results.
- **Long-term storage** keeps programs and data when power is turned off.

The components communicate through a **bus**: a group of signals shared between the parts of a computer.

## 2. The Main Bus Signals

A bus carries several kinds of signals:

| Signal | Purpose |
|---|---|
| Address | Identifies the memory location or device being accessed. |
| Data output | Carries information from the processor to memory or another device. |
| Data input | Carries information from memory or a device to the processor. |
| Control | Coordinates operations, such as reading or writing. |

The bus also distributes power to the circuit boards.

A key point: input and output depend on which component you are describing. Data output from the processor is data input to RAM.

## 3. Expansion Boards and Bus Standards

Early computers often used a motherboard with slots for separate circuit boards.

- The **S-100 bus** was used by early home computers such as the Altair.
- Its 100 connectors allowed boards to share address, data, and control signals.
- The original IBM PC used a bus later known as **ISA**.
- Later bus designs included MCA, EISA, and PCI.

A bus must support the processor's address width, data width, and operating speed. As processors become faster and handle wider data, older buses can become limitations.

### Open and closed architecture

- **Open architecture** makes hardware specifications available so other manufacturers can build compatible expansion boards and devices.
- **Closed architecture** keeps more of the design proprietary, limiting how other companies can make compatible hardware.

Publishing a bus standard can encourage third-party products, increase compatibility, and help an ecosystem grow.

## 4. Interrupts and Direct Memory Access

Two important ways devices interact with the processor are interrupts and DMA.

### Interrupts

An **interrupt** is a signal from a device requesting the processor's attention.

For example, a keyboard can signal that a key event needs to be handled. The processor temporarily responds to the interrupt and runs the appropriate handler.

### Direct Memory Access (DMA)

Normally, the processor manages transfers between devices and RAM. With **DMA**, a device can take control of the bus and transfer data directly to or from memory.

This reduces the amount of work the processor must do during large transfers.

## 5. Building a RAM Board

The chapter uses the 2102 memory chip as an example.

- Each 2102 stores 1,024 bits.
- It has address inputs, a data input, a data output, a read/write control, and a chip-select signal.
- Eight 1-bit chips can be connected in parallel to store 1,024 8-bit values: a 1 KB memory bank.
- Four such banks make a 4 KB memory board.

The address signals do more than select a location inside a chip:
- Lower address bits select a location within a bank.
- Other bits select which bank is active.
- Higher address bits determine which part of the processor's address space the board responds to.

A **DIP switch** can be used to configure the address range assigned to a board.

### Chip select and tri-state outputs

The chip-select signal determines whether a memory chip responds.

A **tri-state output** can be:
1. Logical 0
2. Logical 1
3. High-impedance (effectively disconnected)

This third state lets multiple devices share data lines safely, provided only the selected device drives the bus at a time.

## 6. SRAM and DRAM

Two major types of semiconductor memory are:

| Type | Main idea | Important characteristic |
|---|---|---|
| SRAM | Stores each bit using a circuit that retains its state while powered. | Fast, but uses more transistors per bit. |
| DRAM | Stores each bit using a much smaller cell. | Higher density, but needs periodic refreshing. |

Both are volatile: their contents are lost when power is removed.

DRAM became widely used because it can store more data in less space, even though its supporting circuitry must periodically refresh the stored values.

Modern memory modules such as SIMMs and DIMMs contain multiple memory chips.

## 7. How a Video Display Works

A traditional CRT display forms an image by sweeping an electron beam across the screen.

- A **scan line** is one horizontal pass across the screen.
- **Horizontal retrace** moves the beam back to begin the next line.
- **Vertical retrace** returns it to the top after the final line.
- Synchronization signals keep the display's scanning in step.

A computer can treat the image as a grid of small dots called **pixels** (picture elements).

The number of pixels across and down is the display's resolution. For example, 320 × 200 means 320 horizontal pixels and 200 vertical pixels.

## 8. Text and Graphics on the Screen

A text display can store a character code for each screen position. A separate **character generator**, commonly implemented with ROM, converts that code into the pixel pattern for the character.

For example:
- A 320 × 200 display can show 40 columns by 25 rows when each character occupies an 8 × 8 pixel cell.
- The video RAM stores the character codes.
- The character generator stores the patterns that determine how each character looks.
- A cursor position indicates where the next character should appear.

A graphics display stores pixel information more directly.

The memory required depends on the number of pixels and how many bits represent each pixel:

\[
\text{Video memory} = \text{width} \times \text{height} \times \text{bits per pixel}
\]

More bits per pixel allow more possible colors or shades, but require more memory.

The chapter also introduces **aspect ratio**, the relationship between a display's width and height. A 640 × 480 image has a 4:3 aspect ratio.

## 9. Keyboard Input

A keyboard key is a switch. Keyboard hardware identifies which key is pressed and sends a **scan code**.

A scan code is not necessarily an ASCII code:
- The same physical letter key can produce different text depending on Shift or other modifier keys.
- Some keys do not represent printable characters at all.
- Software interprets scan codes and determines the appropriate action or character.

Keyboard hardware can repeatedly scan a matrix of keys to detect which switches are pressed. It can also maintain key states and use an interrupt to notify the processor when an event occurs.

## 10. Long-Term Storage

RAM is volatile, so a computer needs non-volatile storage to preserve information.

Early storage methods included:
- **Punch cards and paper tape**: represent data using holes, but are not convenient to reuse.
- **Magnetic tape**: stores data magnetically and is useful for sequential access and archiving.
- **Magnetic disks**: allow quicker access to different stored locations.

### How disks organize data

A disk surface is divided into:
- **Tracks**: concentric rings.
- **Sectors**: subdivisions of a track that store blocks of data.

A disk drive uses read/write heads to access the magnetic information. Hard disks generally provide more capacity and speed than older floppy disks.

### Memory versus storage

| Memory (RAM) | Storage |
|---|---|
| Usually volatile | Non-volatile |
| Directly addressed by the processor | Accessed through a storage device and its interface |
| Holds data and instructions currently in use | Keeps files and programs for later use |

A useful analogy is that RAM is like a desk where you work with things directly, while storage is like a filing cabinet where you keep things until you need them.

The operating system manages files and helps move information between storage and memory.

## Key Takeaways

- A bus connects computer components through shared address, data, and control signals.
- Open architecture can encourage compatible third-party hardware.
- Interrupts request processor attention; DMA transfers data without requiring the processor to manage every step.
- RAM boards combine memory chips and use address decoding and chip-select signals.
- Tri-state outputs allow devices to share bus lines without driving them all at once.
- SRAM and DRAM are volatile, but DRAM provides greater density and requires refreshing.
- Video memory stores either character codes or pixel data.
- Keyboards send scan codes that software interprets.
- Disks and tapes provide non-volatile storage.
- RAM is working memory; storage keeps data for the longer term.
