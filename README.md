<div align="center">

# ☕ ID1018 · Programming I

### *Programmering I*
### From arrays and loops to interfaces and linked nodes: the foundations of object-oriented programming in **Java**

<br>

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/Object--Oriented-Programming-6A1B9A?style=for-the-badge)
![Eclipse](https://img.shields.io/badge/Eclipse_IDE-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)
![Data Structures](https://img.shields.io/badge/Arrays_%C2%B7_Linked_Nodes-00897B?style=for-the-badge)
![KTH](https://img.shields.io/badge/KTH-Royal_Institute_of_Technology-1954A6?style=for-the-badge)

<br>

[Overview](#-overview) ·
[Repository Map](#-repository-map) ·
[A1](#-uppgift-a1--processing-measurement-data) ·
[A2](#-uppgift-a2--a-synonym-dictionary) ·
[A3](#-uppgift-a3--one-interface-two-implementations) ·
[Quick Start](#-quick-start) ·
[Author](#-author)

</div>

---

## ✨ Overview

This repository contains my solutions to the **ID1018 – Programming I** assignments (*Uppgift*) at **KTH Royal Institute of Technology**.

The three assignments form a small but deliberate progression. Each one introduces a new way of organising a program:

```mermaid
flowchart LR
    A1["<b>A1</b><br/>Arrays & methods<br/><i>one big main → small, reusable methods</i>"]
    A2["<b>A2</b><br/>Strings, files & exceptions<br/><i>a text-file thesaurus</i>"]
    A3["<b>A3</b><br/>Interfaces & linked nodes<br/><i>one contract, two implementations</i>"]
    A1 --> A2 --> A3
```

| | Assignment | Core ideas |
|:-:|---|---|
| **A1** | Temperature statistics | 2-D arrays · loops · **method decomposition** |
| **A2** | Synonym handler | File I/O · string parsing · **exceptions** · selection sort |
| **A3** | Number sequences | **Interfaces** · polymorphism · arrays vs. **linked lists** |

---

## 🗺 Repository Map

```text
ID1018-Programming-I
├── Uppgift_A1/                          Processing measurement data
│   └── src/
│       ├── temperature1/Temperature1.java    Everything in main()
│       └── temperature2/Temperature2.java    Decomposed into methods
│
├── Uppgift_A2/                          Synonym dictionary
│   ├── SynonymData1.txt                 Input data
│   ├── SynonymData2.txt                 Output written by the program
│   └── src/synonymer/
│       ├── SynonymHandler.java               The dictionary operations
│       └── SynonymUser.java                  Driver / demo
│
└── Uppgift_A3/                          Number sequences
    └── src/sequence/
        ├── NumberSequence.java               The interface (the contract)
        ├── ArrayNumberSequence.java          Array-backed implementation
        ├── LinkedNumberSequence.java         Node-backed implementation
        └── NumberSequenceTest.java           Test program
```

Each folder is an **Eclipse** project (Java 21, with a `module-info.java`).

---

## 🌡 Uppgift A1 · Processing Measurement Data

> **The problem:** temperatures are measured regularly for several weeks. For each week, and for the whole period, find the **least**, **greatest** and **average** temperature.

The same problem is solved **twice** to show why structure matters:

| | `Temperature1` | `Temperature2` |
|---|---|---|
| **Style** | All logic inline in `main` | Small, single-purpose methods |
| **Helpers** | none | `read` · `print` · `min` · `max` · `sum` |
| **Reuse** | Min/max/sum loops written out three times | The *same* `min`/`max`/`sum` work on a weekly row **and** on the array of weekly results |
| **Readability** | Long and repetitive | `main` reads like the problem statement |

**Design notes**

- 📐 **1-based indexing.** Arrays are sized `n + 1` and index `0` is deliberately unused, so `t[week][measurement]` matches how people talk about weeks and measurements.
- 🛡 **Defensive helpers.** `read` and `print` throw `IllegalArgumentException` when the array has no usable space.
- 🔁 **Hierarchical results.** Weekly statistics become the input to the whole-period statistics.

<details>
<summary><b>▶ Example run (2 weeks × 3 measurements)</b></summary>

```text
the least, greatest and average temperatures - weekly
1.0 4.0
3.0 6.0
2.0 5.0

the least, greatest and average temperature - whole period
1.0
6.0
3.5
```

</details>

---

## 📚 Uppgift A2 · A Synonym Dictionary

> **The problem:** manage a thesaurus stored in a plain text file, where each line is a word followed by its synonyms.

```text
beautiful | lovely, pretty, pleasing, graceful, appealing, charming
```

`SynonymHandler` is a utility class that reads, edits, sorts and writes this data:

| Operation | Description |
|---|---|
| `readSynonymData` / `writeSynonymData` | Load the file into a `String[]` and save it back |
| `getSynonymLine` | Look up a word, **case-insensitively** |
| `addSynonymLine` / `removeSynonymLine` | Add or delete a whole entry (returns a new array) |
| `addSynonym` / `removeSynonym` | Edit a single synonym within an entry |
| `sortSynonymData` | Sort every entry's synonyms, then sort the entries themselves, **ignoring case** |

**Design notes**

- 🚦 **Meaningful exceptions.** `IllegalArgumentException` for a missing word or synonym, and `IllegalStateException` when removal would leave a word with *no* synonyms.
- 🧱 **Parsing with `split("[|,]")`.** A single regular expression separates the headword from its synonyms.
- 🔎 **One private lookup, reused everywhere.** `synonymLineIndex` is the single place that knows how to find an entry, so every public method stays short.
- 🧮 **Hand-written selection sort** (`sortIgnoreCase`) built on `compareToIgnoreCase`.

<details>
<summary><b>▶ Final output of <code>SynonymUser</code> (sorted dictionary written to <code>SynonymData2.txt</code>)</b></summary>

```text
beautiful | appealing, charming, graceful, lovely, pretty,
glowing | flaming, gleaming, luminous, vibrant,
merciful | charitable, compassionate, forgiving, kindly,
powerful | energetic, forceful, mighty, vigorous,
```

</details>

---

## 🔗 Uppgift A3 · One Interface, Two Implementations

> **The problem:** represent a sequence of real numbers behind a single **interface**, then implement it in two completely different ways.

```mermaid
classDiagram
    class NumberSequence {
        <<interface>>
        +length() int
        +upperBound() double
        +lowerBound() double
        +numberAt(int) double
        +positionOf(double) int
        +isIncreasing() boolean
        +isDecreasing() boolean
        +contains(double) boolean
        +add(double)
        +insert(int, double)
        +removeAt(int)
        +asArray() double[]
    }
    class ArrayNumberSequence {
        -double[] numbers
    }
    class LinkedNumberSequence {
        -Node first
    }
    class Node {
        +double number
        +Node next
    }
    NumberSequence <|.. ArrayNumberSequence
    NumberSequence <|.. LinkedNumberSequence
    LinkedNumberSequence *-- Node
```

| | `ArrayNumberSequence` | `LinkedNumberSequence` |
|---|---|---|
| **Storage** | A single `double[]` | Chain of `Node` objects, each pointing to the next |
| **Read by position** | Direct index | Walk the chain from the first node |
| **Grow / shrink** | Allocate a new array and copy | Re-link nodes |
| **Best for** | Fast random access | Cheap structural changes |

**Design notes**

- 🎭 **Polymorphism in action.** The test program declares `NumberSequence sequence` and switches implementation by changing *one line*: the rest of the test stays untouched.
- 📦 **Nested `Node` class** keeps the linked structure encapsulated inside `LinkedNumberSequence`.
- 🧩 **Contract-driven exceptions.** Both classes enforce the interface's rules: a sequence needs at least two numbers, and out-of-range positions raise `IndexOutOfBoundsException`.

<details>
<summary><b>▶ Output of <code>NumberSequenceTest</code> (array implementation)</b></summary>

```text
8.0, 2.0, 16.0, 5.0, 1.0, 12.0, 4.0

length: 7
one upper bound: 16.0
one lower bound: 1.0

number at position 3: 5.0
position of 8.0: 0

is increasing: false
is decreasing: false
contains 16.0: true

add 32.0:
8.0, 2.0, 16.0, 5.0, 1.0, 12.0, 4.0, 32.0
insert 0.0 at position 7:
8.0, 2.0, 16.0, 5.0, 1.0, 12.0, 4.0, 0.0, 32.0
remove at position 7:
8.0, 2.0, 16.0, 5.0, 1.0, 12.0, 4.0, 32.0

corresponding array:
[8.0, 2.0, 16.0, 5.0, 1.0, 12.0, 4.0, 32.0]
```

</details>

---

## 🚀 Quick Start

### Prerequisites

- **JDK 21** (or newer)
- Optionally the **Eclipse IDE**: just *File → Import → Existing Projects into Workspace*

### Run from the command line

```bash
# A1 · Temperatures (type the numbers when prompted)
cd Uppgift_A1
javac -encoding ISO-8859-1 -d out src/temperature2/Temperature2.java
java -cp out temperature2.Temperature2

# A2 · Synonyms (run from the project folder so the .txt files are found)
cd ../Uppgift_A2
javac -d out src/synonymer/*.java
java -cp out synonymer.SynonymUser

# A3 · Number sequences
cd ../Uppgift_A3
javac -d out src/sequence/*.java
java -cp out sequence.NumberSequenceTest
```

> 💡 In `NumberSequenceTest.java`, swap which `sequence = new …` line is commented out to test the **linked** implementation instead of the array one.

---

## 🧰 Tech Stack

| | |
|---|---|
| **Language** | Java 21 |
| **IDE** | Eclipse (project files included) |
| **Libraries** | Java standard library only: `Scanner`, `BufferedReader`, `PrintWriter`, `Arrays` |
| **Concepts** | Arrays · methods · strings · file I/O · exceptions · interfaces · polymorphism · linked data structures |

---

## 👤 Author

**Muhammad Shahwaiz Abbasi**: KTH

---

## 🙏 Acknowledgements

Assignment descriptions and code skeletons are provided by the **ID1018** course staff at KTH (author credit in the source headers: *Fadil Galjic*). The `// add code here` sections are my own solutions.

## 🎓 Academic Integrity

This repository documents coursework for **ID1018** at KTH and is shared as a portfolio and reference. If you are a current student, please use it for inspiration only and follow your course's collaboration and plagiarism rules.

<div align="center">

<br>

**Made with ☕ and a lot of `for` loops at KTH**

</div>
