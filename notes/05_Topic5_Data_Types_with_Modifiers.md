# 🔢 Topic 5: Data Types with Modifiers
> **Reference Module:** `5-Data-types-with-Modifiers.pptx`

---

## 1. Introduction to Data Types

> [!NOTE]
> **Definition:** **Data types** specify the type, size, format, and operations applicable to data that a variable can hold in computer memory.

### Two Main Categories:
1. **Primitive Data Types:** Basic, built-in data types directly supported by programming languages (integers, floating-point numbers, characters, booleans).
2. **Non-Primitive Data Types:** Derived and user-defined reference types constructed from primitives (Arrays, Classes, Interfaces, Structs, Strings).

---

## 2. Primitive Data Types Breakdown

| Category | Data Type | Description & Representation | Example Literal |
| :--- | :--- | :--- | :--- |
| **Integer Types** | `byte` | 8-bit signed integer | `120` |
| | `short` | 16-bit signed integer | `32000` |
| | `int` | 32-bit standard signed integer | `214748364` |
| | `long` | 64-bit large signed integer | `9223372036854775807L` |
| **Floating-Point Types** | `float` | Single-precision 32-bit decimal | `3.14159f` |
| | `double` | Double-precision 64-bit decimal | `2.718281828459` |
| **Character Type** | `char` | Single 16-bit Unicode character enclosed in single quotes | `'A'`, `'9'`, `'$'` |
| **Boolean Type** | `boolean` / `bool` | Logical truth value representing two states | `true`, `false` |

---

## 3. Data Type Modifiers Overview

> [!NOTE]
> **Definition:** **Modifiers** are keywords prefixed to primitive data types to modify their default storage size, memory allocation, sign interpretation, or value range.

### Four Common Modifiers:
1. `signed`
2. `unsigned`
3. `short`
4. `long`

---

## 4. Signed vs. Unsigned Modifiers

```mermaid
graph LR
    subgraph Signed Integer
        S["Sign Bit (1 bit)"] --- SD["Data Bits (31 bits)"]
    end
    subgraph Unsigned Integer
        UD["Data Bits (32 bits) - All Positive"]
    end
```

### `signed` Modifier:
* **Default Status:** Default for integer types in C/C++.
* **Range:** Can represent both positive and negative numbers, as well as zero.
* **32-Bit `int` Range:** 
  $$\mathbf{-2,147,483,648 	ext{ to } 2,147,483,647} \quad (-2^{31} 	ext{ to } 2^{31}-1)$$

### `unsigned` Modifier:
* **Range:** Represents **only non-negative values** (positive numbers and zero).
* **Benefit:** By eliminating negative values, the positive range is doubled.
* **32-Bit `unsigned int` Range:** 
  $$\mathbf{0 	ext{ to } 4,294,967,295} \quad (0 	ext{ to } 2^{32}-1)$$

---

## 5. Short vs. Long Modifiers

### `short` Modifier:
* **Memory Reduction:** Reduces the memory footprint allocated to an integer variable.
* **Typical Size:** 16 bits (2 bytes).
* **Value Range:** 
  $$\mathbf{-32,768 	ext{ to } 32,767} \quad (-2^{15} 	ext{ to } 2^{15}-1)$$

### `long` Modifier:
* **Memory Expansion:** Increases memory allocation to accommodate large values beyond standard `int` capacity.
* **Typical Size:** 64 bits (8 bytes).
* **Value Range:** 
  $$\mathbf{-9,223,372,036,854,775,808 	ext{ to } 9,223,372,036,854,775,807} \quad (-2^{63} 	ext{ to } 2^{63}-1)$$

---

## 6. Code Examples: With and Without Modifiers

```c
// Standard Primitive Declarations (Without Modifiers)
int a = 10;
float b = 3.14f;

// Declarations With Modifiers
unsigned int c = 250;           // Only positive integers (0 to ~4.29B)
long int d = 1234567890L;       // Extended 64-bit integer
short int e = 5;                // Memory-optimized 16-bit integer
```

---

## 7. When to Use Modifiers (Best Practices)

1. **Memory Optimization:**
   * Use `short` when values are known to remain small, saving RAM in memory-constrained devices or embedded microcontrollers.
   * Use `unsigned` when negative numbers are impossible (e.g., student ages, pixel coordinates, loop counts, memory addresses).
2. **Handling Large Values:**
   * Use `long` when working with numbers exceeding $pprox 2.14$ billion (e.g., timestamps, financial calculations, database primary keys).

---

## 8. Topic 5 Summary
- Data types define data properties, while modifiers provide fine-grained optimization over memory and ranges.
- Choose appropriate types and modifiers to ensure memory efficiency and avoid numeric overflow bugs.