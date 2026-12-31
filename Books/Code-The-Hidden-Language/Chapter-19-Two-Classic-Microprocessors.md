# Chapter 19 — Two Classic Microprocessors

## 1. The Intel 8080 and Motorola 6800

This chapter explores two important 8-bit microprocessors introduced in 1974:

- **Intel 8080:** About 6,000 transistors, a 2 MHz clock, and 64 KB of addressable memory.
- **Motorola 6800:** About 4,000 transistors, initially running at 1 MHz, and also able to address 64 KB.

A microprocessor is the CPU integrated onto one silicon chip. It still needs memory, input and output devices, and supporting chips to form a complete computer.

## 2. How a microprocessor communicates

The 8080 uses pins to communicate with the rest of the computer:

- **Address lines (A0–A15):** Select a memory location. Sixteen address lines can identify (2^{16}), or 65,536, locations.
- **Data lines (D0–D7):** Transfer one 8-bit byte at a time. They carry data into or out of the processor.
- **Control signals:** Coordinate operations such as reading, writing, and resetting.
- **Clock signals:** Coordinate the timing of processor operations.

After reset, the 8080 begins by fetching the instruction at memory address 0000h. It then continues fetching and executing instructions according to the program counter and the instructions it encounters.

8080 instructions can occupy one, two, or three bytes. Its instruction set has many more operations than the simple computer introduced earlier, but multiplication and division still need to be built from simpler instructions.

## 3. Registers

The 8080 contains an 8-bit accumulator, called **A**, and six additional 8-bit registers:

- B and C
- D and E
- H and L

Registers hold values inside the processor so that programs can work with them without repeatedly accessing RAM. This usually makes operations faster.

Some registers can be paired to hold 16-bit values:

- **BC**
- **DE**
- **HL**

The HL pair is especially useful for holding a memory address.

## 4. Moving data and addressing memory

The 8080 has several ways to move data:

- **LDA / STA:** Load the accumulator from a specified memory address or store the accumulator at that address.
- **MOV:** Copy a value between registers, or between a register and the memory location addressed by HL.
- **MVI:** Put an immediate byte value directly into a register or the memory location addressed by HL.
- **LDAX / STAX:** Use the BC or DE register pair as a memory address for loading or storing.

These instructions illustrate three addressing methods:

1. **Direct addressing:** The memory address is included in the instruction.
2. **Indexed or register-indirect addressing:** A register pair, such as HL, contains the memory address.
3. **Immediate addressing:** The data value itself follows the opcode.

The 8080's MOV opcodes are organized efficiently: bits within the opcode identify the destination and source. This lets one instruction pattern represent many register-to-register and register-to-memory combinations.

## 5. Arithmetic and logical operations

The accumulator is central to many 8080 arithmetic instructions:

- **ADD:** Add a value to A.
- **ADC:** Add a value and the carry flag to A.
- **SUB:** Subtract a value from A.
- **SBB:** Subtract a value and the borrow represented by the carry flag.
- **AND, OR, XOR:** Perform bitwise logical operations.
- **CMP:** Compare a value with A by performing a subtraction for the flags, without keeping the subtraction result in A.

The ADC and SBB instructions make it possible to perform arithmetic on values wider than 8 bits. A program can process the low byte first and then include the carry or borrow when processing the high byte.

## 6. Flags

The 8080 stores status information in flags:

- **Sign:** Indicates whether the most significant bit of the result is set.
- **Zero:** Set when the result is zero.
- **Parity:** Indicates whether the result contains an even number of 1 bits.
- **Carry:** Records a carry or borrow condition from arithmetic.
- **Auxiliary Carry:** Records a carry between the low and high nibbles; it is used by the decimal-adjust instruction.

Programs can use these flags to make decisions. For example, CMP can compare two values and a conditional jump can then choose what to do based on the Zero or Carry flag.

## 7. Jumps, calls, and subroutines

A **Jump** changes the Program Counter so that execution continues at another memory address. Conditional jumps make that change only when a particular flag condition is true.

A **Call** also transfers execution to another location, but first saves the return address on the stack. A **Return** retrieves that saved address and continues the original program.

This makes subroutines possible: a useful section of code can be written once and called from different places. The stack can also preserve registers that a subroutine temporarily uses.

## 8. Input, output, and interrupts

The 8080 provides separate I/O port addresses in addition to its 65,536 memory addresses.

- **IN:** Reads a byte from an input port into the accumulator.
- **OUT:** Writes the accumulator's byte to an output port.

An **interrupt** lets a peripheral request the processor's attention. The processor can pause its normal work, run an interrupt-handling routine, and then return to the interrupted program. The 8080 has instructions to enable and disable interrupts, along with restart instructions that transfer control to fixed locations.

The Motorola 6800 handles I/O differently: its devices use addresses within the normal memory address space. This is an example of memory-mapped I/O.

## 9. Comparing the 8080 and 6800

Both processors have 16-bit address buses and 8-bit data buses, but their internal programming models differ.

| Feature | Intel 8080 | Motorola 6800 |
|---|---|---|
| Main registers | A, B, C, D, E, H, L | Accumulators A and B |
| Address register support | Register pairs BC, DE, HL | 16-bit index register |
| I/O | Separate I/O ports | Memory-mapped I/O |
| Status flags | Includes parity | Includes overflow instead of parity |
| Branch instructions | Conditional jumps | Conditional branches |

Their instruction sets are different, so machine code written for one processor cannot simply run on the other.

## 10. Little-endian and big-endian

The two processors store multi-byte values in different byte orders:

- **Little-endian (8080):** The least-significant byte is stored at the lower memory address.
- **Big-endian (6800):** The most-significant byte is stored at the lower memory address.

For example, the 16-bit value 347Bh is stored as:

| Format | Lower address | Next address |
|---|---|---|
| Little-endian | 7Bh | 34h |
| Big-endian | 34h | 7Bh |

Neither ordering is inherently better. The important point is that software and systems must agree on how multi-byte values are represented when exchanging data.

## 11. What followed these processors?

The chapter traces several later developments:

- The Z-80 extended the 8080 instruction set while remaining compatible with 8080 machine code.
- The 6502, related to the 6800, was used in the Apple II.
- Intel's 8086 introduced a 16-bit processor design that became an ancestor of the x86 family.
- The Motorola 68000 continued the 6800 lineage and was used in early Macintosh computers.
- RISC designs aimed to improve performance through simpler, more regular instructions and plentiful registers.
- Emulators can run software for a different instruction set by interpreting its instructions and reproducing their effects.

Modern processors also use techniques such as **pipelining**, which overlaps stages of instruction processing, and **cache memory**, which keeps frequently needed instructions or data close to the processor.

## Key takeaways

- A microprocessor is the CPU on a chip, but a complete computer needs memory, input/output, and supporting hardware.
- Address lines select locations; data lines carry bytes; control and clock signals coordinate operations.
- Registers reduce the need to access slower external memory.
- Addressing modes describe how an instruction identifies the data it uses.
- Flags allow programs to make decisions after arithmetic and comparison operations.
- Calls, returns, and the stack support reusable subroutines.
- The 8080 and 6800 illustrate different processor designs and I/O approaches.
- Endianness describes the order in which bytes of a multi-byte value are stored.
- Processor compatibility depends on instruction sets and data representation, not just similar hardware.

---

*Notes written in my own words while studying Chapter 19 of Charles Petzold's Code: The Hidden Language of Computer Hardware and Software.*
