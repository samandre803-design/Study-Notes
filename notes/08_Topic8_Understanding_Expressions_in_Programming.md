# 🎯 Topic 8: Understanding Expressions in Programming
> **Reference Module:** `8-Understanding-Expressions-in-Programming_868134.pptx`

---

## 1. What is an Expression?

> [!NOTE]
> **Definition:** An **expression** is a valid combination of variables, constants, literals, function calls, and operators that is evaluated according to operator precedence rules to produce a single value.

### Purpose & Role:
* Performs mathematical calculations, data transformations, and logical evaluations in programs.
* Always evaluates to a concrete result that can be assigned to a variable, passed to a function, or used in control flow conditions.

---

## 2. Core Components of an Expression

```mermaid
graph LR
    Expr["Expression: 5 + 10"]
    Expr --- Op1["Operand: 5"]
    Expr --- Oper["Operator: +"]
    Expr --- Op2["Operand: 10"]
```

1. **Operators:** Symbols and keywords specifying the action to perform (`+`, `-`, `*`, `/`, `==`, `&&`).
2. **Operands:** Variables, constants, or literals on which the operators act.

```java
int a = 5 + 10; // '5' and '10' are operands, '+' is the operator, '5 + 10' is the expression evaluating to 15
```

---

## 3. Six (6) Types of Expressions

### 1. Arithmetic Expressions
* **Definition:** Expressions that involve numerical operands and arithmetic operators, evaluating to a numerical value.
* **Examples (Java):**
  ```java
  int sum = a + b - c;
  float result = x / y * z;
  ```

---

### 2. Relational Expressions
* **Definition:** Expressions that compare two operands using comparison (relational) operators, evaluating strictly to a boolean value (`true` or `false`).
* **Relational Operators:** `==`, `!=`, `>`, `<`, `>=`, `<=`
* **Examples (Java):**
  ```java
  boolean isEqual = (x == y);
  boolean isGreater = (a > b);
  ```

---

### 3. Logical Expressions
* **Definition:** Expressions that combine multiple boolean values or relational expressions using logical operators.
* **Logical Operators:** `&&` (AND), `||` (OR), `!` (NOT)
* **Examples (Java):**
  ```java
  boolean result = (a > b) && (c < d);
  boolean notEqual = !(x == y);
  ```

---

### 4. Assignment Expressions
* **Definition:** Expressions that evaluate a right-hand expression and store the calculated value into a target variable on the left side.
* **Example (Java):**
  ```java
  int result = a + b; // The sum of 'a' and 'b' is evaluated and assigned to 'result'
  ```

---

### 5. Compound Expressions
* **Definition:** Complex expressions that incorporate multiple operators, operands, and nested sub-expressions within a single statement.
* **Example (Java):**
  ```java
  int result = (a + b) * (c - d);
  ```

#### Evaluation Order & Operator Precedence (PEMDAS):
```mermaid
graph TD
    P["1. Parentheses ()"] --> E["2. Exponents ^"]
    E --> MD["3. Multiplication * & Division / (Left to Right)"]
    MD --> AS["4. Addition + & Subtraction - (Left to Right)"]
```
1. **P** : Parentheses `()` (Highest precedence, evaluated first)
2. **E** : Exponents `^`
3. **M / D** : Multiplication `*` and Division `/` (evaluated left-to-right)
4. **A / S** : Addition `+` and Subtraction `-` (evaluated left-to-right)

---

### 6. Conditional Expressions (Ternary Expressions)
* **Definition:** Compact expressions that evaluate a condition and return one of two values based on whether the condition is true or false.
* **Syntax (Java):**
  ```java
  variable = (condition) ? expression1 : expression2;
  ```
* **Example (Java):**
  ```java
  int max = (a > b) ? a : b;
  ```

---

## 4. Topic 8 Summary & Best Practices
- Expressions are central to programming logic, driving all computation and decision-making.
- **Critical Best Practice:** Always understand operator precedence and associativity rules. Use parentheses `()` generously to eliminate ambiguity, guarantee correct order of operations, and improve code readability.