# Chapter 16 — An Assemblage of Memory

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** An Assemblage of Memory

---

## 1. From Latches to Memory

A **latch** can store one bit: either `0` or `1`.

By combining multiple latches, we can store more bits. But a memory system also needs a way to select which storage location should receive new data and which stored value should be read.

Two components make this possible:

- **Decoder:** uses the address inputs to select the storage location that will receive data during a write.
- **Selector (multiplexer):** uses the address inputs to choose which stored value appears at the output during a read.

The same address identifies the location for both operations.

## 2. Random Access Memory (RAM)

A collection of storage elements arranged so that values can be written and read by address is called **read/write memory**, commonly known as **random access memory (RAM)**.

It is called random access because a location can be selected directly by supplying its address. We do not have to read every earlier location first.

The chapter builds a small example using eight 1-bit latches. Three address bits are enough to select any one of the eight locations.

## 3. Understanding a RAM Array

A RAM array is commonly described by two numbers:

`number of values × bits per value`

For example, an **8 × 1 RAM array** stores eight values, with one bit in each value.

[
8 \times 1 = 8\text{ bits}
]

Two 8 × 1 arrays can share the same address and write signals. Together, they form an **8 × 2 RAM array**: eight values, each two bits wide.

[
8 \times 2 = 16\text{ bits}
]

So memory capacity can be increased by adding more addressable values, by increasing the width of each value, or by doing both.

## 4. Address Inputs

Each address input is a bit. Every additional address bit doubles the number of locations that can be selected.

| Address inputs | Possible locations |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 10 | 1,024 |

The relationship is:

[
\text{Number of locations}=2^n
]

Here, `n` is the number of address inputs.

For example:

[
2^3=8
\qquad
2^{10}=1,024
]

## 5. Building a Larger RAM Array

The chapter scales the same design up to a **1024 × 8 RAM array**.

- It contains 1,024 addressable values.
- Each value is 8 bits wide (one byte).
- It needs 10 address inputs because (2^{10}=1,024).
- It has eight data inputs and eight data outputs.

Its total capacity is:

[
1,024 \times 8=8,192\text{ bits}
]

Since eight bits make one byte:

[
8,192\div8=1,024\text{ bytes}
]

This is the basic idea behind organizing memory into many addressable byte-sized locations.

## 6. Kilobytes and Powers of Two

The chapter explains why memory sizes are often described using powers of two.

[
1,024=2^{10}
]

The book uses **kilobyte** for 1,024 bytes. In modern binary-unit terminology, 1,024 bytes is **1 kibibyte (1 KiB)**, while **1 kilobyte (1 kB)** in the decimal system is 1,000 bytes. It is useful to recognize both conventions when reading technical material.

---

## Key Takeaways

- A latch stores one bit.
- A decoder selects a location for writing.
- A selector chooses a stored value for reading.
- RAM lets us access a chosen location directly through its address.
- An `N × M` RAM array stores `N` values, each `M` bits wide.
- The number of addressable locations is (2^n), where `n` is the number of address inputs.
- Every additional address bit doubles the number of locations.
- Total capacity in bits is: number of locations × bits per value.
- A 1024 × 8 array stores 1,024 bytes.

## Essential Formulas

[
\boxed{\text{Number of locations}=2^n}
]

[
\boxed{\text{Total bits}=\text{Locations}\times\text{Bits per value}}
]

## Final Understanding

Memory can be built by combining small storage elements and adding circuits that select where data is written and what data is read. Addresses make each location individually accessible. As address width grows, the number of available locations grows by powers of two.

---

*Notes written in my own words from Chapter Sixteen, “An Assemblage of Memory,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
