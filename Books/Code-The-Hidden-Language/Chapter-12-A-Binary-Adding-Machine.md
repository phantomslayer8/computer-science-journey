# Chapter 12 — A Binary Adding Machine

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** A Binary Adding Machine

---

## 1. Why Build an Adding Machine?

Addition is one of the most basic operations a computer performs. If we can build a circuit that adds numbers, we have an important foundation for more complicated operations.

This chapter builds a binary adding machine using components introduced earlier:

- Switches for entering binary digits.
- Lightbulbs for displaying the result.
- Wires and a battery.
- Relays arranged into logic gates.

The machine is designed on paper rather than physically assembled. Its operation is similar in principle to the arithmetic circuits inside computers.

## 2. Binary Addition

Binary addition follows a simple set of rules:

| A | B | Result |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 10 |

The last row is important: (1+1=10_2). The sum bit is 0, and a carry bit of 1 moves to the next column.

Each addition of two binary digits can therefore produce two bits:

- **Sum bit:** the digit written in the current column.
- **Carry bit:** the digit passed to the next column.

For example:

```text
    1  (carry)
    01100101
  + 10110110
  ----------
   100011011
```

The numbers are added one column at a time, starting at the rightmost bit, just as in decimal addition.

## 3. The Adding Machine's Control Panel

The chapter designs a machine that adds two 8-bit numbers.

- Each input number is entered using a row of eight switches.
- A switch that is off represents 0.
- A switch that is on represents 1.
- Nine lightbulbs display the result: an unlit bulb represents 0 and a lit bulb represents 1.

Why nine output bulbs? The largest 8-bit unsigned number is 255. Adding two such numbers can produce 510, which requires nine binary digits.

[
0 leq A,B leq 255
]

[
A+B leq 510
]

The circuit must calculate each column's sum and pass any carry to the next column.

## 4. The Carry Bit and the AND Gate

Look at the carry part of binary addition:

| A | B | Carry |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

This is exactly the truth table of an **AND gate**.

Therefore:

[
	ext{Carry}=Aland B
]

The AND gate produces the carry bit because a carry occurs only when both input bits are 1.

## 5. The Sum Bit and the XOR Gate

The sum bit has a different pattern:

| A | B | Sum |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

This output is 1 when exactly one input is 1. It is 0 when both inputs are the same.

The chapter builds this behavior by combining:

1. An OR gate.
2. A NAND gate.
3. An AND gate that combines their outputs.

This circuit is called an **Exclusive OR**, or **XOR**, gate.

[
	ext{Sum}=Aoplus B
]

| A | B | A XOR B |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The word *exclusive* is important: the output is 1 if A OR B is 1, but not both.

## 6. The Half Adder

Now we can combine the two operations needed to add a pair of binary digits:

- XOR calculates the sum bit.
- AND calculates the carry bit.

A circuit containing these two gates is called a **Half Adder**.

[
S=Aoplus B
]

[
C=Aland B
]

| A | B | Sum | Carry |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

A Half Adder can add two bits, but it cannot accept a carry from an earlier column. That limitation matters when adding numbers with more than one bit.

## 7. Why We Need a Full Adder

Consider adding two multi-bit numbers:

```text
    1111
  + 1111
  ------
   11110
```

The rightmost column adds two bits. But the next column must also include the carry from the previous column.

So, after the first column, each position may need to add three bits:

- Bit A from the first number.
- Bit B from the second number.
- Carry In from the previous column.

A Half Adder cannot handle all three inputs. We need a **Full Adder**.

## 8. The Full Adder

The chapter constructs a Full Adder from:

- Two Half Adders.
- One OR gate.

The first Half Adder adds A and B. Its sum is then added to the incoming carry by the second Half Adder. The two carry outputs are combined by an OR gate.

The Full Adder has three inputs and two outputs:

| Input / Output | Meaning |
|---|---|
| A In | Bit from the first number |
| B In | Bit from the second number |
| Carry In | Carry from the previous column |
| Sum Out | Result bit for this column |
| Carry Out | Carry passed to the next column |

Its complete truth table is:

| A | B | Carry In | Sum Out | Carry Out |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

The Full Adder can handle every possible combination of two input bits and an incoming carry.

## 9. Connecting Full Adders Together

To build an 8-bit adding machine, the chapter connects eight Full Adders in a row.

1. The first Full Adder receives the rightmost bits of both input numbers.
2. Its Carry In is connected to ground, representing 0, because there is no previous column.
3. Its Carry Out becomes the Carry In for the next Full Adder.
4. This continues across all eight bit positions.
5. The final Carry Out connects to the ninth output bulb.

This arrangement is called a **ripple-carry adder** because the carry moves from one stage to the next.

```text
 A0, B0       A1, B1       A2, B2                 A7, B7
    |            |            |                      |
    v            v            v                      v
+---------+  +---------+  +---------+            +---------+
| Full    |  | Full    |  | Full    |    ...     | Full    |
| Adder 0 |  | Adder 1 |  | Adder 2 |            | Adder 7 |
+---------+  +---------+  +---------+            +---------+
    |  |         |  |         |  |                    |  |
   S0  +-------> CI  +-------> CI  +---- ... --------> CI
          Carry Out    Carry Out                       Carry Out
                                                        |
                                                   Final carry
```

Each stage produces one sum bit. The final carry may become the ninth bit of the result.

## 10. Understanding Bit Positions

The chapter labels the bits of an 8-bit number from 0 to 7.

- (A_0), (B_0), and (S_0) are the least-significant bits (the rightmost bits).
- (A_7), (B_7), and (S_7) are the most-significant bits (the leftmost bits).

The subscripts correspond to powers of two:

[
2^7, 2^6, 2^5, 2^4, 2^3, 2^2, 2^1, 2^0
]

For example:

[
01101001_2
=64+32+8+1
=105_{10}
]

The rightmost bit has the smallest place value, and the leftmost bit has the largest place value in the 8-bit number.

## 11. Building Larger Adders

Once an 8-Bit Adder has been built, another one can be connected to it to handle a larger number.

For example, two 8-bit adders can be combined to add two 16-bit numbers. The Carry Out from the lower 8-bit adder is connected to the Carry In of the upper 8-bit adder.

This shows how a circuit made from small repeated components can be extended to work with larger values.

## 12. Ripple Carry and Faster Adders

A ripple-carry adder is straightforward, but its carry must pass through each Full Adder in sequence.

The next stage cannot finish its calculation until it receives the carry from the previous stage. As the number of bits increases, this can make the addition slower.

The chapter introduces a faster approach called **look-ahead carry**. It uses additional circuitry to reduce the delay caused by waiting for carries to ripple through every stage.

The important trade-off is that faster carry calculation requires more circuit complexity.

## 13. From Relays to Transistors

The adding machine in this chapter uses relays, but modern computers do not use relays for their logic circuits.

The chapter describes the progression:

- Early digital computers used relays.
- Later machines used vacuum tubes.
- Modern computers use transistors.

Transistors perform a switching role similar to relays, but they are much smaller, faster, quieter, cheaper, and use less power.

The chapter's example 8-bit adder requires 144 relays when built from the described components. A transistor-based version can perform the same logical work in a microscopic circuit.

This is the important connection: the underlying logic remains, even when the physical components change.

---

## Key Takeaways

- Binary addition produces a sum bit and may also produce a carry bit.
- An AND gate calculates the carry when adding two bits.
- An XOR gate calculates the sum when adding two bits without an incoming carry.
- A Half Adder combines XOR and AND to add two bits.
- A Full Adder adds two input bits and a Carry In.
- A Full Adder can be built from two Half Adders and an OR gate.
- Eight Full Adders can be connected to create an 8-bit adder.
- The carry from one bit position becomes the input carry for the next position.
- A chain of adders that passes carries from one stage to the next is called a ripple-carry adder.
- Look-ahead carry circuitry can make addition faster.
- The same logical operations can be implemented using relays or transistors.

## Chapter 12 in One Picture

```text
                 BINARY ADDITION
                        |
               SUM BIT + CARRY BIT
                        |
             +----------+----------+
             |                     |
            XOR                   AND
             |                     |
          SUM BIT               CARRY BIT
             |                     |
             +----------+----------+
                        |
                   HALF ADDER
                        |
              Add an incoming carry
                        |
                   FULL ADDER
                        |
              Connect 8 Full Adders
                        |
                8-BIT RIPPLE-CARRY
                     ADDER
                        |
                9-BIT RESULT
                        |
             LARGER ADDERS / COMPUTERS
                        |
                  TRANSISTORS
```

*Notes written from my reading of Chapter Twelve, “A Binary Adding Machine,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
