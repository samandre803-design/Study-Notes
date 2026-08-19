# 📦 Topic 4: Variable Introduction & Naming Rules
> **Reference Module:** `CC-102-T4-variable-introduction.pptx`

---

## 1. What is a Variable?

> [!NOTE]
> **Definition:** A **variable** is a named storage location in computer memory (RAM) allocated to hold data values that can be referenced, modified, and manipulated during program execution.

### Primary Purposes of Variables:
1. **Data Storage:** Store inputs, calculation results, and state data for computational processing.
2. **Reuse & Manipulation:** Enable dynamic data updates and repeated referencing throughout execution.
3. **Descriptive Labeling:** Assign human-readable identifiers to abstract memory addresses.

---

## 2. Rules for Naming Variables (Identifier Rules)

1. **Initial Character:** Must strictly begin with an alphabetic letter (`a-z`, `A-Z`) or an underscore (`_`).
2. **No Starting Digits:** A variable name **cannot** begin with a number/digit (e.g., `2ndVar` is invalid).
3. **Allowed Characters:** Can contain letters, digits, and underscores. **No spaces** or special punctuation (e.g., `-`, `@`, `#`, `$`, `!`) are allowed.
4. **Case-Sensitivity:** Identifiers are case-sensitive (`myVar`, `MyVar`, and `myvar` are distinct variables).
5. **Reserved Keywords:** Cannot use language-reserved keywords (e.g., `int`, `float`, `class`, `if`, `while`, `for`, `return`).

---

## 3. Best Practices for Naming Variables

* **Meaningful & Descriptive:** Choose self-explanatory names indicating intent.
  * ❌ *Bad:* `a`, `b`, `x1`, `temp`
  * ✅ *Good:* `studentName`, `totalAmount`, `isValidUser`
* **Use camelCase:** Adopt `camelCase` for variables, starting lowercase with subsequent words capitalized.
  * *Examples:* `totalAmount`, `isValidUser`, `numOfStudents`
* **Balance Clarity and Length:** Avoid overly abbreviated or excessively long names.

---

## 4. Valid vs. Invalid Variable Examples

| Variable Identifier | Status | Reason / Explanation |
| :--- | :---: | :--- |
| `age` | ✅ **Valid** | Starts with a letter, clear and concise. |
| `_totalAmount` | ✅ **Valid** | Starts with a legal underscore. |
| `numOfStudents` | ✅ **Valid** | Standard camelCase alphanumeric identifier. |
| `2ndVar` | ❌ **Invalid** | Cannot begin with a numeric digit. |
| `total-amount` | ❌ **Invalid** | Hyphens `-` are not allowed; compiler interprets as subtraction operator. |
| `class` | ❌ **Invalid** | `class` is a reserved programming keyword. |

---

## 5. Variable Declaration & Initialization

### General Syntax:
```text
datatype variableName = value;
```

### Examples Across Languages:
* **Java / C++ (Statically Typed):**
  ```java
  int age = 25;
  double price = 99.95;
  ```
* **Python (Dynamically Typed):**
  ```python
  age = 25
  price = 99.95
  ```

### Key Declarative Rules:
* **Declaration Before Use:** In statically typed languages (Java, C++), variables must be declared with a data type before being read or assigned.
* **Declaration Without Assignment:** Variables can be declared without an immediate initial value (e.g., `int age;`).
* **Type Safety:** The assigned value must match the declared data type in statically typed languages.

---

## 6. Topic 4 Summary
- Variables are fundamental to dynamic data storage and manipulation.
- Adhering to naming rules and camelCase conventions ensures clean, readable, and maintainable software.