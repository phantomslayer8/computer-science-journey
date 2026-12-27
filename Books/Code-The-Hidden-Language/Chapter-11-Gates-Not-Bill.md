# Chapter 11 — Gates (Not Bill)

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Gates (Not Bill)

---

## 1. From Boolean Expressions to Circuits

In the previous chapter, Boolean algebra described logical conditions using operations such as AND, OR, and NOT. This chapter shows how those operations can be built with electrical circuits.

A circuit made from switches and a lightbulb can represent a Boolean expression:

- A switch represents an input.
- The arrangement of switches determines how the inputs are combined.
- A lightbulb represents the output.

The important idea is that a logical expression can be translated into a working electrical arrangement.

## 2. Claude Shannon and Switching Circuits

In 1938, **Claude Elwood Shannon** published his master's thesis, *A Symbolic Analysis of Relay and Switching Circuits*.

Before Shannon's work, people knew that switches in series and parallel behaved in ways that resembled AND and OR. Shannon showed clearly how Boolean algebra could be used to design and simplify electrical switching circuits.

This connected mathematical logic with electrical engineering. If a Boolean expression describing a circuit can be simplified, the circuit itself can often be simplified too.

## 3. The Four-Switch Control Panel

The chapter returns to the cat-selection example from Chapter 10. Instead of using many separate switches for every condition, the control panel can describe a cat with four bits:

| Input | Meaning |
|---|---|
| (F) | Female (1) or male (0) |
| (N) | Neutered (1) or unneutered (0) |
| (B) | Black is selected |
| (T) | Tan is selected |

The two color switches represent four possible colors:

| (B) | (T) | Color |
|:---:|:---:|---|
| 0 | 0 | White |
| 1 | 0 | Black |
| 0 | 1 | Tan |
| 1 | 1 | Other |

This is an example of using two bits to represent four different choices.

The switches are the **input device**: they provide information that controls the circuit. The lightbulb is the **output device**: it indicates whether the selected cat satisfies the requirements.

## 4. Relays: Electrically Controlled Switches

A relay is a switch controlled by electricity rather than by a person's hand.

A basic relay contains:

- A coil of wire wrapped around an iron core.
- A flexible metal contact.
- One or more electrical contacts.

When current flows through the coil, the iron core becomes an electromagnet. It attracts the flexible metal contact and changes which circuit connections are made. When the current stops, the contact returns to its normal position.

The relay is said to be **triggered** when its electromagnet pulls the contact.

### Relay input and output

A relay can be understood as a device with an input and an output:

1. An electrical signal enters the relay.
2. The signal energizes the electromagnet.
3. The contact moves.
4. The relay changes the voltage available at its output.

The output of one relay can be connected to the input of another. This is the key to building circuits that operate automatically.

### Double-throw relays

A double-throw relay has two possible output contacts. When one contact is connected, the other is disconnected.

This gives two opposite output states:

- One output can have a voltage while the other does not.
- When the relay changes state, the outputs reverse.

This arrangement is useful for creating an inverter.

## 5. The AND Gate

Two relays can be connected in series so that the output receives a voltage only when both relays are triggered.

This is the behavior of an **AND gate**.

The output is 1 only when both inputs are 1.

| A | B | A AND B |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

[
A land B
]

An AND gate can have more than two inputs. For a three-input AND gate, the output is 1 only when all three inputs are 1.

## 6. The OR Gate

Two relays can also be connected in parallel. Their outputs are connected so that either relay can provide a voltage to the output.

This is the behavior of an **OR gate**.

The output is 1 when at least one input is 1. It is 0 only when both inputs are 0.

| A | B | A OR B |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

[
A lor B
]

An OR gate can also have more than two inputs. Its output is 1 if any input is 1.

## 7. The Inverter (NOT)

A relay can use its other contact so that the output is on when the input is off, and off when the input is on.

This is an **inverter**, which performs the NOT operation.

| A | NOT A |
|:---:|:---:|
| 0 | 1 |
| 1 | 0 |

[
lnot A
]

The inverter is not one of the two-or-more-input logic gates described in the chapter, but it is an important circuit component.

## 8. A 2-Line-to-4-Line Decoder

The cat-selection example uses two color bits to represent four colors. A circuit must turn those two input bits into four separate output signals.

The chapter builds this using AND gates and inverters. The result is called a **2-Line-to-4-Line Decoder**.

- It has two input bits.
- Those bits can represent four combinations.
- It produces four output signals.
- Only one output is 1 for any given input combination.

| Input 1 | Input 2 | Active output |
|:---:|:---:|---|
| 0 | 0 | White |
| 1 | 0 | Black |
| 0 | 1 | Tan |
| 1 | 1 | Other |

The same principle can be extended to a 3-Line-to-8-Line Decoder or a 4-Line-to-16-Line Decoder.

This demonstrates how simple logic operations can be combined into a larger circuit with a useful purpose.

## 9. The NOR Gate

The chapter next uses the opposite relay contacts to create a circuit whose output is the reverse of OR.

A **NOR gate** means NOT OR. Its output is 1 only when both inputs are 0.

| A | B | A NOR B |
|:---:|:---:|:---:|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

[
lnot(A lor B)
]

The small circle at the output of the NOR symbol indicates inversion.

## 10. The NAND Gate

A **NAND gate** means NOT AND. Its output is the opposite of an AND gate: it is 0 only when both inputs are 1.

| A | B | A NAND B |
|:---:|:---:|:---:|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

[
lnot(A land B)
]

Like NOR, the NAND symbol is the corresponding basic gate symbol with a small circle at its output.

## 11. Comparing the Four Basic Gates

The four two-input gates can be compared by their truth tables:

| A | B | AND | OR | NAND | NOR |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 |

NAND is the inverse of AND, and NOR is the inverse of OR.

## 12. The Buffer

A regular relay can also be used as a **buffer**.

A buffer does not reverse or otherwise change the logical value:

| Input | Output |
|:---:|:---:|
| 0 | 0 |
| 1 | 1 |

Its output is the same as its input.

Even though it does not change the value, a buffer is useful when a signal is weak or when a small delay is needed. The relay takes a little time to switch, so it can delay the signal.

## 13. De Morgan's Laws

The chapter shows that some gate arrangements are equivalent even though they look different.

- An AND gate with both inputs inverted behaves like a NOR gate.
- An OR gate with both inputs inverted behaves like a NAND gate.

These relationships are electrical examples of **De Morgan's Laws**, named after mathematician Augustus De Morgan.

The laws can be written:

[
lnot(A land B)=lnot A lor lnot B
]

[
lnot(A lor B)=lnot A land lnot B
]

They are useful for transforming and simplifying Boolean expressions and the circuits built from them.

## 14. Connecting Gates into Larger Circuits

The chapter establishes a few important rules for connecting logic components:

- The output of a gate or inverter can be used as the input to one or more other gates.
- The outputs of two or more gates are not connected directly to one another.
- Complex circuits can be built by combining simpler gates.
- A Boolean expression can guide the arrangement of those gates.

The chapter begins with relays and gradually replaces their detailed electrical drawings with standard logic-gate symbols. From this point onward, the book can use gates as building blocks for more complex circuits.

The next chapter uses these building blocks to construct a binary adding machine.

---

## Key Takeaways

- Boolean expressions can be translated into electrical circuits.
- Claude Shannon showed how Boolean algebra could be applied to relay and switching circuits.
- A relay is an electrically controlled switch that can control another circuit.
- A double-throw relay provides two opposite output states.
- AND produces 1 only when all inputs are 1.
- OR produces 1 when at least one input is 1.
- An inverter (NOT) reverses 0 and 1.
- NOR is the inverse of OR.
- NAND is the inverse of AND.
- A buffer passes its input value through unchanged.
- A decoder turns a small number of input bits into one active output among several choices.
- De Morgan's Laws show how combinations of inverted inputs can be represented by other gates.
- Logic gates can be connected to build larger circuits.

## Chapter 11 in One Picture

```text
                 BOOLEAN EXPRESSIONS
                         |
                 ELECTRICAL RELAYS
                         |
                  LOGIC COMPONENTS
                         |
       +-----------------+-----------------+
       |                 |                 |
      AND               OR              INVERTER
       |                 |                 |
   Both inputs       Either input       Reverses
      are 1             is 1              0 and 1
       |                 |                 |
       +-----------------+-----------------+
                         |
                 INVERTED GATES
                         |
                  +------+------+
                  |             |
                 NAND          NOR
                  |             |
              NOT AND         NOT OR
                         |
                  OTHER BUILDING
                     BLOCKS
                         |
                 BUFFER / DECODER
                         |
                 LARGER CIRCUITS
                         |
               BINARY ADDING MACHINE
                  (NEXT CHAPTER)
```

*Notes written from my reading of Chapter Eleven, “Gates (Not Bill),” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
