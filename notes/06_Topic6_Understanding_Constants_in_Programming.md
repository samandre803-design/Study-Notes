# 🔒 Topic 6: Understanding Constants in Programming
> **Reference Module:** `6-Understanding-Constants-in-Programming_868135.pptx`

---

## 1. What are Constants?

> [!NOTE]
> **Definition:** **Constants** are fixed values assigned to meaningful identifiers that **do not change (remain immutable)** during the entire execution lifecycle of a program.

### Purpose & Code Quality:
* Represent invariant values such as mathematical constants ($\pi$, $e$), physical constants (gravity), system thresholds, and configuration settings.
* Eliminates unexplained **"magic numbers"** from code, significantly improving clarity and maintainability.

---

## 2. Why Use Constants? (Key Benefits)

```mermaid
graph TD
    Const[Benefits of Constants] --> R[Readability: Clear semantic meaning]
    Const --> M[Maintainability: Update once across codebase]
    Const --> E[Error Prevention: Prevents accidental overwriting]
```

1. **Readability:** Named constants provide semantic meaning to raw values (e.g., `MAX_STUDENTS` vs. a raw literal `30`).
2. **Maintainability:** Modifying a constant in its declaration automatically updates its value across the entire application.
3. **Error Prevention:** Compilers enforce immutability, preventing accidental reassignment of critical baseline values.

---

## 3. Declaring Constants Across Programming Languages

### C / C++ (`const` Keyword):
```cpp
const datatype CONSTANT_NAME = value;

// Example:
const int MAX_STUDENTS = 30;
const double PI = 3.14159;
```

### Java (`final` Keyword):
```java
final datatype CONSTANT_NAME = value;

// Example:
final double PI = 3.14159;
final int MAX_USERS = 100;
```

### Python (`ALL_CAPS` Convention):
```python
# Python has no native constant keyword; convention uses UPPERCASE identifiers
PI = 3.14159
GRAVITY = 9.8
MAX_CONNECTIONS = 500
```

---

## 4. Three (3) Types of Constants

1. **Literal Constants:** Direct, raw values embedded into source statements (e.g., numbers `10`, `3.14`, characters `'A'`, strings `"Hello"`).
2. **Symbolic Constants:** Named identifiers created using keywords like `const` or `final` (e.g., `const int MAX_USERS = 100;`).
3. **Enumerations (`enum`):** Specialized user-defined types consisting of a set of named integral constants representing related items (e.g., Days of Week, Cardinal Directions, Game States).

---

## 5. Best Practices for Constants

* **Naming Conventions:** Use `SCREAMING_SNAKE_CASE` (ALL_CAPS with underscores separating words).
  * *Examples:* `MAX_SPEED`, `PI`, `DEFAULT_PORT`, `TIMEOUT_SECONDS`
* **Meaningful & Descriptive:** Avoid vague names like `CONST1` or `VAL`; use explicit names like `MAX_USERS`, `DEFAULT_PORT`.

---

## 6. Variables vs. Constants

| Attribute | Variables | Constants |
| :--- | :--- | :--- |
| **Mutability** | **Mutable** (values can be changed and reassigned at runtime) | **Immutable** (strictly fixed once initialized) |
| **Declaration** | Standard variable syntax (`int x = 10;`) | Uses `const` (C++), `final` (Java), or `ALL_CAPS` (Python) |
| **Usage** | Evolving states, loop counters, temporary results | Invariant thresholds, mathematical constants, system limits |

---

## 7. When to Use Constants (Common Scenarios)
* **Scientific & Mathematical Values:** `PI = 3.14159`, `GRAVITY = 9.8`, `SPEED_OF_LIGHT = 299792458`
* **System Capacities & Limits:** `MAX_USERS = 500`, `BUFFER_SIZE = 1024`, `MAX_RETRY_ATTEMPTS = 3`
* **Network & App Configurations:** `DEFAULT_PORT = 8080`, `DATABASE_TIMEOUT = 30`

---

## 8. Topic 6 Summary
- Constants make software reliable, self-documenting, maintainable, and resistant to accidental state changes.
- Always prefer constants over hardcoding magic values directly in code.