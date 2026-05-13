# 💻 Mathematical Logic Course Projects

**Course:** Mathematical Logic and Set Theory

**Status:** Complete


This repository contains algorithmic implementations focused on the syntax and semantics of Propositional Logic. The project centers on the formal validation of well-formed formulas (WFFs), parsing LaTeX-style logical notation into abstract syntax trees for verification.

---

## 📂 Project Overview

| Project | Concept | Description |
| --- | --- | --- |
| **Formula Validator** | Syntax & Parsing | A parser that validates well-formed formulas in Propositional Logic using LaTeX notation. |

---

## 1️⃣ Propositional Logic Formula Validator

**Location:** `/Logic-Validator`

This project implements a recursive descent parser to determine if a given string follows the formal rules of Propositional Logic. It translates standard LaTeX symbols (like `\wedge` and `\rightarrow`) into internal representations to verify the structural integrity of complex logical expressions.

### Key Features

* **LaTeX Parsing**: Recognizes and converts mathematical symbols:
* `\neg` $\rightarrow$ Negation ($\neg$)
* `\wedge` $\rightarrow$ Conjunction ($\wedge$)
* `\vee` $\rightarrow$ Disjunction ($\vee$)
* `\rightarrow` $\rightarrow$ Implication ($\rightarrow$)


* **Syntax Validation**: Checks for the correct placement of atoms (a-z), binary operators, and negation.
* **Parentheses Matching**: Uses a stack-based approach to ensure all logical scopes are correctly opened and closed.
* **Recursive Verification**: Employs an `is_valid` recursive algorithm to break down formulas into sub-formulas, ensuring every component satisfies the rules of a Well-Formed Formula (WFF).

### Technical Implementation

* **Symbol Mapping**: Uses a custom `find_symbol` function to handle backslash-escaped LaTeX strings and map them to single-character tokens for easier processing.
* **Parentheses Matcher**: Pre-processes the string into a map of balanced pairs, allowing the validator to instantly jump between matching delimiters.
* **Recursive Descent**: The `is_valid(l, r)` function systematically validates the formula across specified bounds, handling atoms, negations, and nested parentheses as defined in formal logic.

### 💻 How to Run

1. **Compilation**:
```bash
g++ logic_validator.cpp -o validator

```


2. **Execution**:
```bash
./validator

```


3. **Example Input**:
```latex
(\neg p \wedge q) \rightarrow r

```



---

## 🛠 Tech Stack

* **Language:** C++ (Standard Template Library)
* **Data Structures:** `std::map` for parentheses mapping, `std::vector` for stack operations, `std::pair` for tokenization.
* **Approach:** The implementation focuses on the **Inductive Definition of Formulas**, ensuring that if a formula's constituent parts are valid and joined by a valid operator, the whole is valid.

**Date:** January 2024
