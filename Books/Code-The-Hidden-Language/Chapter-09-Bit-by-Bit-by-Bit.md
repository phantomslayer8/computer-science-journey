# Chapter 09 — Bit by Bit by Bit

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Bit by Bit by Bit

---

## 1. A Bit Can Communicate a Choice

Some messages need only a simple answer: yes or no, on or off, present or absent.

A single binary digit can represent these two alternatives:

| Bit | Meaning in this example |
|:---:|---|
| `0` | No |
| `1` | Yes |

The meaning is assigned by the people using the code. A `1` does not naturally mean “yes,” and a `0` does not naturally mean “no”; the agreement gives them meaning.

A **bit** is one binary digit. It is the smallest unit of information in this way of representing choices.

## 2. Combining Bits Creates More Possibilities

One bit represents two possible states. Add another bit and the number of possible combinations becomes four.

For example, imagine two lanterns used to signal whether an invasion is happening and where it is coming from:

| Two bits | Meaning |
|:---:|---|
| `00` | No invasion |
| `01` | Invasion by land |
| `10` | Invasion by land |
| `11` | Invasion by sea |

The two land cases deliberately use different patterns. This is **redundancy**: not every possible bit pattern is assigned a different message. Having an extra pattern for the same meaning can help when the signal is difficult to observe.

The chapter uses this example to introduce **noise**. In communication, noise is anything that interferes with a message, such as distance, darkness, or static on a telephone line. Redundancy can make communication more reliable when noise is present.

## 3. Information Depends on the Code

Bits do not carry a fixed meaning by themselves. The receiver must know the code and the context.

Consider two reviewers, each giving a movie either a thumbs-up or a thumbs-down:

| Bits | Siskel | Ebert |
|:---:|---|---|
| `00` | Disliked | Disliked |
| `01` | Disliked | Liked |
| `10` | Liked | Disliked |
| `11` | Liked | Liked |

The first bit represents Siskel's opinion, and the second represents Ebert's. If the order or meaning of the bits is unknown, the message becomes ambiguous.

The assignment could be reversed and still work. What matters is that everyone using the code agrees on its rules.

## 4. How Many Possibilities Can Bits Represent?

Each bit has two possible values: `0` or `1`. Every time we add one more bit, the number of possible combinations doubles.

| Number of bits | Number of combinations |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |
| 6 | 64 |
| 7 | 128 |
| 8 | 256 |
| 9 | 512 |
| 10 | 1,024 |

The general rule is:

\[
\text{Number of combinations} = 2^n
\]

Here, \(n\) is the number of bits.

For example, with 3 bits:

\[
2^3 = 8
\]

The possible values are `000` through `111`, which represent the numbers 0 through 7.

**Important:** An n-bit code has exactly \(2^n\) possible patterns. A code may leave some patterns unused when there are fewer meanings to represent.

## 5. Finding How Many Bits Are Needed

Sometimes we know how many different possibilities must be represented and need to work out how many bits are required.

For example, 3 bits provide only 8 combinations, which is not enough for 200 possibilities. Four? No: 4 bits provide 16. Continuing the pattern, 7 bits provide 128, while 8 bits provide 256. Therefore, 8 bits are enough for 200 possibilities.

The chapter introduces the **base-two logarithm**, which reverses exponentiation:

\[
2^7 = 128
\]

is equivalent to:

\[
\log_2(128) = 7
\]

When the number of possibilities is not an exact power of two, choose the next whole number of bits that provides enough combinations.

\[
\text{Bits needed} = \lceil \log_2(N) \rceil
\]

where \(N\) is the number of possibilities and the ceiling means rounding up to the next whole number.

## 6. Bits in 35-mm Film: DX Encoding

Bits are not always hidden inside computers. The chapter shows how they can be visible on a 35-mm film canister.

This system is called **DX encoding**. A pattern of 12 small squares represents 12 bits:

- A silver square represents `1`.
- A black square represents `0`.
- Squares 1 and 7 are always silver.

Some of these bits encode the film's **ASA speed**, which indicates how sensitive the film is to light. The camera reads the pattern through electrical contacts: the metal areas conduct electricity, while the painted areas insulate.

The chapter explains that:
- Squares 2–6 encode the film speed.
- Squares 8–10 encode the number of exposures.
- Squares 11–12 describe the film's exposure latitude.

This is a practical example of a physical object storing information as a pattern of binary states.

## 7. The Universal Product Code (UPC)

A familiar example of binary information is the barcode printed on packaged products.

A UPC barcode is not simply a collection of decorative lines. Its bars and spaces represent a sequence of bits:

- A black bar represents `1`.
- A white space represents `0`.
- Different widths represent runs of one, two, three, or four bits.

The standard UPC-A structure described in the chapter contains 95 bits:

| Part | Bit length | Purpose |
|---|---:|---|
| Left guard pattern | 3 | Helps the scanner orient itself |
| Six left-side digits | 42 | Encodes six decimal digits |
| Center guard pattern | 5 | Separates the two halves and helps validate the scan |
| Six right-side digits | 42 | Encodes six decimal digits |
| Right guard pattern | 3 | Marks the end and supports scanning in either direction |
| **Total** | **95** | **12 encoded digits plus structure** |

Each digit is represented by a 7-bit pattern. The guard patterns help the scanner identify the structure and determine the width of a single bit.

### Error detection with parity

The digit patterns on the left side use an odd number of `1` bits, called **odd parity**. The right-side patterns use an even number of `1` bits, called **even parity**.

Parity provides a simple consistency check. If a scanned pattern does not have the expected parity, the scanner can recognize that something may have gone wrong.

The center guard pattern is also fixed. These checks help detect badly printed, incorrectly read, or altered codes.

### What the digits represent

The example UPC in the chapter decodes to:

`0 51000 01251 7`

Its parts are:

- `0` — number-system character for a regular UPC in this example.
- `51000` — manufacturer code.
- `01251` — product code used together with the manufacturer code.
- `7` — modulo check character.

The UPC does **not** contain the product's price. The checkout system retrieves the price from the store's computer.

### The check character

The final digit is calculated from the first eleven digits. In the chapter's example, the weighted sum is:

\[
3 \times (0+1+0+0+2+1) + (5+0+0+1+5) = 23
\]

The next multiple of ten is 30:

\[
30 - 23 = 7
\]

So the check character is `7`. The scanner's system can calculate the value again and compare it with the encoded check character. If they do not match, the UPC can be rejected as invalid.

The UPC can also be read in reverse. Its reverse-reading digit patterns differ from the forward-reading patterns, allowing the scanner to distinguish the direction.

## 8. Morse Code and Braille as Bits

Earlier in the book, Morse code was introduced using dots, dashes, and pauses. In this chapter, Petzold shows how it can also be described using bits.

For a simplified explanation:
- A dot is represented by one `1`.
- A dash is represented by two consecutive `1` bits.
- Pauses are represented by `0` bits.

The timing and pauses separate letters and words. This shows that a communication system that looks different from binary can still be represented using zeros and ones.

Braille can also be represented directly as bits. Each Braille character uses a cell of six positions. A raised dot is `1`, and a flat position is `0`.

For example, the four letters in **CODE** are represented in the chapter as:

`100100 101010 100110 100010`

The leftmost bit corresponds to position 1 in the Braille cell, and the rightmost bit corresponds to position 6.

## 9. Bits Represent Numbers, Information, and Logic

Bits can represent many kinds of information: choices, ratings, film speeds, product identifiers, letters, and more.

The central idea is that information can be represented by assigning a distinct pattern to each possibility. First determine how many possibilities there are; then determine how many bits are needed to represent them.

At the most fundamental level, bits are numbers. They can also represent the two outcomes used in logic:

| Logical value | Bit |
|---|:---:|
| False | `0` |
| True | `1` |

This connection between binary values and true-or-false statements leads into the next chapter, **Logic and Switches**.

---

## Key Takeaways

- A **bit** is one binary digit: either `0` or `1`.
- One bit represents two possible states; multiple bits represent more combinations.
- The number of combinations for \(n\) bits is \(2^n\).
- Every additional bit doubles the number of available combinations.
- Redundancy can help communication remain understandable when noise interferes.
- A bit's meaning depends on the agreed code and context.
- DX encoding stores film information using physical patterns of conductive and insulated squares.
- UPC barcodes encode digits as bits and use guard patterns, parity, and a check character to help detect errors.
- Morse code and Braille can both be represented as sequences of bits.
- Bits can represent numbers, messages, and logical values such as true and false.

## Chapter 09 in One Picture

```text
                       INFORMATION
                            |
                  A choice among possibilities
                            |
                           BITS
                       0         1
                            |
                 Combine multiple bits
                            |
                    2^n combinations
                            |
          +-----------------+-----------------+
          |                 |                 |
       DX FILM             UPC          MORSE / BRAILLE
      Film data        Product digits      Characters
          |                 |                 |
          +-----------------+-----------------+
                            |
                 Codes need agreed meanings
                  and checks against errors
                            |
                    LOGIC: TRUE / FALSE
                         1 / 0
```

*Notes written from my reading of Chapter Nine, “Bit by Bit by Bit,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
