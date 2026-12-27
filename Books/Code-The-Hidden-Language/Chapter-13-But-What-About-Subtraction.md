# Chapter 13 — But What About Subtraction?

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** But What About Subtraction?

---

## 1. Why Is Subtraction Different?

In the previous chapter, we built an adding machine using Full Adders. Addition moves from the rightmost column to the left, passing each carry to the next column. Subtraction is different because it can require borrowing from a column to the left.

This chapter introduces a solution: instead of building a completely separate subtraction process, we can transform subtraction into addition.

## 2. Complements: A Way to Avoid Borrowing

The chapter first explains the idea using decimal numbers. For a three-digit number, subtracting a number from 999 gives its **nines' complement**.

For example:

\[
999-176=823
\]

The **ten's complement** is the nines' complement plus one:

\[
823+1=824
\]

This method allows subtraction to be performed using addition and a fixed number of digits. The same general idea works with binary numbers.

## 3. Ones' Complement in Binary

For an 8-bit binary number, the largest unsigned value is:

\[
11111111_2=255_{10}
\]

The **ones' complement** is found by inverting every bit: 0 becomes 1, and 1 becomes 0.

For example:

\[
10110000 \rightarrow 01001111
\]

This is equivalent to subtracting the original number from 11111111. The ones' complement is also called the inverse or negation of the bit pattern.

## 4. Subtraction Using Ones' Complement

Consider:

\[
253-176
\]

In 8-bit binary:

\[
253=11111101,\quad 176=10110000
\]

**Step 1 — Find the ones' complement of the subtrahend.**

\[
10110000 \rightarrow 01001111
\]

**Step 2 — Add it to the minuend.**

\[
\begin{array}{r}
11111101\\
+\ 01001111\\
\hline
101001100
\end{array}
\]

**Step 3 — Add 1.**

\[
101001100+1=101001101
\]

**Step 4 — Remove the extra 2^8 carry value.**

The remaining result is:

\[
01001101_2=77_{10}
\]

So:

\[
253-176=77
\]

The subtraction has been converted into additions and bit inversion.

## 5. What If the Result Is Negative?

If the subtrahend is larger than the minuend, the result is negative. The complement method can also represent this situation.

This leads to a larger question: how can a computer represent negative numbers using only 0s and 1s, without a separate minus sign?

## 6. Representing Negative Numbers

One simple idea is to reserve an extra bit for the sign: 0 for positive and 1 for negative. However, the chapter introduces a more useful system that lets positive and negative numbers be handled using ordinary binary addition.

The key is to decide in advance how many bits are available. With a fixed number of bits, some patterns can represent negative values instead of larger positive values.

## 7. Two's Complement

The decimal system has ten's complement. The equivalent binary system is called **two's complement**.

For an 8-bit number, the patterns are interpreted as follows:

| 8-bit pattern | Decimal value |
|---|---:|
| 10000000 | -128 |
| 10000001 | -127 |
| 10000010 | -126 |
| 11111101 | -3 |
| 11111110 | -2 |
| 11111111 | -1 |
| 00000000 | 0 |
| 00000001 | 1 |
| 00000010 | 2 |
| 01111100 | 124 |
| 01111101 | 125 |
| 01111110 | 126 |
| 01111111 | 127 |

An 8-bit two's-complement number can represent values from:

\[
-128\text{ through }+127
\]

The most significant (leftmost) bit is called the **sign bit**. A 0 indicates a non-negative value, while a 1 indicates a negative value.

## 8. How to Calculate Two's Complement

To represent a negative number:

1. Write the positive number in binary using the required number of bits.
2. Invert every bit to get the ones' complement.
3. Add 1.

For example, represent -125 using 8 bits.

**Step 1 — Write positive 125.**

\[
125=01111101
\]

**Step 2 — Invert every bit.**

\[
01111101 \rightarrow 10000010
\]

**Step 3 — Add 1.**

\[
10000010+1=10000011
\]

So the 8-bit two's-complement representation of -125 is:

\[
10000011
\]

To convert a negative two's-complement value back to its positive magnitude, invert the bits and add 1 again.

## 9. Adding Positive and Negative Numbers

A major advantage of two's complement is that a computer can add positive and negative numbers using the same binary addition circuit.

For example:

\[
-127+124=-3
\]

In 8-bit two's complement:

\[
\begin{array}{r}
10000001\quad(-127)\\
+\ 01111100\quad(+124)\\
\hline
11111101\quad(-3)
\end{array}
\]

No separate subtraction operation is required. The same adder handles the calculation.

## 10. Overflow and Underflow

A fixed number of bits can represent only a limited range. If a calculation produces a value outside that range, the result cannot be represented correctly.

For signed 8-bit two's-complement numbers:

\[
-128\leq N\leq127
\]

For example, adding 125 to itself:

\[
01111101+01111101=11111010
\]

The mathematical result is 250, outside the signed 8-bit range. The resulting bit pattern looks negative when interpreted as two's complement, so this is an overflow.

A useful rule for signed addition:

- If the two input numbers have the same sign but the result has a different sign, signed overflow has occurred.
- If the input signs are different, adding them cannot produce signed overflow.

For unsigned addition, a carry beyond the available bits can indicate that the result is too large to fit.

## 11. Signed and Unsigned Binary Numbers

The same 8-bit pattern can mean different values depending on how it is interpreted.

| Binary pattern | Unsigned value | Signed two's-complement value |
|---|---:|---:|
| 00000001 | 1 | 1 |
| 01111111 | 127 | 127 |
| 10000000 | 128 | -128 |
| 10110110 | 182 | -74 |
| 11111111 | 255 | -1 |

An 8-bit pattern such as 10110110 does not tell us its own meaning:

- As an **unsigned** number, it is 182.
- As a **signed two's-complement** number, it is -74.

The bits are identical. Only the interpretation changes. Binary digits represent patterns, and the system using them determines what those patterns mean.

---

## Key Takeaways

- Subtraction can be transformed into addition by using complements.
- The nines' complement is found by subtracting a decimal number from a string of 9s.
- The ten's complement is the nines' complement plus 1.
- The ones' complement of a binary number is found by inverting every bit.
- Two's complement is calculated by inverting every bit and adding 1.
- An 8-bit two's-complement number ranges from -128 to +127.
- The leftmost bit acts as the sign bit in signed two's-complement representation.
- Two's complement allows positive and negative values to be added using the same adder.
- Overflow occurs when a signed result falls outside the representable range.
- A bit pattern can represent different values depending on whether it is interpreted as signed or unsigned.

## Chapter 13 in One Picture

\`\`\`text
                 SUBTRACTION
                      |
             AVOID BORROWING
                      |
                 COMPLEMENTS
                      |
          +-----------+-----------+
          |                       |
    DECIMAL SYSTEM           BINARY SYSTEM
          |                       |
   NINES' COMPLEMENT       ONES' COMPLEMENT
          |                       |
   TEN'S COMPLEMENT        INVERT ALL BITS
                                  |
                              ADD 1
                                  |
                            TWO'S COMPLEMENT
                                  |
                       REPRESENT POSITIVE AND
                          NEGATIVE NUMBERS
                                  |
                       SAME BINARY ADDER CAN
                       ADD POSITIVE AND NEGATIVE
                              NUMBERS
                                  |
                         SIGNED / UNSIGNED
                          + OVERFLOW
\`\`\`

*Notes written from my reading of Chapter Thirteen, “But What About Subtraction?,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
