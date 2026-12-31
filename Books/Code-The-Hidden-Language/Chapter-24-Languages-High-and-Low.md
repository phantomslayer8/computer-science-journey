# Chapter 24 — Languages High and Low

## 1. From Machine Code to Assembly Language

Machine code is the set of binary instructions a processor executes. Writing a complete program directly in machine code is difficult because each instruction must be represented by its exact bytes.

Assembly language makes this easier by using short mnemonic names for machine instructions, such as `MOV`, `ADD`, and `CALL`.

However, the processor does not execute assembly-language text directly. It must be translated into machine code.

## 2. Assemblers

An **assembler** is a program that translates assembly-language source code into machine code.

A typical process is:

1. Write the assembly program in a text file.
2. Run the assembler on that source file.
3. The assembler translates mnemonics and operands into machine-code instructions.
4. It produces an executable file that the processor can run.

Assemblers also handle labels and addresses, so programmers do not have to calculate every memory address manually.

A **cross-assembler** runs on one computer but creates machine code for a different computer or processor.

### Limitations of Assembly Language

- It is detailed and often tedious because the programmer works close to the hardware.
- It is processor-dependent. Code written for one processor generally cannot run on another processor without being rewritten or translated.

## 3. High-Level Programming Languages

High-level languages allow programmers to express calculations and instructions in a form that is more abstract than assembly language.

Instead of describing every individual processor operation, a programmer can write expressions and structured statements. The language must then be translated into machine code.

A high-level language generally makes programs easier to read, write, and maintain. Many are also portable between different processor architectures, provided a suitable compiler exists.

## 4. Compilers

A **compiler** translates a program written in a high-level language into machine code or another target form.

A compiler must:
- Read the source code.
- Recognize keywords, names, symbols, and numbers.
- Understand how the statements are structured.
- Translate high-level statements into the required machine instructions.

A single high-level statement may produce several machine-code instructions, so compilers are more complex than assemblers.

### Compiler Advantages and Trade-offs

- High-level programs are often easier to understand and develop.
- The same source code can often be compiled for different processors.
- The resulting executable is still specific to its target processor.
- Compiled code may be larger or slower than carefully optimized assembly, although compiler technology has improved considerably.
- A high-level language may not expose every special feature of a particular processor.

## 5. ALGOL and Basic Programming Concepts

The chapter uses ALGOL 60 to introduce common features found in high-level languages.

### Statements and Syntax

A program follows the language's rules, known as its **syntax**. A compiler reports syntax errors when the source code does not follow those rules.

A program can also contain a **run-time error**, which becomes apparent only when the program executes.

### Variables and Types

A variable is a named place used to store a value. The name lets a program refer to information without directly using its memory address.

The chapter introduces types such as:
- **Real:** numbers that can include fractional parts.
- **Integer:** whole numbers.
- **Boolean:** one of two values, true or false.

A declaration tells the language what variables a program will use and what type they have.

### Expressions and Assignment

An expression combines values, variables, and operators to produce a result.

An assignment statement evaluates an expression and stores its result in a variable.

### Input and Output

- A print operation displays information.
- A read operation accepts input and converts it into a value the program can use.

### Loops

A loop repeats a statement or block of statements.

The ALGOL examples use a `for` statement to work through a sequence of values. A block groups multiple statements together.

### Conditions

A conditional statement chooses which statement or block to execute based on whether a condition is true.

The chapter demonstrates an `if` and `else` structure to check whether a number is valid for a square-root calculation.

### Arrays

An **array** stores multiple values under one variable name. Each value is an element, and an index identifies which element is being accessed.

### The Sieve of Eratosthenes

The chapter uses the Sieve of Eratosthenes to demonstrate arrays, loops, and Boolean values.

The method begins by treating numbers as possible primes, then marks multiples of each prime as non-prime. The remaining unmarked numbers are prime numbers.

## 6. Other Important Programming Languages

The chapter describes how different languages were created for different needs.

### FORTRAN

FORTRAN was developed at IBM in the 1950s and became important in scientific and engineering work. It has extensive support for mathematical and floating-point calculations.

### COBOL

COBOL was designed for business applications. It includes features for processing records and producing reports, making it useful for handling large amounts of structured business information.

### PL/I

IBM developed PL/I to combine features associated with ALGOL, FORTRAN, and COBOL. It brought together structured programming, mathematical functions, and business data handling.

### BASIC

BASIC was designed to make programming more accessible, including to students who were not studying mathematics or engineering.

Early BASIC programs used numbered lines. BASIC became especially important on home computers. Many implementations used an **interpreter**, which reads and executes source code directly rather than first producing a separate executable.

### Pascal

Pascal inherited much of its structure from ALGOL. Turbo Pascal became popular among personal-computer programmers because it included an integrated development environment.

### Ada

Ada was developed for use by the United States Department of Defense. Its name honors Ada Lovelace, who is discussed earlier in the book.

### C

C was developed largely by Dennis Ritchie at Bell Telephone Laboratories between 1969 and 1973.

Important characteristics include:
- A concise syntax.
- Curly braces to mark blocks.
- Operators such as `+=` for updating variables.
- Bitwise operations and bit shifting.
- Pointers, which represent memory addresses.

C provides many operations that closely correspond to processor capabilities. The chapter describes it as a language that sits relatively close to the hardware compared with many other high-level languages.

C also became closely associated with UNIX after UNIX was rewritten in C, helping make the operating system more portable.

### LISP and APL

Not every programming language follows the same approach.

- **LISP** was designed for list processing and became important in artificial intelligence.
- **APL** uses specialized symbols and can perform operations on entire arrays of values.

These languages illustrate that programming languages can be designed around different ways of expressing and solving problems.

## 7. Object-Oriented Programming

Object-oriented programming (OOP) organizes programs around **objects**, which combine data and the code that operates on that data.

Objects communicate by sending and receiving messages.

For example, a button in a graphical application can be treated as an object:
- Its data describes its position, size, text, and appearance.
- Its associated code defines how it responds when activated.

OOP can help programmers structure applications around recognizable components and reuse their behavior.

The chapter mentions Smalltalk as an influential object-oriented language and C++ as an object-oriented extension of C.

## 8. Development Environments

An **integrated development environment (IDE)** combines tools such as a source-code editor and compiler into one application.

Visual programming tools can also let programmers design windows and user-interface components interactively.

These tools make application development more convenient by bringing common tasks together.

---

## Key Takeaways

- Machine code is executed by the processor; assembly language gives machine instructions readable mnemonic names.
- An assembler translates assembly source code into machine code.
- A compiler translates high-level source code into a target form.
- High-level languages provide abstraction and can make programs more portable.
- Variables, types, expressions, loops, conditions, and arrays are fundamental programming concepts.
- Different languages were developed for different purposes, including science, business, education, and systems programming.
- C stays relatively close to hardware through features such as pointers and bitwise operations.
- Object-oriented programming organizes code and data into objects.
- IDEs combine common programming tools into one environment.
