# LLM-Friendly Ada

> *Ada’s strict syntax, strong typing, and unique features can challenge Large Language Models (LLMs). This guide helps you write Ada code that LLMs can generate, understand, and debug more reliably.*

---

## 🎯 Why Ada is Challenging for LLMs

Ada’s design prioritizes **safety, clarity, and correctness**, which often leads to:

- **Strict Syntax:** Missing semicolons, `end` labels, or `with` clauses can break compilation.
- **Strong Typing:** LLMs may infer incorrect types or overlook type constraints.
- **Verbose Declarations:** Ada requires explicit declarations for variables, types, and packages.
- **Unique Features:** Constructs like `tasking`, `generics`, and `contracts` are less common in other languages.
- **Case Insensitivity:** LLMs may inconsistently capitalize keywords (e.g., `Put_Line` vs. `put_line`).

This guide provides **practical tips** to make Ada code more **LLM-accessible** while maintaining its rigor.

---

## 🔍 Key Challenges for LLMs


| **Challenge**           | **Example of LLM Mistake**                    | **Why It Happens**                                   |
| ----------------------- | --------------------------------------------- | ---------------------------------------------------- |
| Missing `with` clauses  | `Put_Line("Hello");` (no `with Ada.Text_IO`)  | LLMs forget to import required packages.             |
| Incorrect `end` labels  | `end;` (instead of `end if;` or `end loop;`)  | LLMs may omit or mislabel block terminators.         |
| Type mismatches         | `X: Integer := 3.14;`                         | LLMs overlook Ada’s strong typing rules.             |
| Uninitialized variables | `Y: Integer;` (used without initialization)   | LLMs assume default initialization (unlike Ada).     |
| Array bounds errors     | `A(11) := 5;` for `A: array(1..10)`           | LLMs may ignore array bounds checks.                 |
| Overloaded subprograms  | Confusing `"+"` for custom vs. built-in types | LLMs struggle with Ada’s overloading resolution.     |
| Tasking syntax          | Incorrect `task` or `accept` blocks           | LLMs are less familiar with Ada’s concurrency model. |
| Exception handling      | Missing `exception` blocks                    | LLMs may not prioritize robustness.                  |


---

## ✅ Best Practices for LLM-Friendly Ada

### 1. Always Include `with` Clauses

**Problem:** LLMs often omit `with` clauses, leading to compilation errors.  
**Solution:** **Explicitly import all required packages** at the top of every file.

#### ❌ Bad (Missing `with`)

```ada
procedure Main is
begin
   Put_Line("Hello");  -- Error: Put_Line is undefined
end Main;
```

#### ✅ Good (Explicit `with`)

```ada
with Ada.Text_IO; use Ada.Text_IO;  -- Always include this for I/O

procedure Main is
begin
   Put_Line("Hello");
end Main;
```

#### Common Packages to Import


| **Package**           | **Purpose**                        | **Example Usage**            |
| --------------------- | ---------------------------------- | ---------------------------- |
| `Ada.Text_IO`         | Input/output (e.g., `Put_Line`)    | `Put_Line("Hello");`         |
| `Ada.Integer_Text_IO` | Read/write integers                | `Get(X);` (for `X: Integer`) |
| `Ada.Float_Text_IO`   | Read/write floats                  | `Get(Y);` (for `Y: Float`)   |
| `Ada.Containers`      | Generic containers (e.g., vectors) | `Vector.Append(42);`         |


---

### 2. Use Descriptive, Consistent Naming

**Problem:** LLMs may generate unclear or inconsistent names (e.g., `x` instead of `Counter`).  
**Solution:** Use **self-documenting names** with `Lower_Case_With_Underscores`.

#### ❌ Bad (Unclear Names)

```ada
function Calc(A: Integer; B: Integer) return Integer is
begin
   return A + B;
end Calc;
```

#### ✅ Good (Descriptive Names)

```ada
function Add_Two_Numbers(First_Addend: Integer; Second_Addend: Integer) return Integer is
begin
   return First_Addend + Second_Addend;
end Add_Two_Numbers;
```

#### Naming Conventions


| **Entity**           | **Convention**                                | **Example**         |
| -------------------- | --------------------------------------------- | ------------------- |
| Variables            | `lower_case_with_underscores`                 | `max_temperature`   |
| Constants            | `Lower_Case_With_Underscores` or `UPPER_CASE` | `PI` or `max_value` |
| Types                | `PascalCase` or `lower_case_with_underscores` | `Temperature_Range` |
| Procedures/Functions | `lower_case_with_underscores`                 | `calculate_average` |
| Packages             | `lower_case_with_underscores`                 | `math_utils`        |


---

### 3. Explicitly Declare Types and Ranges

**Problem:** LLMs may infer incorrect types or omit constraints.  
**Solution:** **Always declare types explicitly** and use **ranges** where applicable.

#### ❌ Bad (Implicit Types)

```ada
X := 5;  -- Error: Type of X is undefined
```

#### ✅ Good (Explicit Types)

```ada
X: Integer := 5;  -- Clear type and initialization
Y: constant Float := 3.14;
```

#### Use Ranges for Safety

```ada
-- Define a type for days in a month (1-31)
type Day_Of_Month is range 1 .. 31;
D: Day_Of_Month := 15;  -- Guaranteed to be valid
```

---

### 4. Initialize All Variables

**Problem:** Ada does **not** automatically initialize variables. LLMs may assume defaults.  
**Solution:** **Always initialize variables** upon declaration.

#### ❌ Bad (Uninitialized)

```ada
Count: Integer;  -- Uninitialized (undefined behavior)
```

#### ✅ Good (Initialized)

```ada
Count: Integer := 0;  -- Explicit initialization
```

---

### 5. Use Named Parameter Associations

**Problem:** LLMs may confuse the order of parameters in subprogram calls.  
**Solution:** Use **named parameter associations** for clarity.

#### ❌ Bad (Positional Parameters)

```ada
Print_Message("Hello", High);  -- Unclear which parameter is which
```

#### ✅ Good (Named Parameters)

```ada
Print_Message(
   Message  => "Hello",
   Priority => High
);  -- Clear and self-documenting
```

---

### 6. Add Comments for Non-Obvious Logic

**Problem:** LLMs may generate code without explanations, making it harder to debug.  
**Solution:** **Comment liberally**, especially for complex logic.

#### ❌ Bad (No Comments)

```ada
function Factorial(N: Natural) return Natural is
begin
   if N = 0 then
      return 1;
   else
      return N * Factorial(N - 1);
   end if;
end Factorial;
```

#### ✅ Good (Commented)

```ada
-- Calculate factorial recursively
-- Base case: 0! = 1
-- Recursive case: n! = n * (n-1)!
function Factorial(N: Natural) return Natural is
begin
   if N = 0 then
      return 1;  -- Base case
   else
      return N * Factorial(N - 1);  -- Recursive call
   end if;
end Factorial;
```

---

### 7. Handle Exceptions Explicitly

**Problem:** LLMs may omit error handling, leading to runtime crashes.  
**Solution:** **Use `exception` blocks** to catch and handle errors.

#### ❌ Bad (No Exception Handling)

```ada
procedure Divide(A, B: Integer) is
begin
   Put_Line(Integer'Image(A / B));  -- Crashes if B = 0
end Divide;
```

#### ✅ Good (With Exception Handling)

```ada
procedure Divide(A, B: Integer) is
begin
   Put_Line(Integer'Image(A / B));
exception
   when Constraint_Error =>
      Put_Line("Error: Division by zero!");
end Divide;
```

---

### 8. Avoid Overloading

**Problem:** LLMs struggle with overloaded subprograms (same name, different parameters).  
**Solution:** Use **distinct names** for subprograms with different purposes.

#### ❌ Bad (Overloaded Subprograms)

```ada
-- Overloaded "Print" for different types
procedure Print(X: Integer);
procedure Print(X: Float);
```

#### ✅ Good (Distinct Names)

```ada
procedure Print_Integer(X: Integer);
procedure Print_Float(X: Float);
```

---

### 9. Use `others` in `case` Statements

**Problem:** LLMs may forget to handle all cases in a `case` statement, leading to errors.  
**Solution:** Use `when others =>` to catch unhandled cases.

#### ❌ Bad (Non-Exhaustive `case`)

```ada
case Day is
   when Monday => Put_Line("Start of week");
   when Friday => Put_Line("End of week");
end case;  -- Error: Missing cases for Tuesday-Thursday, Saturday-Sunday
```

#### ✅ Good (Exhaustive `case`)

```ada
case Day is
   when Monday => Put_Line("Start of week");
   when Friday => Put_Line("End of week");
   when others => null;  -- Handle all other cases
end case;
```

---

### 10. Use `begin`/`end` Labels for Clarity

**Problem:** LLMs may generate mismatched or unclear block terminators.  
**Solution:** Use **descriptive labels** for `end` statements.

#### ❌ Bad (Unlabeled `end`)

```ada
if Condition then
   for I in 1 .. 10 loop
      -- Statements
   end;
end;  -- Unclear which block this ends
```

#### ✅ Good (Labeled `end`)

```ada
Main_Loop:
   for I in 1 .. 10 loop
      if Condition then
         -- Statements
      end if;  -- End of if
   end loop Main_Loop;  -- End of loop
```

---

## 🚫 Common LLM Mistakes and Fixes

### 1. Missing Semicolons

**LLM Mistake:**

```ada
X := 5  -- Missing semicolon
```

**Fix:**

```ada
X := 5;  -- Always end statements with ;
```

---

### 2. Incorrect `end` Labels

**LLM Mistake:**

```ada
if Condition then
   -- Statements
end;  -- Missing "if"
```

**Fix:**

```ada
if Condition then
   -- Statements
end if;  -- Correct label
```

---

### 3. Array Bounds Errors

**LLM Mistake:**

```ada
A: array(1 .. 10) of Integer;
A(11) := 5;  -- Out of bounds
```

**Fix:**

```ada
A: array(1 .. 10) of Integer;
A(10) := 5;  -- Valid index
```

---

### 4. Uninitialized Variables

**LLM Mistake:**

```ada
X: Integer;  -- Uninitialized
Y := X + 1;  -- Undefined behavior
```

**Fix:**

```ada
X: Integer := 0;  -- Initialized
Y := X + 1;
```

---

### 5. Incorrect Tasking Syntax

**LLM Mistake:**

```ada
task My_Task;  -- Missing body
```

**Fix:**

```ada
task My_Task;
task body My_Task is
begin
   -- Task logic
   null;
end My_Task;
```

---

### 6. Forgetting `use` Clauses

**LLM Mistake:**

```ada
with Ada.Text_IO;
Put_Line("Hello");  -- Error: Put_Line is not directly visible
```

**Fix:**

```ada
with Ada.Text_IO; use Ada.Text_IO;
Put_Line("Hello");  -- Now visible
```

---

## 📌 Checklist for LLM-Generated Ada Code

Use this checklist to **validate Ada code generated by LLMs**:

- [ ] All `with` clauses are included for imported packages.
- [ ] All variables are initialized upon declaration.
- [ ] All statements end with `;`.
- [ ] All `begin` blocks have matching `end` labels (e.g., `end if;`, `end loop;`).
- [ ] All `case` statements are exhaustive (use `when others =>` if needed).
- [ ] All array indices are within bounds.
- [ ] All types are explicitly declared (no implicit types).
- [ ] All subprogram parameters have modes (e.g., `in`, `out`, `in out`).
- [ ] All exceptions are handled (or explicitly ignored with `others`).
- [ ] Names are descriptive and consistent (e.g., `Lower_Case_With_Underscores`).

---

## 🤖 Prompting LLMs for Better Ada Code

If you’re **using an LLM to generate Ada code**, try these **prompting tips**:

### 1. Specify the Ada Version

> *"Write a function to divide two integers in **Ada 2012**, with **exception handling** for division by zero and overflow errors."*

### 2. Request Comments and Explanations

> *"Write a function in Ada to calculate the factorial of a number. Include **detailed comments** explaining each step and the reasoning behind your approach."*

### 3. Ask for Full Programs

> *"Write a **complete Ada program** (including `with` clauses and a `main` procedure) that reads a list of numbers from the user and prints their average."*

### 4. Request Exception Handling

> *"Write a procedure to reverse a string in Ada. Include **exception handling** for edge cases like empty strings or null inputs."*

### 5. Specify Style Guidelines

> \*"Write Ada code to sort an array of integers, with the following style rules:

1. Use `Lower_Case_With_Underscores` for names.
2. Initialize all variables.
3. Include comments for non-obvious logic.
4. Handle all edge cases (e.g., empty array)."\*

---

## 📚 Further Reading

- [**Ada Reference Manual (ARM)**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-0-5.html) – Official language specification.
- [**Ada Style Guide**](https://www.adacore.com/uploads/books/html/Ada_Style_Guide.html) – Best practices for readable Ada.
- [**Learn Ada: Common Mistakes**](https://learn.adacore.com/) – Tutorials and examples.
- [**GNAT User’s Guide**](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn.html) – Compiler-specific tips.

---

## 🤝 Contributing

Found a mistake or have additional tips for LLM-friendly Ada? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls)!