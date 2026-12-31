# Chapter 20: ASCII and a Cast of Characters

## 1. Representing Text with Bits

Computers store information as bits, so text needs a system that maps each character to a numeric code.

- A text string is a sequence of character codes stored in order.
- Character encoding is separate from how text looks on screen or paper. Fonts and formatting are handled separately.
- An encoding must define letters, numbers, punctuation, spaces, and control characters.

Earlier systems had limitations:
- **Morse code** uses sequences of different lengths and does not distinguish uppercase from lowercase.
- **Braille** uses fixed-size patterns, with extra codes to switch between character groups.
- **Baudot code** uses 5 bits, giving 32 possible codes. Shift codes switch between letters and figures, while CR and LF control line movement.

## 2. ASCII

**ASCII** means *American Standard Code for Information Interchange*. It was standardized in 1967.

- ASCII is a 7-bit character code.
- Seven bits provide \(2^7 = 128\) possible codes, from 00h to 7Fh.
- The 128 codes include 95 graphic characters and 33 control characters.
- ASCII is commonly stored in an 8-bit byte, with the extra bit not part of the original 7-bit code.

The graphic characters include:
- Space and punctuation.
- The ten digits 0–9.
- Uppercase letters A–Z.
- Lowercase letters a–z.

For example, the text **Hello, you!** is represented by these hexadecimal ASCII codes:

48 65 6C 6C 6F 2C 20 79 6F 75 21

A digit inside a text string is stored using the ASCII code for that digit. It is not stored as the numeric value itself.

### Uppercase and lowercase

In ASCII, an uppercase letter and its lowercase equivalent differ by 20h. This regularity makes some character conversions straightforward.

The chapter also demonstrates using a bitwise AND operation with DFh to clear the bit that distinguishes lowercase letters from uppercase letters.

## 3. ASCII Control Characters

ASCII also defines codes that do not represent visible symbols. They control devices or affect how a text stream is handled.

Important examples:

| Code | Name | Purpose |
|---|---|---|
| 00h | NUL | Null character |
| 07h | BEL | Bell |
| 08h | BS | Backspace |
| 09h | HT | Horizontal tab |
| 0Ah | LF | Line feed |
| 0Ch | FF | Form feed |
| 0Dh | CR | Carriage return |
| 1Bh | ESC | Escape |
| 7Fh | DEL | Delete |

- **Tab** moves output to a later column position, helping align text.
- **Form Feed** can tell a printer to eject a page.
- **Carriage Return** moves to the beginning of a line.
- **Line Feed** moves down to the next line.
- A new line commonly uses both CR and LF, although systems differ in how they represent line endings.

## 4. EBCDIC

IBM developed another character encoding called **EBCDIC** (*Extended Binary Coded Decimal Interchange Code*).

- EBCDIC uses 8 bits, allowing 256 possible codes.
- It developed from earlier IBM punch-card character systems.
- Its layout is different from ASCII, and the arrangement of letters is less regular.
- In the punch-card scheme described in the chapter, character codes relate to digit punches and zone punches.
- The high-order and low-order nibbles of an EBCDIC code represent different parts of that punch-card-derived encoding.

ASCII and EBCDIC are not interchangeable: the same byte value can represent different characters in the two systems.

## 5. Text and Storage Size

Because ASCII commonly uses one byte per character, the number of characters gives a rough estimate of the storage needed for plain ASCII text.

- 1,000 characters require roughly 1,000 bytes.
- A page of text may take a few kilobytes.
- A book can take around a megabyte as plain text, depending on its length and formatting assumptions.

This is only an estimate for text. Images, layout information, and other data require additional storage.

## 6. ASCII's Limitations

ASCII was designed mainly around English. Its original 128 codes cannot represent all the characters used in the world's writing systems.

Examples missing from basic ASCII include:
- Many accented letters.
- Currency symbols such as the British pound sign.
- Greek, Arabic, Hebrew, Cyrillic, and many other scripts.
- The large character sets used for Chinese, Japanese, and Korean writing.

The standard allowed some symbols to be redefined for national use, but this only works when systems agree on the interpretation.

## 7. Extended ASCII and Double-Byte Encodings

Since computers commonly store characters in 8-bit bytes, different systems created extended character sets.

- These generally kept the original ASCII range and used additional byte values for more characters.
- Latin Alphabet No. 1 is one example, adding characters such as accented letters and other symbols.
- Different extensions were not always compatible, so the same byte could mean different things in different systems.
- Some East Asian encodings use a mixture of one-byte and two-byte character codes. This supports more characters but makes text processing more complicated.

## 8. Unicode

Unicode was developed to provide a common character encoding standard for many of the world's writing systems.

As described in this chapter:
- Unicode uses a 16-bit character code.
- A 16-bit code provides \(2^{16} = 65,536\) possible values.
- The first 128 Unicode codes match ASCII.
- Unicode also includes the Latin Alphabet No. 1 characters in the corresponding range.
- It brings many writing systems into one shared character standard.

The important trade-off is that a character is no longer necessarily equivalent to one byte. A universal character set can represent far more text, but the storage and processing of text become more involved.

## Key Takeaways

- Bits can represent text when each character is assigned a numeric code.
- ASCII is a 7-bit standard with 128 possible codes.
- ASCII includes both visible characters and control characters.
- CR and LF are control codes that affect line positioning.
- EBCDIC is a separate 8-bit IBM character encoding.
- Extended ASCII systems added characters but created compatibility problems.
- Unicode was designed to represent characters from many languages in a common system.
