# Chapter 15 — Bytes and Hex

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Bytes and Hex

---

## 1. A Byte and Its Two Halves

A **byte** is a group of eight bits. Since each bit can be either 0 or 1, one byte can represent:

\[
2^8=256
\]

different patterns, from 00000000 through 11111111.

A byte can be split into two groups of four bits. Each group of four bits is called a **nibble**.

For example:

| Byte | First nibble | Second nibble |
|---|---|---|
| 10110110 | 1011 | 0110 |

A nibble can represent 16 different values because:

\[
2^4=16
\]

This is the reason hexadecimal works so naturally with binary.

## 2. What Is Hexadecimal?

**Hexadecimal** is a number system with base 16. The word comes from the idea of sixteen.

Decimal uses ten digits (0–9). Binary uses two digits (0 and 1). Hexadecimal needs sixteen symbols, so after 9 it uses the first six letters of the alphabet:

| Binary | Hexadecimal | Decimal |
|:---:|:---:|---:|
| 0000 | 0 | 0 |
| 0001 | 1 | 1 |
| 0010 | 2 | 2 |
| 0011 | 3 | 3 |
| 0100 | 4 | 4 |
| 0101 | 5 | 5 |
| 0110 | 6 | 6 |
| 0111 | 7 | 7 |
| 1000 | 8 | 8 |
| 1001 | 9 | 9 |
| 1010 | A | 10 |
| 1011 | B | 11 |
| 1100 | C | 12 |
| 1101 | D | 13 |
| 1110 | E | 14 |
| 1111 | F | 15 |

The letters A through F represent the decimal values 10 through 15.

### Why Hexadecimal Is Useful

One hexadecimal digit represents exactly four binary bits.

That means:

- One nibble = one hexadecimal digit.
- One byte (eight bits) = two hexadecimal digits.
- Two bytes (sixteen bits) = four hexadecimal digits.

For example:

\[
10110110_2 = B6_{16}
\]

Split the binary number into nibbles:

\[
1011\quad0110
\]

Then convert each nibble:

- 1011 = B
- 0110 = 6

So the byte is written as **B6** in hexadecimal.

This makes long binary values shorter and easier to read.

## 3. Writing Hexadecimal Numbers

The chapter uses a lowercase **h** after a number to indicate hexadecimal.

For example:

- 10110110 is a binary number.
- B6h is a hexadecimal number.
- 182 is a decimal number.

The suffix helps distinguish the number system when the digits alone could be ambiguous.

## 4. Place Values in Hexadecimal

Just as decimal positions represent powers of 10 and binary positions represent powers of 2, hexadecimal positions represent powers of 16.

From right to left, the place values are:

| Position | Power | Decimal value |
|---|---:|---:|
| 1st | \(16^0\) | 1 |
| 2nd | \(16^1\) | 16 |
| 3rd | \(16^2\) | 256 |
| 4th | \(16^3\) | 4,096 |
| 5th | \(16^4\) | 65,536 |

For example, consider **9A48Ch**:

\[
\begin{aligned}
9A48C_h ={}& 9\times16^4 + A\times16^3 \\
&+4\times16^2 + 8\times16^1 + C\times16^0
\end{aligned}
\]

Replace A with 10 and C with 12:

\[
\begin{aligned}
={}&9\times65,536 + 10\times4,096 \\
&+4\times256 + 8\times16 + 12
\end{aligned}
\]

\[
=589,824+40,960+1,024+128+12
\]

\[
=631,948
\]

Therefore:

\[
9A48C_h=631,948_{10}
\]

## 5. Converting Hexadecimal to Decimal

To convert a hexadecimal number to decimal:

1. Write the place value for each digit, starting at \(16^0\) on the right.
2. Convert A–F to their decimal values.
3. Multiply each digit by its place value.
4. Add the results.

### Example: 79ACh

| Hex digit | Decimal value | Place value | Product |
|---|---:|---:|---:|
| 7 | 7 | 4,096 | 28,672 |
| 9 | 9 | 256 | 2,304 |
| A | 10 | 16 | 160 |
| C | 12 | 1 | 12 |
| **Total** | | | **31,148** |

So:

\[
79AC_h=31,148_{10}
\]

## 6. Converting Decimal to Hexadecimal

The chapter explains conversion using division and remainders.

### Converting a Number That Fits in One Byte

A byte can represent values from 0 to 255.

To convert a decimal number in this range:

1. Divide the number by 16.
2. The quotient gives the first hexadecimal digit.
3. The remainder gives the second hexadecimal digit.
4. Convert any values from 10 to 15 into A to F.

Example: convert 182 to hexadecimal.

\[
182\div16=11\text{ remainder }6
\]

- 11 is B in hexadecimal.
- The remainder is 6.

Therefore:

\[
182_{10}=B6_h
\]

### Converting a Larger Number

For a number up to 65,535, the chapter uses repeated division by powers of 16.

Example: convert 31,148 to hexadecimal.

| Step | Division | Quotient | Remainder |
|---|---|---:|---:|
| 1 | 31,148 ÷ 4,096 | 7 | 2,476 |
| 2 | 2,476 ÷ 256 | 9 | 172 |
| 3 | 172 ÷ 16 | 10 | 12 |
| 4 | 12 ÷ 1 | 12 | 0 |

The digits are 7, 9, 10, and 12. In hexadecimal, 10 is A and 12 is C.

\[
31,148_{10}=79AC_h
\]

The book also shows another approach: first divide by 256 to separate a number into two bytes, then divide each byte by 16 to find its hexadecimal digits.

## 7. Adding Hexadecimal Numbers

Hexadecimal addition follows the same column-and-carry method used in decimal and binary addition. The difference is that each column uses base 16.

The digits run from 0 through F. After F, the next value is 10 in hexadecimal.

For example:

\[
F+1=10_h
\]

That means write 0 in the current column and carry 1 to the next column.

The chapter provides a hexadecimal addition table and demonstrates adding multi-digit hexadecimal numbers:

\[
\begin{array}{r}
4A3378E2 \\
+\ 877AB982 \\
\hline
D1AE3264
\end{array}
\]

The important idea is to use the normal addition and carry rules, but carry whenever a column reaches 16 rather than 10.

## 8. Hexadecimal and Signed Bytes

In Chapter 13, we learned that two's complement allows binary numbers to represent negative values.

For an 8-bit signed number, values with the first bit equal to 1 represent negative numbers. In hexadecimal, this means a two-digit value beginning with 8, 9, A, B, C, D, E, or F has its first binary bit set.

For example:

\[
99_h=10011001_2
\]

The same byte can have different interpretations depending on whether it is treated as unsigned or signed:

| Interpretation | Value |
|---|---:|
| Unsigned 8-bit value | 153 |
| Signed 8-bit two's-complement value | -103 |

The bit pattern itself has not changed. Only the way we interpret it has changed.

The chapter also points out that a byte written as 99h could be used to represent the decimal number 99 in another context. The book returns to this idea later.

---

## Key Takeaways

- A byte contains 8 bits and can represent 256 different patterns.
- A nibble is a group of 4 bits.
- Hexadecimal is a base-16 number system.
- Hexadecimal uses 0–9 and A–F.
- One hexadecimal digit represents exactly four binary bits.
- One byte can be written as two hexadecimal digits.
- Hexadecimal place values are powers of 16.
- To convert hexadecimal to decimal, multiply each digit by its place value and add.
- To convert decimal to hexadecimal, use division and remainders.
- Hexadecimal addition uses the usual carry method, with carries occurring at 16.
- A two-digit hexadecimal byte can represent either a signed or unsigned value, depending on how it is interpreted.

## Chapter 15 in One Picture

**Bits → Nibbles → Hexadecimal**

- 4 bits make 1 nibble.
- 2 nibbles make 1 byte.
- 1 nibble is written as 1 hexadecimal digit.
- 1 byte is written as 2 hexadecimal digits.

Hexadecimal gives us a compact way to write binary data without changing the underlying bits.

---

*Notes written from my reading of Chapter Fifteen, “Bytes and Hex,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
