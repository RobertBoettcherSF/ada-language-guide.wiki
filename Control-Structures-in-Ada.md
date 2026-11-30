# Control Structures in Ada

> *Ada’s control structures are designed for **clarity, safety, and explicitness**. Unlike languages that prioritize brevity (e.g., Python’s `if x:`) or flexibility (e.g., C’s `switch` fall-through), Ada enforces **structured, readable, and safe** control flow. This page dives deep into Ada’s control structures, from conditionals to loops, with a focus on writing **correct, maintainable, and LLM-friendly** code.*

---

## 🎯 **Overview**

Control structures in Ada **determine the flow of execution** in a program. They include:

1. **Conditional Statements:** `if`, `case`
2. **Loop Statements:** `loop`, `for`, `while`
3. **Exit Statements:** `exit`
4. **Return Statements:** `return`
5. **Goto Statements:** `goto` (rarely used, discouraged)
6. **Block Statements:** `declare`, `begin ... end`
7. **Exception Handling:** `exception`
8. **Tasking Structures:** `select`, `terminate`, `delay`

**Key Principles:**

- **Explicitness:** Every control structure has a **clear beginning and end** (e.g., `if ... then`, `end if;`).
- **Safety:** Ada’s control structures **prevent common errors** (e.g., exhaustive `case` statements, bounds-checked loops).
- **Readability:** Ada’s syntax is **English-like** (e.g., `if Condition then`, `loop ... end loop;`).

---

## 🔀 **Conditional Statements**

Conditional statements **execute different code paths** based on conditions.

---

### **1. `if` Statements**

The `if` statement **executes code based on a Boolean condition**.

#### **Basic `if`**

```ada
if Condition then
   -- Statements executed if Condition is True
   Put_Line("Condition is true");
end if;
```

**Example:**

```ada
if X > 0 then
   Put_Line("X is positive");
end if;
```

---

#### **`if-else`**

```ada
if Condition then
   -- Statements executed if Condition is True
   Put_Line("Condition is true");
else
   -- Statements executed if Condition is False
   Put_Line("Condition is false");
end if;
```

**Example:**

```ada
if X > 0 then
   Put_Line("X is positive");
else
   Put_Line("X is not positive");
end if;
```

---

#### **`if-elsif-else`**

Ada uses **`elsif`** (not `else if`) for multi-way branching.

```ada
if Condition1 then
   -- Statements executed if Condition1 is True
   Put_Line("Condition1 is true");
elsif Condition2 then
   -- Statements executed if Condition2 is True
   Put_Line("Condition2 is true");
else
   -- Statements executed if all conditions are False
   Put_Line("All conditions are false");
end if;
```

**Example:**

```ada
if X > 0 then
   Put_Line("X is positive");
elsif X < 0 then
   Put_Line("X is negative");
else
   Put_Line("X is zero");
end if;
```

**Key Points:**

- **`elsif`** (not `else if`).
- **`end if;`** is required.
- **Conditions** must be of type `Boolean`.

---

### **2. `case` Statements**

The `case` statement **selects one of many code paths** based on the value of an expression. It **must be exhaustive** (all possible values must be handled).

#### **Basic `case`**

```ada
case Expression is
   when Choice1 =>
      -- Statements executed if Expression = Choice1
      Put_Line("Choice1");
   when Choice2 =>
      -- Statements executed if Expression = Choice2
      Put_Line("Choice2");
   when others =>
      -- Statements executed if Expression does not match any choice
      Put_Line("Other choice");
end case;
```

**Example:**

```ada
type Day is (Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday);
Today: Day := Wednesday;

case Today is
   when Monday =>
      Put_Line("Start of the work week");
   when Friday =>
      Put_Line("TGIF!");
   when Saturday | Sunday =>
      Put_Line("Weekend!");
   when others =>
      Put_Line("Midweek");
end case;
```

---

#### **Multiple Choices**

Use **`|`** to separate multiple choices for the same branch.

```ada
case Choice is
   when 'A' | 'a' =>
      Put_Line("You chose A");
   when 'B' | 'b' =>
      Put_Line("You chose B");
   when others =>
      Put_Line("Invalid choice");
end case;
```

---

#### **Ranges in `case`**

Use **`..`** to specify ranges of values.

```ada
type Age_Group is range 0 .. 120;
Age: Age_Group := 25;

case Age is
   when 0 .. 12 =>
      Put_Line("Child");
   when 13 .. 19 =>
      Put_Line("Teen");
   when 20 .. 64 =>
      Put_Line("Adult");
   when 65 .. 120 =>
      Put_Line("Senior");
end case;
```

**Key Points:**

- **`when others =>`** is required if not all values are explicitly handled.
- **Ranges** can be used for numeric types (e.g., `1 .. 10`).
- **Multiple values** can be separated with `|`.
- **Exhaustive:** The `case` statement must cover all possible values of the expression’s type.

---

## 🔁 **Loop Statements**

Loop statements **repeat a block of code** while a condition holds or for a specified range.

---

### **1. Basic `loop`**

The **infinite loop** (must include an `exit` statement to terminate).

```ada
loop
   -- Statements executed repeatedly
   Put_Line("Looping...");
end loop;
```

**Example:**

```ada
loop
   Put_Line("Enter a number (0 to quit): ");
   Get(X);
   exit when X = 0;  -- Exit condition
   Put_Line("You entered: " & Integer'Image(X));
end loop;
```

---

### **2. `for` Loops**

The `for` loop **iterates over a range** or **array indices**.

#### **Iterate Over a Range**

```ada
-- Count from 1 to 10
for I in 1 .. 10 loop
   Put_Line(Integer'Image(I));
end loop;

-- Count in reverse
for I in reverse 1 .. 10 loop
   Put_Line(Integer'Image(I));
end loop;
```

#### **Iterate Over an Array**

```ada
A: array(1 .. 5) of Integer := (10, 20, 30, 40, 50);

-- Iterate using array range
for I in A'Range loop
   Put_Line(Integer'Image(A(I)));
end loop;
```

#### **Iterate Over a Type**

```ada
-- Iterate over all values of an enumeration type
for D in Day loop
   Put_Line(Day'Image(D));
end loop;
```

**Key Points:**

- **`for` loops** iterate over **ranges** or **array indices**.
- **`reverse`** reverses the iteration order.
- **`A'Range`** returns the range of the array (e.g., `1 .. 5`).

---

### **3. `while` Loops**

The `while` loop **repeats a block of code** while a condition is `True`.

```ada
while Condition loop
   -- Statements executed while Condition is True
   Put_Line("Condition is true");
end loop;
```

**Example:**

```ada
X: Integer := 1;
while X <= 10 loop
   Put_Line(Integer'Image(X));
   X := X + 1;
end loop;
```

**Key Points:**

- **Condition** is checked **before** each iteration.
- **`end loop;`** is required.

---

## 🚪 **Exit Statements**

The `exit` statement **terminates a loop** early.

### **Basic `exit`**

```ada
loop
   Put_Line("Enter a number (0 to quit): ");
   Get(X);
   exit when X = 0;  -- Exit when X equals 0
   Put_Line("You entered: " & Integer'Image(X));
end loop;
```

### **Unconditional `exit`**

```ada
loop
   Put_Line("Enter a number (negative to quit): ");
   Get(X);
   if X < 0 then
      exit;  -- Exit immediately
   end if;
   Put_Line("You entered: " & Integer'Image(X));
end loop;
```

### **`exit` with Label**

```ada
Outer_Loop:
loop
   for I in 1 .. 10 loop
      if I = 5 then
         exit Outer_Loop;  -- Exit the outer loop
      end if;
      Put_Line(Integer'Image(I));
   end loop;
end loop Outer_Loop;
```

**Key Points:**

- **`exit`** terminates the **innermost loop** by default.
- **`exit when Condition;`** exits if the condition is `True`.
- **Labels** can be used to exit **nested loops**.

---

## 🔙 **Return Statements**

The `return` statement **exits a function** and returns a value.

### **Basic `return`**

```ada
function Square(X: Integer) return Integer is
begin
   return X * X;
end Square;
```

### **`return` with Expression**

```ada
function Add(A, B: Integer) return Integer is
begin
   return A + B;  -- Return the result of the expression
end Add;
```

**Key Points:**

- **`return`** is only valid in **functions** (not procedures).
- The **returned value** must match the **function’s return type**.
- **`return`** immediately exits the function.

---

## 🏷 **Goto Statements**

The `goto` statement **jumps to a labeled statement**. **Use sparingly** (discouraged in favor of structured control flow).

```ada
procedure Example is
begin
   <<Start>>
   Put_Line("Start");
   
   goto Start;  -- Jump to the label "Start"
   
   Put_Line("This line is never executed");
end Example;
```

**Key Points:**

- **Labels** are declared with `<<Label>>`.
- **`goto`** can jump **forward or backward** in the same block.
- **Avoid `goto`** in favor of structured control flow (`if`, `loop`, `case`).

---

## 📦 **Block Statements**

Block statements **group declarations and statements** into a single unit.

### **`declare` Block**

```ada
declare
   -- Declarations (local to the block)
   X: Integer := 42;
begin
   -- Statements
   Put_Line(Integer'Image(X));
end;
```

### **`begin ... end` Block**

```ada
begin
   -- Statements
   Put_Line("Hello");
   Put_Line("World");
end;
```

**Key Points:**

- **`declare` blocks** allow **local declarations** (variables only visible within the block).
- **`begin ... end` blocks** group statements without declarations.

---

## ⚠️ **Exception Handling**

Exception handling **catches and recovers from runtime errors**.

### **Basic Exception Handling**

```ada
declare
   X: Integer;
begin
   -- Code that may raise an exception
   Put("Enter a number: ");
   Get(X);
exception
   when Constraint_Error =>
      Put_Line("Invalid input!");
   when others =>
      Put_Line("An unknown error occurred.");
end;
```

### **Reraising Exceptions**

```ada
exception
   when My_Error =>
      Put_Line("Error occurred, re-raising...");
      raise;  -- Re-raise the same exception
end;
```

### **Custom Exceptions**

```ada
-- Declare a custom exception
My_Error: exception;

-- Raise the exception
if X < 0 then
   raise My_Error with "X cannot be negative";
end if;
```

**Key Points:**

- **`exception`** blocks handle exceptions.
- **`when others =>`** catches all unhandled exceptions.
- **`raise`** throws an exception.
- **`raise ... with`** includes a custom error message.

---

## 🧵 **Tasking Control Structures**

Ada’s **tasking model** includes unique control structures for concurrency.

---

### **1. `select` Statements**

The `select` statement **waits for one of multiple entries** to be called.

#### **Basic `select`**

```ada
task body Server is
begin
   loop
      select
         accept Start;
         Put_Line("Server started");
      or
         accept Stop;
         Put_Line("Server stopped");
         exit;
      end select;
   end loop;
end Server;
```

#### **`select` with `else`**

```ada
select
   accept Start;
   Put_Line("Server started");
else
   Put_Line("No client called Start");
end select;
```

**Key Points:**

- **`select`** waits for one of the **entries** to be called.
- **`or`** separates alternatives.
- **`else`** executes if no entry is called immediately.

---

### **2. `terminate` Alternative**

The `terminate` alternative **exits the task** when all other tasks have completed.

```ada
task body Worker is
begin
   loop
      select
         accept Do_Work;
         Put_Line("Working...");
      or
         terminate;  -- Exit when no more work is available
      end select;
   end loop;
end Worker;
```

**Key Points:**

- **`terminate`** is used in **tasks** to exit when no more work is available.

---

### **3. `delay` Statements**

The `delay` statement **pauses execution** for a specified duration.

```ada
delay 1.0;  -- Delay for 1 second

-- Delay until a specific time
Next_Time: Ada.Calendar.Time := Ada.Calendar.Clock + 1.0;  -- 1 second from now
delay until Next_Time;
```

**Key Points:**

- **`delay X;`** pauses for `X` seconds.
- **`delay until T;`** pauses until time `T`.

---

## 🤖 **LLM-Specific Considerations**

LLMs often struggle with Ada’s **structured control flow**. Here’s how to avoid common mistakes:

---

### **1. Always Close Blocks with `end`**

LLMs often **forget** to close control structures with `end` labels.

#### **❌ LLM Mistake**

```ada
if Condition then
   Put_Line("True");
-- Missing: end if;
```

#### **✅ Correct**

```ada
if Condition then
   Put_Line("True");
end if;  -- Required
```

---

### **2. Use `elsif` (Not `else if`)**

LLMs often use **`else if`** (invalid in Ada) instead of **`elsif`**.

#### **❌ LLM Mistake**

```ada
if X > 0 then
   Put_Line("Positive");
else if X < 0 then  -- ❌ Invalid
   Put_Line("Negative");
end if;
```

#### **✅ Correct**

```ada
if X > 0 then
   Put_Line("Positive");
elsif X < 0 then  -- ✅ Correct
   Put_Line("Negative");
end if;
```

---

### **3. Make `case` Statements Exhaustive**

LLMs often **forget** to handle all possible values in `case` statements.

#### **❌ LLM Mistake**

```ada
case Day is
   when Monday =>
      Put_Line("Start of week");
   when Friday =>
      Put_Line("End of week");
-- Missing: when others =>
end case;
```

#### **✅ Correct**

```ada
case Day is
   when Monday =>
      Put_Line("Start of week");
   when Friday =>
      Put_Line("End of week");
   when others =>  -- ✅ Required for exhaustiveness
      Put_Line("Midweek");
end case;
```

---

### **4. Use `exit` to Terminate Loops**

LLMs often **forget** to include `exit` in infinite loops.

#### **❌ LLM Mistake**

```ada
loop
   Put_Line("Looping...");
-- Missing: exit condition
end loop;
```

#### **✅ Correct**

```ada
loop
   Put_Line("Looping...");
   exit when Done;  -- ✅ Required to exit
end loop;
```

---

### **5. Use `begin` in `if` and `loop` Blocks**

LLMs often **forget** the `begin` keyword in blocks with declarations.

#### **❌ LLM Mistake**

```ada
if Condition then
   declare
      X: Integer := 42;
   Put_Line(Integer'Image(X));  -- Missing: begin
end if;
```

#### **✅ Correct**

```ada
if Condition then
   declare
      X: Integer := 42;
   begin
      Put_Line(Integer'Image(X));
   end;
end if;
```

---

### **6. Use `when others =>` in `case` Statements**

LLMs often **omit** the `when others =>` alternative in `case` statements.

#### **❌ LLM Mistake**

```ada
case Choice is
   when 'A' =>
      Put_Line("A");
   when 'B' =>
      Put_Line("B");
-- Missing: when others =>
end case;
```

#### **✅ Correct**

```ada
case Choice is
   when 'A' =>
      Put_Line("A");
   when 'B' =>
      Put_Line("B");
   when others =>  -- ✅ Required
      Put_Line("Invalid choice");
end case;
```

---

### **7. Use `reverse` for Reverse Iteration**

LLMs often **assume** `for I in 10 .. 1` works (it doesn’t in Ada).

#### **❌ LLM Mistake**

```ada
for I in 10 .. 1 loop  -- ❌ Legal, but the range is empty: the loop runs zero times
   Put_Line(Integer'Image(I));
end loop;
```

#### **✅ Correct**

```ada
for I in reverse 1 .. 10 loop  -- ✅ Correct
   Put_Line(Integer'Image(I));
end loop;
```

---

## 📌 **Best Practices for Control Structures**

### **1. Use `elsif` for Multi-Way Branching**

- **✅ Do:**
  ```ada
  if X > 0 then
     Put_Line("Positive");
  elsif X < 0 then
     Put_Line("Negative");
  else
     Put_Line("Zero");
  end if;
  ```
- **❌ Don’t:** Use nested `if` statements (harder to read).

### **2. Make `case` Statements Exhaustive**

- **✅ Do:** Always include `when others =>` if not all values are handled.
- **❌ Don’t:** Omit `when others =>` (compile-time error).

### **3. Use `exit` for Loop Termination**

- **✅ Do:** Use `exit when Condition;` for clean loop termination.
- **❌ Don’t:** Rely on infinite loops without an exit condition.

### **4. Avoid `goto`**

- **✅ Do:** Use structured control flow (`if`, `loop`, `case`).
- **❌ Don’t:** Use `goto` (makes code harder to read and maintain).

### **5. Use `declare` Blocks for Local Variables**

- **✅ Do:** Use `declare` to limit variable scope.
  ```ada
  if Condition then
     declare
        Temp: Integer := 42;
     begin
        Put_Line(Integer'Image(Temp));
     end;
  end if;
  ```
- **❌ Don’t:** Declare variables at the procedure level if they’re only used in a small block.

### **6. Use `select` for Task Synchronization**

- **✅ Do:** Use `select` to wait for task entries or timeouts.
- **❌ Don’t:** Use busy-waiting loops (e.g., `while not Ready loop null; end loop;`).

### **7. Handle Exceptions Gracefully**

- **✅ Do:** Use `exception` blocks to catch and handle errors.
- **❌ Don’t:** Ignore exceptions (can lead to unpredictable behavior).

---

## 📊 **Control Structures Comparison**


| **Feature**            | **Ada**                               | **C/C++**                          | **Rust**                 | **Java**                           | **Python**                |
| ---------------------- | ------------------------------------- | ---------------------------------- | ------------------------ | ---------------------------------- | ------------------------- |
| **`if` Statement**     | `if C then ... end if;`               | `if (c) { ... }`                   | `if c { ... }`           | `if (c) { ... }`                   | `if c: ...`               |
| **`else if`**          | `elsif`                               | `else if`                          | `else if`                | `else if`                          | `elif`                    |
| **`case`/`switch`**    | Exhaustive, `when others =>` required | Fall-through, no exhaustiveness    | `match`, exhaustive      | `switch`, fall-through             | `match`, exhaustive       |
| **`for` Loop**         | `for I in 1 .. 10 loop ... end loop;` | `for (int i=0; i<10; i++) { ... }` | `for i in 0..10 { ... }` | `for (int i=0; i<10; i++) { ... }` | `for i in range(10): ...` |
| **`while` Loop**       | `while C loop ... end loop;`          | `while (c) { ... }`                | `while c { ... }`        | `while (c) { ... }`                | `while c: ...`            |
| **`exit`**             | `exit when C;` or `exit;`             | `break;`                           | `break;`                 | `break;`                           | `break`                   |
| **`return`**           | `return Value;` (functions only)      | `return value;`                    | `return value;`          | `return value;`                    | `return value`            |
| **`goto`**             | Supported (discouraged)               | Supported                          | Unsupported              | Unsupported                        | Unsupported               |
| **Exception Handling** | `exception when ... =>`               | `try/catch`                        | `Result<T, E>`, `unwrap` | `try/catch`                        | `try/except`              |


---

## 📚 **Further Reading**

- [**Ada Reference Manual: Statements**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-5.html) – Official guide to Ada’s statements.
- [**Ada Reference Manual: Control Structures**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-5-1.html) – Official guide to control structures.
- [**Learn Ada: Control Structures**](https://learn.adacore.com/courses/learn_ada/chapters/05._Control_Structures.html) – Beginner-friendly guide.
- [**Ada Style Guide: Control Structures**](https://www.adacore.com/uploads/books/html/Ada_Style_Guide.html#control-structures) – Best practices for writing clean control flow.

---

## 🤝 **Contributing**

Found a mistake or have additional insights on Ada’s control structures? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls) to share your knowledge!