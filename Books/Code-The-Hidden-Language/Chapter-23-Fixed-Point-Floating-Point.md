# Chapter 23 — Fixed Point, Floating Point

## 1. Numbers in Computers

Computers store information as bits, so numbers must be represented using binary values.

- Whole numbers can be represented using binary digits.
- Two's complement allows signed integers, including negative values.
- Fractions and other real numbers need a different representation.

A computer has a limited number of bits, so it can represent only a limited set of values. It cannot store every possible real number exactly.

## 2. Rational and Irrational Numbers

- **Rational numbers** can be written as a ratio of two integers. Their decimal representation either ends or repeats.
- **Irrational numbers** cannot be written as a ratio of two integers. Their decimal representation continues without repeating.
- **Real numbers** include both rational and irrational numbers.
- **Imaginary numbers** involve square roots of negative numbers.
- **Complex numbers** combine real and imaginary parts.

Digital computers work with discrete values rather than a continuous range of numbers.

## 3. Binary-Coded Decimal (BCD)

BCD represents each decimal digit separately using four bits.

| Decimal digit | BCD |
|---:|:---:|
| 0 | 0000 |
| 1 | 0001 |
| 2 | 0010 |
| 3 | 0011 |
| 4 | 0100 |
| 5 | 0101 |
| 6 | 0110 |
| 7 | 0111 |
| 8 | 1000 |
| 9 | 1001 |

Two BCD digits can be stored in one byte. This is called **packed BCD**.

BCD is useful when decimal accuracy matters, such as in programs handling dollars and cents. A sign bit is also needed to indicate whether the value is positive or negative.

## 4. Fixed-Point Representation

In fixed-point format, the decimal point is understood to be in a fixed position.

For example, a program may always treat the last two decimal digits as cents. The position of the decimal point is not stored with the number; the program must already know where it belongs.

**Advantages**
- Useful when the required number of decimal places is known.
- Suitable for values such as money, where a fixed decimal scale is important.

**Limitations**
- The range is limited by the amount of storage reserved.
- It cannot easily handle values that vary from extremely small to extremely large.
- The program must keep track of the decimal-point position when doing arithmetic.

## 5. Scientific Notation

Scientific notation represents a number using a significand and a power of ten.

For example:

- 490,000,000,000 = 4.9 × 10^11
- 0.00000000026 = 2.6 × 10^-10

The **significand** contains the meaningful digits, while the **exponent** tells us how far the decimal point has moved.

In normalized decimal scientific notation, the significand is at least 1 and less than 10.

The sign of the exponent describes the size of the number; it does not tell us whether the number itself is positive or negative.

## 6. Floating-Point Representation

Floating-point format is based on scientific notation, but it uses binary numbers.

Digits to the right of a binary point represent negative powers of two.

For example:

101.1101 (binary) = 5.8125 (decimal)

A normalized binary significand is at least 1 and less than 2. This means a normalized binary number always has a leading 1 before the binary point.

## 7. IEEE 754 Floating-Point Format

The chapter introduces the IEEE 754 standard for binary floating-point arithmetic.

It describes two common formats:

| Format | Total size | Sign | Exponent | Stored fraction |
|---|---:|---:|---:|---:|
| Single precision | 32 bits (4 bytes) | 1 bit | 8 bits | 23 bits |
| Double precision | 64 bits (8 bytes) | 1 bit | 11 bits | 52 bits |

The leading 1 of a normalized binary significand is not stored explicitly. This is why single precision has 24 bits of significand precision even though only 23 fraction bits are stored.

The exponent uses a **bias**:
- Single precision bias: 127
- Double precision bias: 1023

Special exponent and fraction patterns represent values such as zero, infinity, and NaN (not a number). The single-precision format also has representations for very small, non-normalized values.

## 8. Precision and Rounding

Floating-point numbers have limited precision.

Single precision provides about 7 decimal digits of precision, while double precision provides about 16.

As a result:
- Two different decimal values can be represented by the same floating-point value.
- Some calculations produce results that are very close to, but not exactly, the expected decimal answer.
- Fixed-point or decimal-based representations are often more suitable when exact decimal amounts are required, such as dollars and cents.

Double precision provides a wider range and more precision than single precision, but it is still limited.

## 9. Floating-Point Arithmetic

Floating-point operations use the significands and exponents together.

- **Addition and subtraction:** the exponents must be aligned so the significands can be combined.
- **Multiplication:** multiply the significands and add the exponents.
- **Division:** divide the significands and subtract the exponents.
- **Normalization:** adjust the significand and exponent so the result follows the normalized format.

When exponents are very different, the smaller value may have little or no effect on the stored result.

More advanced functions, such as roots, logarithms, and trigonometric functions, can be calculated using the basic arithmetic operations.

## 10. Floating-Point Hardware

Floating-point arithmetic can be implemented in software or dedicated hardware.

- The IBM 704, released in 1954, offered floating-point hardware.
- Intel's 8087, released in 1980, was a math coprocessor designed to work with the 8086 and 8088.
- Later Intel processors had related coprocessors, such as the 287 and 387.
- The Intel 486DX integrated the floating-point unit into the CPU.
- Other processor families also integrated floating-point hardware.

A floating-point unit (FPU) performs floating-point operations in hardware, making them faster than equivalent software routines. Software support was still important for systems without a coprocessor.

---

## Key Takeaways

- Computers need special representations for fractional numbers because memory stores finite binary values.
- BCD represents decimal digits directly and is useful for decimal-oriented applications.
- Fixed-point format keeps the decimal point in a known position.
- Floating-point format uses a significand and exponent to represent a wide range of values.
- IEEE 754 defines common 32-bit and 64-bit binary floating-point formats.
- Floating-point values have limited precision, so rounding differences can occur.
- Floating-point calculations can be performed by software or by dedicated hardware such as an FPU.
