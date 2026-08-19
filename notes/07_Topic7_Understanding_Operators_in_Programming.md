# ⚡ Topic 7: Understanding Operators in Programming
> **Reference Module:** `7-Understanding-Operators-in-Programming_868133.pptx`

---

## 1. Introduction to Operators

> [!NOTE]
> **Definition:** **Operators** are special symbols, characters, or keywords that instruct the compiler or interpreter to perform specific mathematical, logical, relational, or bitwise operations on operands (variables, constants, or expressions).

* **Operands:** The values, variables, or expressions upon which operators act.
* **Purpose:** Core mechanism for evaluating conditions, calculating values, manipulating bits, and directing execution logic.

---

## 2. Seven (7) Categories of Operators

### 1. Arithmetic Operators
Used to perform fundamental mathematical computations on numerical operands.

| Operator | Operation Name | Description | Example (Java/C++) | Result |
| :---: | :--- | :--- | :--- | :---: |
| `+` | **Addition** | Adds two operands | `10 + 5` | `15` |
| `-` | **Subtraction** | Subtracts right operand from left | `10 - 5` | `5` |
| `*` | **Multiplication** | Multiplies two operands | `10 * 5` | `50` |
| `/` | **Division** | Divides left operand by right | `10 / 4` | `2` *(Integer div)* |
| `%` | **Modulus** | Returns remainder of integer division | `10 % 3` | `1` |

```java
int x = 10;
x += 5; // Same as x = x + 5 (x becomes 15)
```

---

### 2. Comparison (Relational) Operators
Used to compare two values, yielding a boolean result (`true` or `false`).

| Operator | Name | Example | Evaluates To |
| :---: | :--- | :--- | :---: |
| `==` | Equal to | `5 == 5` | `true` |
| `!=` | Not equal to | `5 != 3` | `true` |
| `>` | Greater than | `10 > 20` | `false` |
| `<` | Less than | `5 < 10` | `true` |
| `>=` | Greater than or equal to | `10 >= 10` | `true` |
| `<=` | Less than or equal to | `15 <= 10` | `false` |

```java
int a = 5, b = 10;
boolean result = (a < b); // Result: true
```

---

### 3. Logical Operators
Used to perform logical operations and combine multiple relational expressions.

| Operator | Logical Operation | Rule / Behavior | Example | Result |
| :---: | :--- | :--- | :--- | :---: |
| `&&` | **Logical AND** | Returns `true` if and only if **both** operands are true | `(5 > 3) && (10 > 7)` | `true` |
| `\|\|` | **Logical OR** | Returns `true` if **at least one** operand is true | `(5 > 10) \|\| (10 > 7)` | `true` |
| `!` | **Logical NOT** | Inverts the boolean truth value | `!(5 == 5)` | `false` |

---

### 4. Bitwise Operators
Perform bit-level manipulation directly on the binary representations of integers.

| Operator | Bitwise Operation | Description | Example (a = 5 = `0101₂`, b = 3 = `0011₂`) | Result |
| :---: | :--- | :--- | :--- | :---: |
| `&` | **Bitwise AND** | Bit is 1 if both corresponding bits are 1 | `a & b` (`0101 & 0011`) | `0001₂` (`1`) |
| `\|` | **Bitwise OR** | Bit is 1 if at least one bit is 1 | `a \| b` (`0101 \| 0011`) | `0111₂` (`7`) |
| `^` | **Bitwise XOR** | Bit is 1 if bits are different | `a ^ b` (`0101 ^ 0011`) | `0110₂` (`6`) |
| `~` | **Bitwise NOT** | Inverts all bits (one's complement) | `~a` | `~0101₂` |
| `<<` | **Left Shift** | Shifts bits left (multiplies by $2^n$) | `5 << 1` (`0101` $ightarrow$ `1010`) | `10` |
| `>>` | **Right Shift** | Shifts bits right (divides by $2^n$) | `10 >> 1` (`1010` $ightarrow$ `0101`) | `5` |

---

### 5. Assignment Operators
Used to assign values to variables, with simple and compound forms.

* **Simple Assignment:** `=` (e.g., `x = 10;`)
* **Compound Assignment:** `+=`, `-=`, `*=`, `/=`, `%=`, `<<=`, `>>=`, `&=`, `^=`, `|=`
  * `x += 5;` $ightarrow$ `x = x + 5;`
  * `x *= 2;` $ightarrow$ `x = x * 2;`

---

### 6. Increment / Decrement Operators
Unary operators that increase or decrease an integer variable by exactly 1.

* **Increment (`++`):** Adds 1 (`a++` or `++a`)
* **Decrement (`--`):** Subtracts 1 (`a--` or `--a`)

#### Prefix vs. Postfix Evaluation:
* **Prefix (`++a` / `--a`):** Value is modified *first*, then returned/used.
* **Postfix (`a++` / `a--`):** Current value is used *first*, then modified.

```java
int a = 5;
a++; // a becomes 6
```

---

### 7. Ternary Operator (Conditional Operator)
A concise, inline three-operand shorthand replacement for simple `if-else` branching.

```text
variable = (condition) ? expressionIfTrue : expressionIfFalse;
```

```java
int a = 5, b = 10;
int max = (a > b) ? a : b; // Since (5 > 10) is false, max is assigned 10
```

---

## 3. Topic 7 Summary
- Operators are the foundational mechanics used to manipulate numbers, evaluate conditions, and direct logic.
- Mastering operator behavior and precedence ensures clean, concise, and bug-free code.