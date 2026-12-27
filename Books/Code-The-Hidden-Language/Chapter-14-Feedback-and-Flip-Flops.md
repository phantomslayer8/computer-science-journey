# Chapter 14 — Feedback and Flip-Flops

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Feedback and Flip-Flops

---

## 1. Feedback: When an Output Becomes an Input

Until now, the circuits we've studied have generally changed their outputs in response to switches or other external inputs.

**Feedback** happens when a circuit's output is connected back to one of its inputs. This allows a circuit to influence its own future behavior.

The chapter begins with a relay circuit that repeatedly opens and closes its own electrical path. This produces a repeating signal.

## 2. Oscillators

An **oscillator** is a circuit that produces a signal that repeatedly changes between 0 and 1.

Unlike the earlier circuits that needed a person to operate a switch, an oscillator can keep running by itself.

An oscillator's output can be represented by a timing diagram:

- The horizontal axis represents time.
- The vertical level represents the output, either 0 or 1.
- The output repeatedly switches between these two levels.

An oscillator is also often called a **clock**, because its regular changes can coordinate other circuits.

### Period and Frequency

A **cycle** is one complete repetition of the signal: the output changes and then returns to its starting state.

The **period** is the time required for one complete cycle.

The **frequency** is the number of cycles per second.

\[
f=\frac{1}{T}
\]

Where:

- (f) = frequency in hertz (Hz)
- (T) = period in seconds

For example, if one cycle takes 0.05 seconds:

\[
f=\frac{1}{0.05}=20\text{ Hz}
\]

The oscillator completes 20 cycles per second.

## 3. A Circuit That Remembers: The R-S Flip-Flop

The chapter next connects two NOR gates so that each gate's output becomes an input to the other. Two switches control the circuit.

This feedback arrangement can have two stable states when both switches are open:

- The output can remain 1.
- The output can remain 0.

Closing the upper switch sets the output to 1. Opening that switch does not erase the state. Closing the lower switch resets the output to 0, and opening it leaves the output at 0.

The circuit remembers which switch was most recently activated.

This is called an **R-S flip-flop**, or **Reset-Set flip-flop**. It is a basic memory circuit.

### R-S Flip-Flop Inputs and Outputs

- **S (Set):** makes Q become 1.
- **R (Reset):** makes Q become 0.
- **Q:** the main output.
- **Q-bar:** the opposite of Q.

| S | R | Q | Q-bar | Meaning |
|---:|---:|---:|---:|---|
| 1 | 0 | 1 | 0 | Set |
| 0 | 1 | 0 | 1 | Reset |
| 0 | 0 | Holds previous state | Holds opposite state | Remember |
| 1 | 1 | 0 | 0 | Disallowed |

The final row is disallowed because Q and Q-bar are supposed to be opposites. When both inputs are 1, both outputs become 0, breaking that relationship.

A **truth table** (also called a function table or logic table) shows the output for each combination of inputs.

## 4. The D-Type Flip-Flop: Remembering One Bit

The R-S flip-flop can remember which input was last activated. The chapter now develops a circuit that remembers the value of a Data input at a particular time.

It uses two inputs:

- **Data (D):** the bit to be stored.
- **Hold That Bit:** controls when the circuit accepts the Data value.

When Hold That Bit is 1, the output Q follows the Data input. When Hold That Bit returns to 0, the output keeps the last value it received. Changes to Data no longer affect the stored value.

The circuit is built from the R-S flip-flop with additional AND gates. The Data signal is used as Set, and its inverted form is used as Reset.

This circuit is called a **level-triggered D-type flip-flop**. The D stands for Data.

In common diagrams, the Hold That Bit input is labeled **Clock** or **Clk**.

### Level-Triggered D-Type Function

| D | Clock | Q |
|---:|---:|---|
| 0 | 1 | 0 |
| 1 | 1 | 1 |
| X | 0 | Holds previous value |

Here, **X** means “don't care”: when Clock is 0, the Data input does not matter because the stored value remains unchanged.

A D-type latch is a **1-bit memory**. It latches onto one bit and keeps it available for later use.

## 5. An 8-Bit Latch

A single D-type latch stores one bit. To store a whole 8-bit value, the chapter combines eight latches into one package.

All eight Clock inputs are connected together.

- The eight Data inputs are labeled D0 through D7.
- The eight outputs are labeled Q0 through Q7.
- A shared Clock controls all eight latches.

When Clock is 1, the eight input bits are transferred to the outputs. When Clock returns to 0, the value remains stored until the next time the Clock is 1.

This package is called an **8-Bit Latch**.

## 6. Giving the Adding Machine a Memory

In Chapter 12, the adding machine displayed its result using lightbulbs. To add another number to that result, we had to write the result down and enter it again.

The 8-Bit Latch solves this problem.

The eight Sum outputs of the adder are connected both to the display lights and to the Data inputs of the latch. A Save switch controls the latch's Clock input.

When Save is activated, the result is stored. The stored value can then be used in another calculation without manually entering it again.

### The 2-Line-to-1-Line Selector

The revised adding machine also needs a way to choose where the adder's B input comes from:

- The second row of switches, or
- The stored value from the 8-Bit Latch.

A **2-Line-to-1-Line Selector** chooses between these two sources. It is built from AND gates and an OR gate.

| Select | Output |
|---:|---|
| 0 | A input |
| 1 | B input |

Eight 1-bit selectors are combined so that all eight bits are selected together.

The chapter points out a limitation: the Carry Out from an addition is ignored when the next number is added. A wider adder and latch could address this, but the chapter leaves that problem for a later chapter.

## 7. Clearing the Stored Value

The chapter then modifies the D-type flip-flop by adding a **Clear** input.

- Clear is normally 0.
- When Clear becomes 1, Q is forced to 0, regardless of the other inputs.

This is useful because the Data input may be connected to another circuit, such as an adder. We need a separate way to reset the stored value without depending on whatever is currently arriving at Data.

With this Clear feature, the adding machine can work like an accumulator:

1. Press Clear to set the stored value to zero.
2. Enter the first number and press Add.
3. Enter another number and press Add again.
4. The new number is added to the previous total.
5. Continue for as many numbers as needed.

The latch stores the running total between additions.

## 8. Level-Triggered vs. Edge-Triggered

The D-type flip-flop described earlier is **level-triggered**.

When its Clock input is 1, changes in Data can be reflected at the output. The output is controlled by the level of the Clock signal.

Some applications need a different behavior: the output should change only at the instant the Clock changes from 0 to 1.

This is called **edge-triggering**.

An **edge-triggered D-type flip-flop** captures the Data value only on the positive transition of the Clock:

\[
0\rightarrow1
\]

After that transition, changes in Data do not affect the output until the next positive transition.

### Building an Edge-Triggered D-Type Flip-Flop

The chapter constructs it using two stages of R-S flip-flops:

- The first stage receives an inverted Clock signal.
- The second stage receives the normal Clock signal.
- The two stages work together so that the Data value reaches the output only when Clock changes from 0 to 1.

The symbol for an edge-triggered input includes a small arrow or angle mark at the Clock input.

A **positive transition** is 0 to 1. A **negative transition** is 1 to 0.

## 9. A Flip-Flop as a Frequency Divider

The chapter connects an oscillator to the Clock input of an edge-triggered D-type flip-flop. It also connects the Q output back to the Data input.

Every time Clock changes from 0 to 1, Q changes to the opposite of its previous value.

As a result, Q completes one cycle for every two cycles of the oscillator. Its frequency is half the oscillator's frequency.

For example:

\[
20\text{ Hz}\div2=10\text{ Hz}
\]

This circuit is called a **frequency divider**.

Connecting the output of one frequency divider to another divides the frequency again.

## 10. Counting in Binary

The chapter connects several frequency-divider flip-flops together.

Each stage changes at half the frequency of the stage before it. Their outputs form a sequence of binary numbers:

| Binary | Decimal |
|---|---:|
| 0000 | 0 |
| 0001 | 1 |
| 0010 | 2 |
| 0011 | 3 |
| 0100 | 4 |
| 0101 | 5 |
| 0110 | 6 |
| 0111 | 7 |
| 1000 | 8 |
| 1001 | 9 |
| 1010 | 10 |
| 1011 | 11 |
| 1100 | 12 |
| 1101 | 13 |
| 1110 | 14 |
| 1111 | 15 |

At each positive Clock transition, the counter's value increases by 1. This is called **incrementing**.

The more flip-flops connected in the counter, the higher the count can go.

### The 8-Bit Ripple Counter

Eight flip-flops can be connected to make an **8-Bit Ripple Counter**.

The output of each flip-flop becomes the Clock input of the next one. The changes ripple through the stages one after another, which explains the name.

An 8-bit counter counts from:

\[
00000000\text{ through }11111111
\]

That is decimal 0 through 255. After 255, it returns to 0.

The chapter contrasts this with a **synchronous counter**, in which all outputs change at the same time.

## 11. Measuring an Oscillator's Frequency

A counter can be used to measure how many cycles an oscillator completes.

Connect the oscillator to the Clock input of the 8-Bit Counter. The counter records the cycles.

Because an 8-bit counter returns to zero after 256 counts, we can measure the time required for 256 oscillator cycles.

For example, if 256 cycles take 10 seconds:

\[
f=\frac{256}{10}=25.6\text{ Hz}
\]

This gives us a practical way to determine the frequency of an oscillator.

## 12. Preset and Clear

The chapter finishes by adding **Preset** and **Clear** inputs to an edge-triggered D-type flip-flop.

These inputs override the normal Clock and Data behavior:

- **Preset = 1:** Q becomes 1.
- **Clear = 1:** Q becomes 0.
- Normally, both are 0 and the flip-flop works as an ordinary edge-triggered D-type flip-flop.

Preset and Clear should not both be 1 at the same time, just as Set and Reset should not both be active in the R-S flip-flop discussed earlier.

---

## Key Takeaways

- Feedback occurs when a circuit's output is connected back to an input.
- An oscillator produces a repeating signal that changes between 0 and 1.
- Period is the time for one cycle; frequency is the number of cycles per second.
- An R-S flip-flop can remember whether it was last set or reset.
- A D-type latch stores one bit of data.
- Eight latches together can store an 8-bit value.
- A selector chooses which of two input sources reaches an output.
- A Clear input can force stored data to zero.
- A level-triggered latch responds while Clock is at its active level.
- An edge-triggered flip-flop captures data at a Clock transition.
- A flip-flop can divide a signal's frequency by two.
- Multiple flip-flops can form a binary counter.
- An 8-bit ripple counter counts from 0 to 255 and then repeats.
- A counter can help measure an oscillator's frequency.
- Preset and Clear can directly set or reset a flip-flop's output.

## Chapter 14 in One Picture

\`\`\`text
                     FEEDBACK
                         |
              +----------+----------+
              |                     |
          OSCILLATOR             FLIP-FLOP
              |                     |
       PERIOD / FREQUENCY      REMEMBERS 1 BIT
                                    |
                           D-TYPE LATCH / FLIP-FLOP
                                    |
                               8-BIT LATCH
                                    |
                         STORE AN ADDER'S RESULT
                                    |
                           EDGE-TRIGGERED CLOCK
                                    |
                         +----------+----------+
                         |                     |
                  FREQUENCY DIVIDER       BINARY COUNTER
                                               |
                                        8-BIT RIPPLE
                                           COUNTER
                                               |
                                      COUNT OSCILLATOR
                                           CYCLES
\`\`\`

*Notes written from my reading of Chapter Fourteen, “Feedback and Flip-Flops,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
