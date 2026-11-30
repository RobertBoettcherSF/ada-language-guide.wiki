# Syntax Overview

> *Ada’s syntax is designed for clarity, safety, and readability. This guide covers the core syntax rules, structures, and conventions to help you write correct and maintainable Ada code—especially for LLMs.*

---

## 📌 **Basic Structure**

Ada programs are built from **declarations** and **statements**, organized into **packages**, **procedures**, **functions**, and **tasks**.

### **1. Program Structure**

Ada code is typically organized into **files** (`.adb` for implementations, `.ads` for specifications).

#### **Example: Minimal Ada Program**

```ada
-- File: hello.adb
with Ada.Text_IO; use Ada.Text_IO;  -- Import and use the Text_IO package

procedure Hello is  -- Main procedure
begin
   Put_Line("Hello, Ada!");  -- Print to standard output
end Hello;
```

- **`with` Clause:** Imports packages (e.g., `Ada.Text_IO` for input/output).
- **`use` Clause:** Allows direct access to the package’s contents (e.g., `Put_Line` instead of `Ada.Text_IO.Put_Line`).
- **`procedure`:** Defines an executable block of code.
- **`begin`/`end`:** Encloses the executable statements.

---

## 🔤 **Identifiers and Reserved Words**

### **Identifiers**

- Names for variables, types, procedures, etc.
- **Rules:**
  - Start with a **letter** (A-Z, a-z) or **underscore** (`_`).
  - Can contain letters, digits (0-9), or underscores.
  - **Case-insensitive** (e.g., `My_Var` = `my_var` = `MY_VAR`).
  - **No reserved words** (e.g., cannot use `if`, `loop`, `begin`).

#### **Examples**


| Valid Identifier | Invalid Identifier | Reason              |
| ---------------- | ------------------ | ------------------- |
| `Count`          | `1_Count`          | Starts with a digit |
| `Max_Value`      | `Max-Value`        | Contains a hyphen   |
| `_Temp`          | `for`              | Reserved word       |
| `User_Input`     | `User Input`       | Contains a space    |


### **Reserved Words**

Ada has **\~70 reserved words** (e.g., `if`, `then`, `else`, `loop`, `end`, `with`). These **cannot** be used as identifiers.

#### **Common Reserved Words**


| Category         | Words                                                                           |
| ---------------- | ------------------------------------------------------------------------------- |
| **Declarations** | `type`, `package`, `procedure`, `function`, `task`, `with`, `use`               |
| **Control Flow** | `if`, `then`, `else`, `elsif`, `case`, `loop`, `while`, `for`, `exit`, `return` |
| **Types**        | `Integer`, `Float`, `Boolean`, `String`, `array`, `record`, `access`            |
| **Exceptions**   | `exception`, `raise`, `when`, `others`                                          |
| **Concurrency**  | `task`, `synchronized`, `select`, `accept`, `delay`                             |


---

## 📦 **Declarations**

Ada requires **explicit declarations** for variables, types, and subprograms.

### **1. Variable Declarations**

- **Syntax:** `Variable_Name: Type [:= Initial_Value];`
- **Example:**
  ```ada
  -- Single variable
  Count: Integer := 0;
  
  -- Multiple variables of the same type
  X, Y, Z: Float := 0.0;
  
  -- Constants (use `constant`)
  Pi: constant Float := 3.14159;
  ```

### **2. Type Declarations**

Ada supports **strong typing** with custom types.

#### **Basic Types**

```ada
-- Integer type with a range
type Day_Of_Month is range 1 .. 31;

-- Floating-point type
type Temperature is digits 6 range -273.15 .. 1000.0;

-- Enumeration type
type Color is (Red, Green, Blue);

-- Boolean type
type Flag is (True, False);
```

#### **Composite Types**

```ada
-- Array type
type Vector is array (1 .. 10) of Integer;

-- Record type (similar to struct in C)
type Person is record
   Name: String(1 .. 50);
   Age: Integer;
end record;

-- Access type (pointer)
type Integer_Ptr is access Integer;
```

---

## 🔄 **Control Structures**

### **1. Conditional Statements**

#### **`if` Statement**

```ada
if Condition then
   -- Statements
elsif Other_Condition then
   -- Statements
else
   -- Statements
end if;
```

#### **Example:**

```ada
if Temperature > 100 then
   Put_Line("Warning: Overheating!");
elsif Temperature > 50 then
   Put_Line("Caution: High temperature.");
else
   Put_Line("Temperature is normal.");
end if;
```

#### **`case` Statement**

```ada
case Expression is
   when Choice_1 =>
      -- Statements
   when Choice_2 =>
      -- Statements
   when others =>
      -- Default case (optional)
end case;
```

#### **Example:**

```ada
case Today is
   when Monday | Tuesday | Wednesday | Thursday | Friday =>
      Put_Line("Weekday");
   when Saturday | Sunday =>
      Put_Line("Weekend");
   when others =>
      null;  -- No action (exhaustive check)
end case;
```

---

### **2. Loops**

#### **`while` Loop**

```ada
while Condition loop
   -- Statements
end loop;
```

#### **Example:**

```ada
while Counter < 10 loop
   Put_Line("Counter:" & Integer'Image(Counter));
   Counter := Counter + 1;
end loop;
```

#### **`for` Loop**

```ada
for Variable in [reverse] Range loop
   -- Statements
end loop;
```

#### **Example:**

```ada
-- Iterate from 1 to 10
for I in 1 .. 10 loop
   Put_Line("I:" & Integer'Image(I));
end loop;

-- Iterate in reverse
for I in reverse 1 .. 10 loop
   Put_Line("I:" & Integer'Image(I));
end loop;
```

#### **`loop` with `exit`**

```ada
loop
   -- Statements
   exit when Condition;  -- Exit condition
end loop;
```

#### **Example:**

```ada
loop
   Put_Line("Enter 'q' to quit:");
   Get_Line(Input, Length);
   exit when Input(1 .. Length) = "q";
end loop;
```

---

## ⚙️ **Subprograms**

Ada supports **procedures** (no return value) and **functions** (return a value).

### **1. Procedures**

- **Syntax:**
  ```ada
  procedure Procedure_Name(Parameters) is
     -- Declarations
  begin
     -- Statements
  end Procedure_Name;
  ```

#### **Example:**

```ada
procedure Print_Square(N: Integer) is
begin
   Put_Line("Square:" & Integer'Image(N * N));
end Print_Square;
```

### **2. Functions**

- **Syntax:**
  ```ada
  function Function_Name(Parameters) return Return_Type is
     -- Declarations
  begin
     -- Statements
     return Value;
  end Function_Name;
  ```

#### **Example:**

```ada
function Square(N: Integer) return Integer is
begin
   return N * N;
end Square;
```

### **3. Parameters**

Ada supports **three parameter modes**:


| Mode     | Description                       | Syntax Example          |
| -------- | --------------------------------- | ----------------------- |
| `in`     | Read-only (default for functions) | `N: in Integer`         |
| `out`    | Write-only                        | `Result: out Integer`   |
| `in out` | Read and write                    | `Value: in out Integer` |


#### **Example:**

```ada
-- Swap two integers (using in out parameters)
procedure Swap(A, B: in out Integer) is
   Temp: Integer := A;
begin
   A := B;
   B := Temp;
end Swap;
```

---

## 📦 **Packages**

Packages are Ada’s **modularization** mechanism, allowing you to group related declarations.

### **1. Package Specification (`.ads` file)**

- Declares **what** the package provides (types, variables, subprograms).
- **Syntax:**
  ```ada
  package Package_Name is
     -- Declarations (visible to users of the package)
  end Package_Name;
  ```

#### **Example:**

```ada
-- File: math_utils.ads
package Math_Utils is
   function Square(N: Integer) return Integer;
   function Cube(N: Integer) return Integer;
end Math_Utils;
```

### **2. Package Body (`.adb` file)**

- Implements **how** the package works.
- **Syntax:**
  ```ada
  package body Package_Name is
     -- Implementations of declared subprograms
  end Package_Name;
  ```

#### **Example:**

```ada
-- File: math_utils.adb
package body Math_Utils is
   function Square(N: Integer) return Integer is
   begin
      return N * N;
   end Square;

   function Cube(N: Integer) return Integer is
   begin
      return N * N * N;
   end Cube;
end Math_Utils;
```

### **3. Using Packages**

- **Import with `with`:**
  ```ada
  with Math_Utils; use Math_Utils;
  with Ada.Text_IO; use Ada.Text_IO;

  procedure Main is
  begin
     Put_Line("Square of 5:" & Integer'Image(Square(5)));
  end Main;
  ```

---

## 💬 **Comments**

Ada supports **single-line comments** only (no multi-line comments).

### **Syntax:**

```ada
-- This is a single-line comment
```

### **Example:**

```ada
-- Calculate the area of a circle
type Radius is range 0 .. 100;
type Area is digits 10;

function Calculate_Area(R: Radius) return Area is
   Pi: constant := 3.14159;
begin
   return Area(Pi * Float(R) ** 2);  -- Area = πr² (convert Float to Area)
end Calculate_Area;
```

---

## 🚨 **Common Pitfalls for LLMs**

LLMs often make these mistakes when generating Ada code. **Avoid these in your examples:**


| **Mistake**               | **Correct Approach**                                                                 | **Example**                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Missing `with` clauses    | Always include `with` for imported packages.                                         | `with Ada.Text_IO; use Ada.Text_IO;`                                                |
| Forgetting `;`            | Every statement **must** end with `;`.                                               | `X := 5;` (not `X := 5`)                                                            |
| Case sensitivity          | Ada is **case-insensitive**, but stick to `Lower_Case_With_Underscores` for clarity. | `Put_Line` (not `put_line` or `PUT_LINE`)                                           |
| Missing `end` labels      | Every `begin` must have a matching `end`.                                            | `end if;` (not just `end;`)                                                         |
| Incorrect parameter modes | Specify `in`, `out`, or `in out` for parameters.                                     | `procedure Swap(A, B: in out Integer);`                                             |
| Array bounds errors       | Ada enforces array bounds at runtime. Always define ranges correctly.                | `type Days is array (1 .. 31) of Integer;` (not `1 .. 30` for a month with 31 days) |
| Uninitialized variables   | Ada does **not** automatically initialize variables. Always initialize explicitly.   | `Count: Integer := 0;` (not `Count: Integer;`)                                      |


---

## 📝 **Best Practices for LLM-Friendly Ada**

1. **Be Explicit:**
  - Always declare types, ranges, and initial values.
  - Use named parameter associations for clarity.
    ```ada
    Print_Message(Message => "Hello", Priority => High);
    ```
2. **Use Descriptive Names:**
  - Avoid abbreviations (e.g., `Max_Temperature` &gt; `max_temp`).
  - Use underscores for multi-word names (e.g., `User_Input`).
3. **Comment Liberally:**
  - Explain **why** (not just what) in comments.
  - Example:
    ```ada
    -- Calculate factorial recursively (base case: 0! = 1)
    function Factorial(N: Natural) return Natural is
    begin
       if N = 0 then
          return 1;
       else
          return N * Factorial(N - 1);
       end if;
    end Factorial;
    ```
4. **Handle Exceptions:**
  - Use `exception` blocks to manage errors gracefully.
  - Example:
    ```ada
    begin
       -- Risky operation (e.g., division)
       Result := A / B;
    exception
       when Constraint_Error =>
          Put_Line("Error: Division by zero!");
    end;
    ```
5. **Avoid Overloading:**
  - LLMs struggle with overloaded subprograms. Use distinct names where possible.
6. **Use Standard Types:**
  - Prefer built-in types (e.g., `Natural`, `Integer`, `Float`) over custom types unless necessary.

---

## 📚 **Further Reading**

- [**Ada Reference Manual: Syntax Rules**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-2-1.html)
- [**Ada Style Guide**](https://www.adacore.com/uploads/books/html/Ada_Style_Guide.html)
- [**Learn Ada: Syntax Basics**](https://learn.adacore.com/courses/ada_for_the_cpp_or_java_developer/chapters/02._Ada_Basics.html)

---

## 🤝 **Contributing**

Found a mistake or want to add more examples? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls)!