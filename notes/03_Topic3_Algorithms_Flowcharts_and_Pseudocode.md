# 📊 Topic 3: Algorithms, Flowcharts, and Pseudocode
> **Reference Module:** `CC-102-T3.pptx`

---

## 1. Algorithms

> [!NOTE]
> **Definition:** An **algorithm** is a finite set of well-defined, unambiguous instructions or a systematic procedure for accomplishing a task that, given an initial state, executes step-by-step and terminates in a defined end-state.

* **Etymology:** The word *algorithm* (pronounced AL-go-rith-um) derives from the name of the 9th-century Persian mathematician **Mohammed ibn-Musa al-Khwarizmi** (Baghdad royal court, c. 780–850 AD). His seminal works also gave origin to the word **algebra**.
* **Role in Computer Science:**
  * A computer program is essentially an elaborate algorithm implemented in a programming language.
  * Solves recurrent mathematical, computational, and logical problems through deterministic steps.

---

## 2. Flowcharts

> [!NOTE]
> **Definition:** A **flowchart** is a standardized diagrammatic representation of an algorithm, workflow, or process, illustrating sequential steps as specialized geometric boxes connected by directional arrows.

* **Purpose & Application:** Visualizes program logic, workflow paths, and decision branches. Helps developers and stakeholders comprehend systems, identify flaws, eliminate bottlenecks, and optimize execution flow.
* **Two Fundamental Box Types in Any Flowchart:**
  1. **Processing Step (Activity):** Denoted by a **rectangular** box.
  2. **Decision Point:** Denoted by a **diamond** box.

---

## 3. Flowchart Symbols and Notations

```mermaid
graph TD
    Term["Terminator (Oval)"] --> Proc["Processing (Rectangle)"]
    Proc --> IO["Input / Output (Parallelogram)"]
    IO --> Dec{"Decision (Diamond)"}
    Dec -->|Yes| Conn(("Connector (Circle)"))
    Dec -->|No| Flow[Flowline / Arrow]
```

| Symbol Name | Geometric Shape | Description & Standard Usage |
| :--- | :--- | :--- |
| **Terminator** | **Oval / Rounded Rectangle / Circle** | Represents the entry (**Start**) or exit (**Stop / End**) point of a process. Also used for boundary events (e.g., *"Submit Inquiry"*, *"Receive Product"*). |
| **Flowlines / Arrows** | **Lines with Arrowheads** | Indicates the **flow of control** from one operation to another. Solid lines represent standard flow; dashed lines represent custom control paths defined in a legend. |
| **Processing** | **Rectangle** | Represents an action, arithmetic calculation, internal event, or data manipulation. **Most frequently used symbol** in flowcharts (e.g., `SUM = 0`, `COUNT = COUNT + 1`, `Add 1 to X`). |
| **Input / Output (I/O)** | **Parallelogram** | Represents data entering or leaving the system (e.g., `READ A, B, C`, `DISPLAY sum`, `Get X from user`, `Customer Order`). |
| **Decision** | **Diamond (Rhombus)** | Represents a conditional branching point evaluating to True/False or Yes/No. Divergent paths emerge from different vertices of the diamond (e.g., `IS A > B?`, `IS COUNT > 20?`). |
| **Connectors** | **Circle (On-Page) / Pentagon (Off-Page)** | Connects separate flowlines across sections of a page or multiple pages to avoid messy intersecting lines. |

---

## 4. Types of Flowcharts
1. **Program Flowchart:** Shows the detailed step-by-step sequence of instructions, loops, and conditions inside a computer program or subroutine to produce output.
2. **System Flowchart:** Shows the high-level flow of data and control through the major physical and logical components of an entire information system (inputs, processors, storage, outputs).

---

## 5. Five (5) Core Rules of Flowcharting

1. **Explicit Start & Stop:** Every flowchart must begin with an explicit **START** symbol and terminate with an explicit **STOP/END** symbol.
2. **Standard Directional Flow:** The standard flow of sequence is from **TOP to BOTTOM** and **LEFT to RIGHT**. Loops must flow back upwards to an exact re-entry point.
3. **One Chart Per Page:** There should be only **one** distinct flowchart per page for clarity and readability.
4. **Title & Page Numbering:** Every flowchart page must be clearly labeled with a descriptive **Title** and a **Page Number**.
5. **No Broken Flow:** A flowchart on one page should **not** break and jump awkwardly to another page without using proper formal connectors.

---

## 6. Advantages & Limitations of Flowcharts

### Advantages:
* **Enhanced Communication:** Clearly communicates complex system logic to non-technical clients, stakeholders, and team members.
* **Effective Problem Analysis:** Facilitates visual dissection of problems to uncover edge cases and flaws.
* **Essential Documentation:** Serves as a lasting blueprint for system documentation, audits, and handover.
* **Efficient Coding:** Provides programmers with a precise roadmap for writing clean, error-free code.
* **Systematic Debugging:** Assists in tracing execution paths during debugging to isolate logic errors.
* **Simplified Maintenance:** Eases long-term software maintenance and updates by providing clear workflow maps.

### Limitations:
* **Complex Logic:** For intricate algorithms with multiple nested loops, flowcharts become clumsy, cluttered, and difficult to follow.
* **Difficult Modifications:** Any change or inserted step often requires redrawing large sections or the entire chart.
* **Reproduction Issues:** Geometric flowchart symbols cannot be easily typed on a standard keyboard.
* **Loss of Essentials:** High-level intent can easily get lost in the minute technical details of how the chart is drawn.

---

## 7. Pseudocode

> [!NOTE]
> **Definition:** **Pseudocode** is a compact, informal, high-level description of a computer programming algorithm that uses the structural conventions of programming languages (e.g., `IF-THEN-ELSE`, `REPEAT-UNTIL`, `WHILE`) but omits complex subroutines, variable declarations, or language-specific syntax.

* **Purpose:** Acts as a bridge between human natural language and formal machine code, enabling algorithmic design before implementation.

---

## 8. Detailed Walkthrough Examples

### 📝 Example 1: Sum of First 50 Natural Numbers (1 to 50)
* **Logic Breakdown:**
  1. `START`
  2. Initialize `SUM = 0`, `N = 0`
  3. Increment counter: `N = N + 1`
  4. Accumulate sum: `SUM = SUM + N`
  5. Check condition: `IS N = 50?`
     * **NO:** Loop back to Step 3 (`N = N + 1`)
     * **YES:** Proceed to Step 6
  6. Output result: `PRINT SUM`
  7. `END`

* **Equivalent Pseudocode:**
```text
SUM = 0
N = 0
REPEAT
    N = N + 1
    SUM = SUM + N
UNTIL N = 50
PRINT SUM
```

---

### 📝 Example 2: Find the Largest of Three Numbers (A, B, C)
* **Logic Breakdown:**
  1. `START`
  2. `READ A, B, C`
  3. Decision: `IS A > B?`
     * **YES:** Check `IS A > C?`
       * *YES:* `PRINT A` $ightarrow$ `END`
       * *NO:* `PRINT C` $ightarrow$ `END`
     * **NO:** Check `IS B > C?`
       * *YES:* `PRINT B` $ightarrow$ `END`
       * *NO:* `PRINT C` $ightarrow$ `END`
  4. `END`

* **Equivalent Pseudocode:**
```text
READ A, B, C
IF A > B THEN
    IF A > C THEN
        PRINT A
    ELSE
        PRINT C
    END IF
ELSE
    IF B > C THEN
        PRINT B
    ELSE
        PRINT C
    END IF
END IF
```

---

### 📝 Example 3: Sum All Even Numbers Between 1 and 20 (Repeat Loop with Null Else)
* **Logic Breakdown:**
  1. `START`
  2. Initialize `sum = 0`, `count = 1`
  3. Decision: `IS count EVEN?`
     * **TRUE:** `sum = sum + count` $ightarrow$ Proceed to Step 4
     * **FALSE:** *(Null Else / Do Nothing)* $ightarrow$ Proceed directly to Step 4
  4. Increment counter: `count = count + 1`
  5. Decision: `IS count > 20?`
     * **FALSE:** Loop back to Step 3 (`IS count EVEN?`)
     * **TRUE:** Proceed to Step 6
  6. Output result: `DISPLAY sum`
  7. `STOP`

* **Equivalent Pseudocode:**
```text
sum = 0
count = 1
REPEAT
    IF count is even THEN
        sum = sum + count
    END IF
    count = count + 1
UNTIL count > 20
DISPLAY sum
```