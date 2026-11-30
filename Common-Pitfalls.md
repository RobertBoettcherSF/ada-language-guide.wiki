# Common Pitfalls

> *Ada is a powerful language with strict rules designed for safety and reliability. However, its rigidity can lead to subtle mistakes—especially for LLMs and beginners. This guide highlights the most common pitfalls and how to avoid them.*

---

## 🎯 **Why Pitfalls Happen in Ada**

Ada’s design enforces **safety, clarity, and correctness**, but this often means:

- **Strict Syntax:** Missing semicolons, `end` labels, or `with` clauses can cause compilation errors.
- **Strong Typing:** Type mismatches or uninitialized variables are caught at compile-time or runtime.
- **Explicit Declarations:** Forgetting to declare types, ranges, or packages leads to errors.
- **Concurrency Rules:** Tasking and protected objects require precise synchronization.
- **LLM Limitations:** LLMs may overlook Ada’s unique features (e.g., `with` clauses, `end` labels, or tasking syntax).

This guide organizes pitfalls by **category**, with **examples of mistakes**, **fixes**, and **explanations**.

---

## 📝 **Syntax Pitfalls**

### **1. Missing Semicolons**

Ada **requires semicolons (`;`)** to terminate **all statements** (including declarations).

#### **❌ Pitfall**

```ada
X: Integer := 5  -- Missing semicolon
```

#### **✅ Fix**

```ada
X: Integer := 5;  -- Semicolon added
```

#### **Why It Matters**

- Ada treats missing semicolons as **syntax errors**.
- LLMs often omit semicolons in generated code.

---

### **2. Missing or Incorrect `end` Labels**

Every `begin`, `loop`, `if`, `case`, or `accept` block **must** have a matching `end` label.

#### **❌ Pitfall**

```ada
if Condition then
   Put_Line("True");
end  -- Missing "if"
```

#### **✅ Fix**

```ada
if Condition then
   Put_Line("True");
end if;  -- Correct label
```

#### **Why It Matters**

- Ada uses `end` labels to **explicitly close blocks**.
- LLMs may generate mismatched or missing labels.

---

### **3. Missing `with` Clauses**

Ada requires **explicit imports** for packages (e.g., `Ada.Text_IO`).

#### **❌ Pitfall**

```ada
procedure Main is
begin
   Put_Line("Hello");  -- Error: Put_Line is undefined
end Main;
```

#### **✅ Fix**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
   Put_Line("Hello");
end Main;
```

#### **Why It Matters**

- Ada does **not** automatically import packages.
- LLMs often forget to include `with` clauses.

---

### **4. Incorrect `use` Clauses**

The `use` clause allows direct access to a package’s contents, but it can **hide names** if overused.

#### **❌ Pitfall**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure Main is
begin
   Put_Line("Hello");  -- Which Put_Line? (Ada.Text_IO or Ada.Integer_Text_IO?)
end Main;
```

#### **✅ Fix**

```ada
with Ada.Text_IO;

procedure Main is
begin
   Ada.Text_IO.Put_Line("Hello");  -- Explicit package name
end Main;
```

#### **Why It Matters**

- `use` clauses can **ambiguate names** if multiple packages define the same subprogram.
- Prefer **explicit package names** for clarity.

---

## 🔤 **Type-Related Pitfalls**

### **1. Type Mismatches**

Ada enforces **strong typing**. Assigning a `Float` to an `Integer` (or vice versa) is **not allowed** without explicit conversion.

#### **❌ Pitfall**

```ada
X: Integer := 5;
Y: Float := 3.14;
X := Y;  -- Error: Type mismatch (Float to Integer)
```

#### **✅ Fix**

```ada
X: Integer := 5;
Y: Float := 3.14;
X := Integer(Y);  -- Explicit conversion
```

#### **Why It Matters**

- Ada **does not** implicitly convert between types.
- Use **explicit type conversions** (e.g., `Integer(Float_Value)`).

---

### **2. Uninitialized Variables**

Ada **does not** automatically initialize variables. Using an uninitialized variable leads to **undefined behavior**.

#### **❌ Pitfall**

```ada
X: Integer;  -- Uninitialized
Y := X + 1;  -- Undefined behavior
```

#### **✅ Fix**

```ada
X: Integer := 0;  -- Initialized
Y := X + 1;
```

#### **Why It Matters**

- Ada **requires explicit initialization** for safety.
- LLMs often assume default initialization (unlike Ada).

---

### **3. Range Violations**

Ada enforces **range constraints** at runtime. Assigning a value outside a type’s range raises `Constraint_Error`.

#### **❌ Pitfall**

```ada
type Day is range 1 .. 31;
D: Day := 32;  -- Error: Range violation
```

#### **✅ Fix**

```ada
type Day is range 1 .. 31;
D: Day := 15;  -- Valid range
```

#### **Why It Matters**

- Ada **checks ranges at runtime** for safety.
- Always ensure values are **within the defined range**.

---

### **4. Array Bounds Errors**

Ada enforces **array bounds** at runtime. Accessing an out-of-bounds index raises `Constraint_Error`.

#### **❌ Pitfall**

```ada
A: array(1 .. 10) of Integer;
A(11) := 5;  -- Error: Index out of bounds
```

#### **✅ Fix**

```ada
A: array(1 .. 10) of Integer;
A(10) := 5;  -- Valid index
```

#### **Why It Matters**

- Ada **does not** allow out-of-bounds access.
- Use **`A'Length`** or **`A'Range`** to check bounds dynamically.

---

### **5. Incorrect Type Declarations**

Ada requires **explicit type declarations**. Using undefined types leads to errors.

#### **❌ Pitfall**

```ada
X: My_Type := 5;  -- Error: My_Type is undefined
```

#### **✅ Fix**

```ada
type My_Type is range 1 .. 100;
X: My_Type := 5;  -- Valid type
```

#### **Why It Matters**

- Ada **requires all types to be declared** before use.
- LLMs may generate code with undefined types.

---

## 📦 **Package and Visibility Pitfalls**

### **1. Missing Package Bodies**

If a package has **subprograms**, it **must** have a body (`package body`).

#### **❌ Pitfall**

```ada
package Math_Utils is
   function Square(X: Integer) return Integer;
end Math_Utils;
-- Missing package body!
```

#### **✅ Fix**

```ada
package Math_Utils is
   function Square(X: Integer) return Integer;
end Math_Utils;

package body Math_Utils is
   function Square(X: Integer) return Integer is
   begin
      return X * X;
   end Square;
end Math_Utils;
```

#### **Why It Matters**

- Ada **separates specifications (`.ads`)** from **implementations (`.adb`)**.
- LLMs may forget to implement package bodies.

---

### **2. Circular Dependencies**

Ada **does not allow circular dependencies** between packages (e.g., `Package_A` depends on `Package_B`, which depends on `Package_A`).

#### **❌ Pitfall**

```ada
-- File: package_a.ads
with Package_B;
package Package_A is
   -- Uses Package_B
end Package_A;

-- File: package_b.ads
with Package_A;  -- Circular dependency!
package Package_B is
   -- Uses Package_A
end Package_B;
```

#### **✅ Fix**

- **Refactor** to remove circular dependencies (e.g., merge packages or use forward declarations).

#### **Why It Matters**

- Ada **enforces acyclic dependencies** for maintainability.
- LLMs may generate circular dependencies unintentionally.

---

## 🔄 **Control Flow Pitfalls**

### **1. Non-Exhaustive `case` Statements**

Ada requires `case` statements to **handle all possible values** of the type (or use `when others =>`).

#### **❌ Pitfall**

```ada
type Color is (Red, Green, Blue);
C: Color := Red;

case C is
   when Red => Put_Line("Red");
   when Green => Put_Line("Green");
end case;  -- Error: Missing Blue and others
```

#### **✅ Fix**

```ada
case C is
   when Red => Put_Line("Red");
   when Green => Put_Line("Green");
   when Blue => Put_Line("Blue");
end case;
-- or --
case C is
   when Red => Put_Line("Red");
   when Green => Put_Line("Green");
   when others => Put_Line("Other color");
end case;
```

#### **Why It Matters**

- Ada **enforces exhaustive checks** for safety.
- LLMs may omit cases, leading to compilation errors.

---

### **2. Infinite Loops Without Exits**

Ada loops **do not** have a built-in exit condition. Use `exit` or `select` with `terminate` to avoid infinite loops.

#### **❌ Pitfall**

```ada
loop
   Put_Line("Running forever...");
end loop;  -- Infinite loop!
```

#### **✅ Fix**

```ada
-- With exit condition
loop
   Put_Line("Running...");
   exit when Condition;
end loop;

-- With terminate (for tasks)
loop
   select
      accept Do_Something;
   or
      terminate;
   end select;
end loop;
```

#### **Why It Matters**

- Ada **does not** assume loop termination.
- Always include an **exit condition** or `terminate`.

---

### **3. Incorrect `exit` Conditions**

The `exit` statement **exits the innermost loop**. Use **labels** to exit outer loops.

#### **❌ Pitfall**

```ada
Outer_Loop:
   loop
      loop
         exit;  -- Only exits the inner loop
      end loop;
   end loop Outer_Loop;
```

#### **✅ Fix**

```ada
Outer_Loop:
   loop
      loop
         exit Outer_Loop when Condition;  -- Exits the outer loop
      end loop;
   end loop Outer_Loop;
```

#### **Why It Matters**

- Ada’s `exit` **only affects the current loop** by default.
- Use **loop labels** to exit nested loops.

---

## 🧵 **Tasking Pitfalls**

### **1. Missing Task Bodies**

Every task **must** have a body (`task body`).

#### **❌ Pitfall**

```ada
procedure Main is
   task My_Task;  -- Error: No body
begin
   null;
end Main;
```

#### **✅ Fix**

```ada
procedure Main is
   task My_Task;
   task body My_Task is
   begin
      Put_Line("Task running!");
   end My_Task;
begin
   null;
end Main;
```

#### **Why It Matters**

- Ada **requires task bodies** for implementation.
- LLMs often forget to define task bodies.

---

### **2. Deadlocks in Tasking**

Tasks can **deadlock** if they wait indefinitely for an entry call that never arrives.

#### **❌ Pitfall**

```ada
task body My_Task is
begin
   accept Start;  -- Blocks forever if Start is never called
end My_Task;
```

#### **✅ Fix**

```ada
task body My_Task is
begin
   select
      accept Start;
   or
      delay 5.0;  -- Timeout after 5 seconds
      Put_Line("Timeout: Start not called!");
   end select;
end My_Task;
```

#### **Why It Matters**

- Ada tasks **block** on `accept` statements by default.
- Use `select` with `delay` or `terminate` to avoid deadlocks.

---

### **3. Race Conditions with Shared Data**

Ada **does not allow** direct shared variable access between tasks. Use **protected objects** or **entries** instead.

#### **❌ Pitfall**

```ada
procedure Main is
   Shared_Counter: Integer := 0;
   
   task type Incrementer;
   task body Incrementer is
   begin
      Shared_Counter := Shared_Counter + 1;  -- Race condition!
   end Incrementer;
   
   I1, I2: Incrementer;
begin
   null;
end Main;
```

#### **✅ Fix**

```ada
procedure Main is
   protected type Counter is
      procedure Increment;
   private
      Value: Integer := 0;
   end Counter;
   
   protected body Counter is
      procedure Increment is
      begin
         Value := Value + 1;
      end Increment;
   end Counter;
   
   C: Counter;
   
   task type Incrementer;
   task body Incrementer is
   begin
      C.Increment;  -- Safe
   end Incrementer;
   
   I1, I2: Incrementer;
begin
   null;
end Main;
```

#### **Why It Matters**

- Ada **enforces synchronization** for shared data.
- Use **protected objects** to avoid race conditions.

---

### **4. Incorrect Entry Parameters**

Entry parameters, like subprogram parameters, **must** have a type; the mode (`in`, `out`, `in out`) defaults to `in` and is best written out.

#### **❌ Pitfall**

```ada
entry Add(X, Y);  -- Error: missing parameter type (the mode would default to in)
```

#### **✅ Fix**

```ada
entry Add(X, Y: in Integer; Result: out Integer);
```

#### **Why It Matters**

- Ada **requires explicit parameter modes** for entries.
- LLMs may omit modes, leading to errors.

---

## 📥 **I/O Pitfalls**

### **1. Missing `with` Clauses for I/O**

I/O operations require **explicit package imports** (e.g., `Ada.Text_IO`, `Ada.Integer_Text_IO`).

#### **❌ Pitfall**

```ada
procedure Main is
begin
   Put_Line("Hello");  -- Error: Put_Line is undefined
end Main;
```

#### **✅ Fix**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
   Put_Line("Hello");
end Main;
```

#### **Why It Matters**

- Ada **does not** automatically import I/O packages.
- LLMs often forget `with` clauses for I/O.

---

### **2. Unhandled I/O Exceptions**

I/O operations (e.g., `Get`) can raise exceptions (e.g., `Data_Error` for invalid input). **Always handle exceptions** for robustness.

#### **❌ Pitfall**

```ada
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure Main is
   X: Integer;
begin
   Get(X);  -- Crashes if input is not an integer
end Main;
```

#### **✅ Fix**

```ada
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Ada.Text_IO;         use Ada.Text_IO;

procedure Main is
   X: Integer;
begin
   Get(X);
exception
   when Data_Error =>
      Put_Line("Error: Invalid input. Please enter an integer.");
end Main;
```

#### **Why It Matters**

- Ada **raises exceptions** for invalid I/O (e.g., reading a string as an integer).
- Always **handle exceptions** for user input.

---

### **3. Formatted I/O Errors**

Ada’s formatted I/O (e.g., `Put` with `Fore`, `Aft`, `Exp`) requires **correct parameter types** and **valid formats**.

#### **❌ Pitfall**

```ada
with Ada.Float_Text_IO; use Ada.Float_Text_IO;

procedure Main is
   X: Float := 3.14159;
begin
   Put(Item => X, Aft => 5.0);  -- Error: Aft must be Integer
end Main;
```

#### **✅ Fix**

```ada
with Ada.Float_Text_IO; use Ada.Float_Text_IO;

procedure Main is
   X: Float := 3.14159;
begin
   Put(Item => X, Aft => 5);  -- Aft is Integer
end Main;
```

#### **Why It Matters**

- Ada’s **formatted I/O** requires **specific parameter types** (e.g., `Aft` must be `Integer`).
- LLMs may use incorrect types for formatting parameters.

---

## 🧩 **String Pitfalls**

### **1. Fixed-Length String Overflow**

Ada **fixed-length strings** (`String(1..N)`) **cannot** exceed their declared length.

#### **❌ Pitfall**

```ada
S: String(1 .. 5) := "Hello";
S := S & " Ada";  -- Error: Result exceeds 5 characters
```

#### **✅ Fix**

```ada
-- Use Unbounded_String for dynamic strings
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;

procedure Main is
   S: Unbounded_String := To_Unbounded_String("Hello");
begin
   S := S & " Ada";  -- No length restrictions
end Main;
```

#### **Why It Matters**

- Ada **enforces string length constraints** at runtime.
- Use **`Unbounded_String`** for dynamic strings.

---

### **2. Incorrect String Indexing**

Ada strings are **1-indexed** (not 0-indexed like C or Python).

#### **❌ Pitfall**

```ada
S: String := "Hello";
Put(S(0));  -- Error: Index out of bounds (Ada uses 1-based indexing)
```

#### **✅ Fix**

```ada
S: String := "Hello";
Put(S(1));  -- First character is at index 1
```

#### **Why It Matters**

- Ada **uses 1-based indexing** for strings and arrays.
- LLMs may assume 0-based indexing (common in other languages).

---

### **3. String Concatenation with `&`**

The `&` operator **requires both operands to be strings** (or convertible to strings).

#### **❌ Pitfall**

```ada
S: String := "Hello";
I: Integer := 42;
Result: String := S & I;  -- Error: Cannot concatenate String and Integer
```

#### **✅ Fix**

```ada
S: String := "Hello";
I: Integer := 42;
Result: String := S & Integer'Image(I);  -- Convert Integer to String
```

#### **Why It Matters**

- Ada **does not** implicitly convert non-strings to strings for concatenation.
- Use **`Integer'Image`**, **`Float'Image`**, etc., to convert numbers to strings.

---

## 🔄 **Overloading Pitfalls**

### **1. Ambiguous Overloaded Subprograms**

Ada allows **overloading** (multiple subprograms with the same name but different parameters), but LLMs may generate **ambiguous calls**.

#### **❌ Pitfall**

```ada
procedure Print(X: Integer);
procedure Print(X: Long_Integer);

procedure Main is
begin
   Print(5);  -- Ambiguous: Is 5 an Integer or a Long_Integer?
end Main;
```

#### **✅ Fix**

```ada
procedure Print_Integer(X: Integer);
procedure Print_Long(X: Long_Integer);

procedure Main is
begin
   Print_Integer(5);  -- Unambiguous
end Main;
```

#### **Why It Matters**

- Ada **resolves overloading** based on parameter types, but LLMs may generate ambiguous calls.
- Use **distinct names** for clarity.

---

## 🤖 **LLM-Specific Pitfalls**

### **1. Assuming Default Initialization**

LLMs often assume variables are **automatically initialized** (e.g., to `0` or `null`). Ada **does not** do this.

#### **❌ LLM Mistake**

```ada
X: Integer;  -- Uninitialized
Y := X + 1;  -- Undefined behavior
```

#### **✅ Fix**

```ada
X: Integer := 0;  -- Explicit initialization
Y := X + 1;
```

---

### **2. Omitting `end` Labels**

LLMs may forget to **label `end` statements** (e.g., `end if;`, `end loop;`).

#### **❌ LLM Mistake**

```ada
if Condition then
   Put_Line("True");
end  -- Missing "if"
```

#### **✅ Fix**

```ada
if Condition then
   Put_Line("True");
end if;  -- Correct label
```

---

### **3. Incorrect Tasking Syntax**

LLMs may generate **invalid tasking syntax** (e.g., missing `task body` or `accept` blocks).

#### **❌ LLM Mistake**

```ada
task My_Task;  -- Missing body
```

#### **✅ Fix**

```ada
task My_Task;
task body My_Task is
begin
   null;
end My_Task;
```

---

### **4. Forgetting `with` Clauses**

LLMs often **omit `with` clauses** for packages, leading to undefined subprogram errors.

#### **❌ LLM Mistake**

```ada
procedure Main is
begin
   Put_Line("Hello");  -- Error: Put_Line is undefined
end Main;
```

#### **✅ Fix**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
   Put_Line("Hello");
end Main;
```

---

### **5. Using `null` Incorrectly**

In Ada, `null` is the **empty statement** (a placeholder for empty blocks) and the value of an **empty access (pointer)**; it is **not** a value of `Integer` or other non-access types.

#### **❌ LLM Mistake**

```ada
X: Integer := null;  -- Error: null is not a value
```

#### **✅ Fix**

```ada
X: Integer := 0;  -- Use a valid value

-- null as a statement (valid)
if Condition then
   null;  -- No-op
end if;
```

---

## 🛠 **Debugging Tips**

### **1. Compile Frequently**

Ada’s **strong typing** and **static checks** catch many errors at compile-time. **Compile often** to catch mistakes early.

### **2. Use `-gnatw` for Warnings**

Enable **extra warnings** with GNAT to catch potential issues:

```bash
gnatmake -gnatw my_program.adb
```

### **3. Check Array Bounds**

Use **`A'Length`**, **`A'First`**, and **`A'Last`** to avoid bounds errors:

```ada
A: array(1 .. 10) of Integer;
for I in A'Range loop  -- Safe iteration
   Put_Line(Integer'Image(A(I)));
end loop;
```

### **4. Handle Exceptions**

Use `exception` blocks to **catch and debug** runtime errors:

```ada
begin
   -- Risky operation
   X := A / B;
exception
   when Constraint_Error =>
      Put_Line("Error: Division by zero!");
   when others =>
      Put_Line("Unknown error occurred.");
end;
```

### **5. Use Assertions**

Ada supports **assertions** (via `pragmas`) to catch logical errors:

```ada
procedure Divide(A, B: Integer; Result: out Integer) is
begin
   pragma Assert(B /= 0, "Denominator cannot be zero!");
   Result := A / B;
end Divide;
```

---

## 📌 **Checklist for Avoiding Pitfalls**

### **Syntax**

- [ ] All statements end with `;`.
- [ ] All blocks have matching `end` labels (e.g., `end if;`, `end loop;`).
- [ ] All `with` clauses are included for used packages.

### **Types**

- [ ] All variables are **initialized** upon declaration.
- [ ] All type conversions are **explicit** (e.g., `Integer(Float_Value)`).
- [ ] All array indices are **within bounds**.
- [ ] All `case` statements are **exhaustive** (or use `when others =>`).

### **Tasking**

- [ ] All tasks have **bodies** (`task body`).
- [ ] All `accept` statements include **`do` blocks**.
- [ ] All `select` statements include **`terminate` or `delay`** to avoid deadlocks.
- [ ] Shared data is **protected** (use protected objects or entries).

### **I/O**

- [ ] All I/O packages are **imported** (`with Ada.Text_IO`).
- [ ] All I/O operations **handle exceptions** (e.g., `Data_Error`).

### **Strings**

- [ ] Fixed-length strings are **not overflowed**.
- [ ] String concatenation uses **`&` with compatible types** (e.g., `Integer'Image`).

---

## 📚 **Further Reading**

- [**Ada Reference Manual: Errors and Exceptions**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-11-1.html) – Official guide to Ada’s error handling.
- [**AdaCore’s GNAT User’s Guide**](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn.html) – Compiler-specific tips and warnings.
- [**Learn Ada: Common Mistakes**](https://learn.adacore.com/) – Tutorials and examples for beginners.
- [**Ada Style Guide**](https://www.adacore.com/uploads/books/html/Ada_Style_Guide.html) – Best practices for writing clean Ada.

---

## 🤝 **Contributing**

Found a pitfall not covered here? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls) to add your insights!