# Chapter 10 — Logic and Switches

> **Book:** *Code: The Hidden Language of Computer Hardware and Software*  
> **Author:** Charles Petzold  
> **Chapter:** Logic and Switches

---

## 1. What Is Logic?

Logic is the study of reasoning: how we use statements and accepted premises to reach conclusions.

The chapter begins with a familiar example:

- All people are mortal.
- Socrates is a person.
- Therefore, Socrates is mortal.

This is a **syllogism**: a form of reasoning in which a conclusion follows from premises.

For centuries, logic was mainly studied as philosophy. Mathematicians later tried to express logical reasoning using mathematical symbols.

## 2. George Boole and Boolean Algebra

In the nineteenth century, English mathematician **George Boole** developed an algebra for representing logic. His work made it possible to describe logical relationships with equations.

Ordinary algebra works with numbers. For example, if:

\[
A=3,\quad B=2A,\quad C=B+5,\quad D=3C
\]

then substitution gives:

\[
D=3((2\times3)+5)=33
\]

Boolean algebra is different: its symbols can represent **classes or sets** rather than numerical quantities.

A class is simply a collection of things that share a particular property.

## 3. Boolean Algebra with Classes

Imagine a collection of cats. We can use letters to describe groups:

| Symbol | Class |
|---|---|
| \(M\) | Male cats |
| \(F\) | Female cats |
| \(T\) | Tan cats |
| \(B\) | Black cats |
| \(W\) | White cats |
| \(N\) | Neutered cats |

In this form of Boolean algebra, the operators describe relationships between classes.

### Union — OR

The plus sign \(+\) represents a **union**: everything in either class.

For example:

\[
B+W
\]

means all cats that are black OR white.

### Intersection — AND

The multiplication sign \(\times\) represents an **intersection**: only things that belong to both classes.

For example:

\[
F\times T
\]

means cats that are both female AND tan.

The same idea can be written without the multiplication sign:

\[
FT
\]

### The universe and the empty class

Two more symbols complete this description:

- \(1\) represents the **universe**: everything being considered.
- \(0\) represents the **empty class**: nothing.

If every cat is either male or female:

\[
M+F=1
\]

The class of all cats except male cats is:

\[
1-M=F
\]

If no cat can be both male and female in this example:

\[
F\times M=0
\]

Some useful identities are:

\[
1\times F=F
\]

\[
0\times F=0
\]

\[
0+F=F
\]

\[
1+F=1
\]

These rules describe how classes combine, rather than ordinary numerical addition and multiplication.

## 4. Important Laws of Boolean Algebra

Boolean algebra follows several familiar algebraic laws.

**Commutative law** — changing the order does not change the result:

\[
A+B=B+A
\]

\[
A\times B=B\times A
\]

**Associative law** — changing the grouping does not change the result:

\[
A+(B+C)=(A+B)+C
\]

\[
A\times(B\times C)=(A\times B)\times C
\]

**Distributive law** — an operation can be distributed across another:

\[
A\times(B+C)=(A\times B)+(A\times C)
\]

Boolean algebra also allows:

\[
A\times A=A
\]

\[
A+A=A
\]

These last identities look unusual if we think of the letters as ordinary numbers. They make sense when the letters represent sets: combining a class with itself does not create a different class.

## 5. Boolean Algebra and Logical Reasoning

Boolean algebra can be used to express and prove logical statements.

Consider:

- All people are mortal.
- Socrates is a person.

Let \(P\) represent people, \(M\) represent mortal things, and \(S\) represent Socrates.

The first statement says:

\[
P\times M=P
\]

The second says:

\[
S\times P=S
\]

Substituting the first relationship into the second:

\[
S\times(P\times M)=S
\]

Using the associative law:

\[
(S\times P)\times M=S
\]

Since \(S\times P=S\), we get:

\[
S\times M=S
\]

This expresses the conclusion that Socrates belongs to the class of mortal things.

## 6. From Classes to True and False

The chapter then shifts to another way of using Boolean algebra. Instead of letters representing classes, each letter can be assigned one of only two values:

| Value | Meaning |
|:---:|---|
| \(1\) | Yes / True |
| \(0\) | No / False |

For example, imagine describing a cat using properties such as:

- \(M\): Is the cat male?
- \(F\): Is the cat female?
- \(N\): Is the cat neutered?
- \(W\): Is the cat white?
- \(T\): Is the cat tan?
- \(B\): Is the cat black?

A requirement such as “male, neutered, and either white or tan” can be written:

\[
M\times N\times(W+T)
\]

A longer set of requirements can combine several such conditions with OR.

The result of evaluating the expression is either 1 (the cat meets the requirements) or 0 (it does not).

## 7. The Three Basic Logical Operations

The familiar Boolean operators can now be understood as logical operations.

### AND

AND gives 1 only when **both** inputs are 1.

| A | B | A AND B |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

This is similar to ordinary multiplication:

\[
1\times1=1
\]

All other combinations produce 0.

### OR

OR gives 1 when **at least one** input is 1.

| A | B | A OR B |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Unlike ordinary addition, \(1+1\) in Boolean OR is 1, not 2.

### NOT

NOT reverses a value:

| A | NOT A |
|:---:|:---:|
| 0 | 1 |
| 1 | 0 |

In the class notation used earlier, NOT can be represented by \(1-A\).

## 8. Connecting Logic to Electrical Switches

The chapter's key idea is that Boolean logic can be represented with simple electrical circuits.

A switch has two states:

| Switch state | Bit |
|---|:---:|
| Open | 0 |
| Closed | 1 |

A lightbulb also has two states:

| Bulb state | Bit |
|---|:---:|
| Not lit | 0 |
| Lit | 1 |

This gives us a physical way to represent binary inputs and outputs.

### Switches in series — AND

When two switches are connected one after another, they are wired **in series**.

Current can flow only when both switches are closed. The bulb therefore lights only when both inputs are 1.

| Switch A | Switch B | Bulb |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

This is exactly the AND truth table.

\[
A\text{ AND }B
\]

### Switches in parallel — OR

When switches are connected on separate branches, they are wired **in parallel**.

Current can flow if either switch is closed. The bulb lights when at least one input is 1.

| Switch A | Switch B | Bulb |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

This is exactly the OR truth table.

\[
A\text{ OR }B
\]

The important connection is that the arrangement of switches determines the logical operation.

## 9. Boolean Expressions Become Circuit Designs

The chapter brings the ideas together using the earlier cat-selection example.

A Boolean expression describes the conditions that must be satisfied. In a circuit:

- An AND operation corresponds to switches or groups of switches in series.
- An OR operation corresponds to switches or groups of switches in parallel.
- A NOT condition represents the opposite of a switch's logical value.

By arranging switches according to a Boolean expression, the circuit can produce an output that indicates whether the inputs satisfy the conditions.

This is a major conceptual connection: a mathematical description of logic can be translated into a physical electrical arrangement.

## 10. From Boolean Algebra to Computers

George Boole developed the mathematics of logic, but he did not build electrical circuits from it.

The chapter highlights the later work of **Claude Shannon**, whose 1938 master's thesis showed how Boolean algebra could be applied systematically to relay and switching circuits.

This connected two areas that had previously been treated separately:

- Mathematical logic — describing AND, OR, and NOT.
- Electrical circuits — controlling whether current can flow.

It also showed that a complicated circuit could be simplified by simplifying its Boolean expression.

The chapter ends by pointing toward the next development: using relays and electrical circuits to build more complex logical systems.

---

## Key Takeaways

- Logic studies how conclusions follow from premises.
- A syllogism uses premises to reach a conclusion.
- George Boole developed an algebra for representing logical relationships.
- Boolean algebra can describe classes using union and intersection.
- The symbols \(1\) and \(0\) can represent the universe and the empty class, or True and False in a two-valued logical system.
- AND is true only when both inputs are true.
- OR is true when at least one input is true.
- NOT reverses a logical value.
- Switches in series perform the equivalent of AND.
- Switches in parallel perform the equivalent of OR.
- Boolean expressions can be translated into electrical circuit arrangements.
- Claude Shannon helped establish the connection between Boolean algebra and switching circuits.

## Chapter 10 in One Picture

```text
                    LOGIC
                      |
             Reasoning and truth
                      |
                GEORGE BOOLE
                      |
               BOOLEAN ALGEBRA
                      |
           +----------+----------+
           |          |          |
          AND        OR         NOT
           |          |          |
      Both true   Either true  Reverse
           |          |          |
           +----------+----------+
                      |
              ELECTRICAL SWITCHES
                      |
             +--------+--------+
             |                 |
          SERIES            PARALLEL
             |                 |
            AND                OR
             |                 |
             +--------+--------+
                      |
             LOGIC IN CIRCUITS
                      |
              CLAUDE SHANNON
                      |
           Boolean algebra connected
              to switching circuits
```

*Notes written from my reading of Chapter Ten, “Logic and Switches,” in* **Code: The Hidden Language of Computer Hardware and Software** *by Charles Petzold (2000 first edition).*
