# Chapter 18 — From Abaci to Chips

## 1. Early tools for calculation

People created tools to make calculations easier:

- **Abacus:** Beads on rods or wires used to represent numbers and perform calculations.
- **Logarithms:** John Napier developed them to make multiplication and division easier. Multiplication could be changed into addition by adding logarithms.
- **Slide rule:** Used logarithmic scales to help perform calculations.
- **Napier's Bones:** Numbered strips that helped with multiplication.
- **Mechanical calculators:** Devices using wheels, gears, and levers. Blaise Pascal and Gottfried Wilhelm Leibniz were important early designers.

A major difficulty in mechanical adding machines was handling the **carry** correctly.

## 2. Jacquard loom and punched cards

- Joseph Marie Jacquard developed a loom controlled by punched cards.
- The holes in the cards represented instructions for weaving patterns.
- This showed how a physical pattern could control an automated process.

Punched cards later became important in computing.

## 3. Charles Babbage and programmable machines

### Difference Engine

- Charles Babbage designed the Difference Engine to calculate mathematical tables.
- It used mechanical parts to perform repeated additions and reduce calculation errors.
- The machine was never completed during his lifetime.

### Analytical Engine

Babbage later designed a more general machine called the **Analytical Engine**.

Its main parts included:

- **Store:** Comparable to computer memory.
- **Mill:** Performed arithmetic operations.
- **Punched cards:** Supplied instructions to the machine.

The design included repeated operations and conditional jumps. Ada Byron (Ada Lovelace) described how groups of operations could be repeated in cycles.

**Important idea:** Babbage's design introduced many concepts associated with programmable computers, even though the complete machine was not built.

## 4. Hollerith and data processing

Herman Hollerith developed a punched-card system to process information for the 1890 United States census.

- Cards stored information through patterns of holes.
- A tabulating machine detected the holes electrically and increased counters.
- A sorting machine separated cards into groups.
- The system processed much more information in less time than the earlier census process.

Hollerith founded the Tabulating Machine Company. Through later mergers, it became part of the company renamed **IBM** in 1924.

## 5. The first electronic and electromechanical computers

Early computers used different technologies and ways of storing programs.

- **Conrad Zuse:** Built early binary computers and used punched film to provide program instructions.
- **George Stibitz:** Built a small relay-based binary adder, later leading to work at Bell Labs.
- **Harvard Mark I:** A relay-based computer completed in 1943, developed through work involving Howard Aiken, Harvard, and IBM.
- **Colossus:** An early electronic computer used during World War II to help analyse encrypted German communications.
- **ENIAC:** A large electronic computer built using vacuum tubes and completed in 1945.

Relays were mechanical and could wear out. Vacuum tubes switched much faster, but they consumed considerable power, produced heat, and could burn out.

## 6. Stored-program computers and von Neumann architecture

The ENIAC was programmed by changing switches and plugging in cables. The EDVAC design introduced a different approach.

The **stored-program concept** means that a computer stores both program instructions and data in memory.

Key ideas include:

- Instructions are stored in memory in sequence.
- A program counter keeps track of the next instruction.
- The computer can change the normal sequence using conditional jumps.
- Binary numbers are used internally.

This design is known as **von Neumann architecture**.

A limitation is the **von Neumann bottleneck**: the processor spends time fetching instructions from memory, so moving instructions and data between memory and the processor can limit performance.

Early memory technologies included mercury delay lines and magnetic core memory.

## 7. Information theory and cybernetics

- **Claude Shannon:** Connected Boolean algebra with switching circuits and helped establish information theory. Information theory studies how digital information can be communicated despite noise.
- **Norbert Wiener:** Developed cybernetics, a field concerned with control and communication in animals, people, and machines.

These ideas helped shape the way people think about information, communication, and automated systems.

## 8. The transistor

In 1947, John Bardeen and Walter Brattain demonstrated the first working transistor at Bell Labs, building on earlier ideas by William Shockley.

A **transistor** is a semiconductor device that can control electrical current. It can be used for amplification and switching.

Compared with vacuum tubes, transistors are:

- Smaller.
- More power-efficient.
- Less heat-producing.
- More reliable and longer-lasting.

Transistors made it practical to build smaller electronic computers. They can also be connected to form logic gates, just like relays and vacuum tubes.

## 9. Integrated circuits (ICs)

Even with transistors, building a computer required connecting a huge number of individual components.

The **integrated circuit (IC)** solved much of this problem by placing multiple electronic components on a single piece of semiconductor material.

- Geoffrey Dummer described the idea of electronic equipment built as a solid block.
- Jack Kilby and Robert Noyce independently developed important versions of the integrated-circuit idea.
- ICs could contain interconnected components such as transistors and resistors.
- Mass production made them increasingly practical and economical.

An IC is commonly called a **chip**.

### Moore's Law

In 1965, Gordon Moore observed that the number of transistors on a chip had been increasing rapidly. His prediction became known as **Moore's Law**: the number of transistors on a chip would continue to grow at a regular pace.

The chapter describes historical integration categories:

- **SSI:** Small-scale integration.
- **MSI:** Medium-scale integration.
- **LSI:** Large-scale integration.
- **VLSI:** Very-large-scale integration.

## 10. TTL and CMOS

The chapter introduces two important integrated-circuit logic families:

- **TTL (Transistor-Transistor Logic):** The 7400 series included chips containing preconnected logic gates and common components such as flip-flops, adders, selectors, and decoders.
- **CMOS (Complementary Metal-Oxide Semiconductor):** The 4000 series was another widely used family.

The chapter compares them in the context of the technology available in the 1970s. TTL was generally faster in the examples discussed, while CMOS used less power and could operate over a wider supply-voltage range.

A chip's **propagation time** is the delay between a change at its input and the corresponding change at its output.

Chips can be connected using a breadboard while experimenting, wire-wrapping for more permanent connections, or a printed circuit board (PCB).

## 11. The first microprocessor

Intel developed the **4004**, released in 1971. It is described in the chapter as the first microprocessor, or computer on a chip.

The chapter compares processors using three important measurements:

1. **Data width:** How many bits the processor handles at a time.
2. **Clock speed:** The rate of the clock signal that controls processor operations.
3. **Addressable memory:** How much memory the processor can directly address.

The Intel 4004 was a 4-bit processor. Later processors increased their data width, clock speeds, and addressable memory.

A processor with a smaller data width can still work with larger numbers by processing them in smaller pieces. The main difference is often how quickly it can complete the work.

## Key takeaways

- Calculation tools gradually developed from the abacus and mechanical calculators into programmable machines.
- Punched cards were used both to control machines and to store information.
- Babbage's Analytical Engine introduced ideas such as memory, an arithmetic unit, and programmable operations.
- Stored-program architecture keeps instructions and data in memory.
- Relays, vacuum tubes, and transistors can all be used to build logic circuits, but they differ in speed, size, power use, and reliability.
- Integrated circuits place many connected components on a chip.
- A microprocessor brings the processor onto a single chip.
- Data width, clock speed, and addressable memory are useful measurements when comparing processors.

---

*Notes written in my own words while studying Chapter 18 of Charles Petzold's Code: The Hidden Language of Computer Hardware and Software.*
