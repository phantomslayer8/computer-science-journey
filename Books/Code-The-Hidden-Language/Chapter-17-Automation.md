# Chapter 17 — Automation

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Automation

---

## 1. From an Adding Machine to an Automated Machine

The earlier adding machine could perform operations, but it still needed a person to control each step. The goal of this chapter is to make the machine follow a stored sequence of instructions automatically.

The key idea is to store **instructions and data in memory**, then build hardware that fetches and executes those instructions.

## 2. Instructions and Operation Codes

A processor identifies an instruction through a numeric value called an **operation code (opcode)**.

The chapter's simple machine uses opcodes such as:

| Operation | Purpose |
|---|---|
| Load | Copy a value from memory into the accumulator |
| Store | Copy the accumulator's value into memory |
| Add | Add a memory value to the accumulator |
| Subtract | Subtract a memory value from the accumulator |
| Halt | Stop execution |

The opcode is not the operation itself. It is a code that causes the control circuitry to perform the required actions.

## 3. The Accumulator and Program Counter

The **accumulator** is an 8-bit latch inside the processor. It holds a value while arithmetic operations are performed.

The **Program Counter (PC)** is a 16-bit counter that holds the memory address of the next instruction byte to fetch. During normal execution, it advances through memory in order.

A 16-bit address can identify:

[
2^{16}=65,536
]

memory locations, or 64 KB when each location stores one byte.

## 4. Jump Instructions

Sequential execution is not always enough. A **Jump** instruction changes the Program Counter so execution continues from another memory address.

This makes it possible to place instructions in different parts of memory and connect them into a larger program.

A jump can also be conditional. A **conditional jump** changes the Program Counter only when a particular condition is true.

## 5. Carry and Zero Flags

The machine uses small latches to remember information produced by arithmetic operations.

- **Carry flag:** remembers the carry output from an addition or the relevant carry state during subtraction.
- **Zero flag:** becomes 1 when the arithmetic result is zero; otherwise it is 0.

These flags allow the processor to make decisions.

For example, a Jump If Not Zero instruction can repeat a section of code while the Zero flag remains 0.

## 6. Adding Larger Numbers

The adder is only 8 bits wide, but larger numbers can be processed one byte at a time.

For a multi-byte addition:

1. Add the lowest-order bytes.
2. Save the carry in the Carry latch.
3. Add the next pair of bytes using **Add with Carry**.
4. Continue through the remaining bytes.

The same idea extends to 16-bit, 24-bit, 32-bit, and larger values.

## 7. Separate Code and Data — Then One Memory

The chapter first uses separate memory arrays for instructions (**code**) and values (**data**). This makes the design easier to understand.

The design is later changed so that code and data share one RAM array. Instructions that need a memory value include its address as part of the instruction.

In this version, most instructions occupy three bytes:

- Byte 1: the opcode.
- Bytes 2 and 3: the 16-bit data address.

The machine fetches these bytes in sequence, latches the instruction and address, and then accesses the required data.

This design is more flexible, but fetching a multi-byte instruction takes additional clock cycles.

## 8. Loops and Conditional Jumps

A regular Jump repeats code forever if nothing stops it. A conditional jump allows a program to repeat only while a condition is met.

The chapter demonstrates multiplication through repeated addition:

- Keep adding the multiplicand to an accumulated result.
- Decrease a counter after each repetition.
- Use the Zero flag to detect when the counter reaches zero.
- Stop the loop when the condition is met.

This is the foundation of a **loop**: a sequence of instructions that runs repeatedly under the control of a condition.

The conditional jump is the important step that turns the automated adding machine into a general-purpose computer. It can make decisions and repeat operations rather than simply perform a fixed sequence.

## 9. What Makes a Computer?

The chapter identifies four main parts of a digital computer:

1. **Processor (CPU):** executes instructions and controls operations.
2. **Memory:** stores instructions and data.
3. **Input:** supplies information to the computer.
4. **Output:** presents results.

The processor includes several components:

- **Accumulator:** holds a value for arithmetic.
- **Arithmetic Logic Unit (ALU):** performs arithmetic and, in more advanced processors, logical operations.
- **Program Counter:** tracks the next instruction address.
- **Control circuitry:** generates signals that coordinate the components.

A digital computer works with discrete values. The chapter contrasts this with analog computers, which work with continuously varying quantities.

## 10. Hardware, Software, and Machine Language

**Hardware** is the physical equipment: circuits, wires, switches, memory, and processor components.

**Software** is the set of instructions and data stored in memory. It can be changed without rebuilding the physical hardware.

The numeric opcodes understood by a processor form its **machine language**. A program written in machine language is made up of bytes that the processor interprets as instructions and data.

## 11. Assembly Language

Writing a program as raw numeric opcodes is difficult for people. **Assembly language** provides short names, called **mnemonics**, for machine instructions.

Examples include:

| Mnemonic | Meaning |
|---|---|
| LOD | Load |
| STO | Store |
| ADD | Add |
| SUB | Subtract |
| JMP | Jump |
| JZ | Jump if Zero |
| JNZ | Jump if Not Zero |
| HLT | Halt |

Assembly language also uses symbolic names called **labels** to refer to memory locations. Labels make programs easier to read and reduce the need to manually track numeric addresses.

A semicolon introduces a **comment**. Comments explain the code for human readers and are not executed by the processor.

Assembly language and machine language are two representations of the same instructions: each assembly statement corresponds to specific machine-code bytes.

## 12. Bugs and Program Testing

A **bug** is an error in a program. A wrong opcode, incorrect address, or unintended jump can cause a program to produce incorrect results or overwrite important memory.

The chapter's example also shows that a program can work once but fail when run again if it does not reset or restore the data it changes.

This is why programs need careful testing, and why programmers must understand how instructions affect both memory and processor state.

---

## Key Takeaways

- An opcode tells the processor which operation to perform.
- The accumulator holds values used in arithmetic.
- The Program Counter identifies the next instruction to fetch.
- Jump instructions change the normal sequential flow of execution.
- Carry and Zero flags store information about arithmetic results.
- Conditional jumps make loops and decision-making possible.
- Code and data can be stored in separate memories or in one shared memory.
- A computer has a processor, memory, input, and output.
- The ALU performs arithmetic and logical operations.
- Hardware is the physical machine; software is the instructions and data.
- Machine language uses numeric opcodes; assembly language gives those instructions readable mnemonics.
- Labels and comments make assembly programs easier to understand.
- Bugs can come from incorrect instructions, addresses, or assumptions about program state.

## Final Understanding

A computer becomes more than a calculator when it can fetch instructions from memory, execute them automatically, and change its path based on conditions. The Program Counter, arithmetic flags, and conditional jumps make repetition and decision-making possible. This is the foundation of programmable computers and software.

---

*Notes written in my own words from Chapter Seventeen, “Automation,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
