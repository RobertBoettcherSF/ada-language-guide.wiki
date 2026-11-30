# Ada Syntax Deep Dive

> *Ada’s syntax is designed for **clarity, safety, and maintainability**. Unlike many languages that prioritize brevity or flexibility, Ada enforces **explicit declarations, strong typing, and structured blocks** to prevent errors and improve readability. This guide explores Ada’s syntax in depth, from basic structure to advanced features, with a focus on helping LLMs and developers write correct, idiomatic Ada code.*

---

## 🎯 **Syntax Philosophy**

Ada’s syntax is guided by **four core principles**:

1. **Readability:** Code should be **easy to read and understand** (e.g., English-like keywords like `if ... then`, `loop ... end loop`).
2. **Safety:** The language **prevents errors** at compile-time and runtime (e.g., type mismatches, array bounds violations).
3. **Explicitness:** Everything must be **declared and initialized** explicitly (e.g., no implicit conversions, no default initialization).
4. **Structure:** Code is organized into **blocks, packages, and tasks** to enforce modularity and maintainability.

**Key Takeaways:**

- Ada is **case-insensitive** (e.g., `Put_Line` = `put_line`).
- **Semicolons (`;`)** terminate all statements.
- **`end` labels** close all blocks (e.g., `end if;`, `end loop;`).
- **Comments** use `--` (single-line) or `/* */` (multi-line).

---

## 📜 **Basic Structure**

### **1. Program Structure**

Every Ada program consists of:

1. **Context Clauses:** `with` statements to import packages.
2. **Declarations:** Types, variables, subprograms, etc.
3. **Statements:** Executable code (e.g., assignments, loops, conditionals).

#### **Minimal Ada Program**

```ada
-- Context clause (imports)
with Ada.Text_IO; use Ada.Text_IO;

-- Procedure declaration (entry point)
procedure Hello is
   -- Declarations (none here)
begin
   -- Statements
   Put_Line("Hello, Ada!");
end Hello;
```

**Key Points:**

- The **entry point** is a **procedure** (not a function).
- `with` clauses **must** appear at the **beginning** of the file.
- `use` clauses **bring names into scope** (e.g., `Put_Line` instead of `Ada.Text_IO.Put_Line`).

---

### **2. Identifiers and Reserved Words**

#### **Identifiers**

- **Rules:**
  - Start with a **letter** or \*\*underscore (`_`).
  - Contain **letters, digits, or underscores**.
  - **Case-insensitive** (e.g., `Counter` = `counter` = `COUNTER`).
  - **No limit** on length (but practical limits apply).
- **Examples:**
  ```ada
  X: Integer;          -- Valid
  My_Variable: Float;  -- Valid
  123ABC: Integer;    -- ❌ Invalid (starts with digit)
  My Variable: Integer; -- ❌ Invalid (space)
  ```

#### **Reserved Words**

Ada has **\~70 reserved words** that **cannot** be used as identifiers. Examples:

```ada
-- Control structures
if, then, else, elsif, case, when, others, loop, exit, while

-- Declarations
procedure, function, type, package, task, protected, generic, is, begin, end

-- Types and values (Integer, Float, Boolean, True, False are NOT reserved)
null, new, access, in, out, range, record, array

-- Others
with, use, renames, exception, raise, pragma, private, limited, abstract
```

---

## 📝 **Declarations**

Ada **requires explicit declarations** for all entities (variables, types, subprograms, etc.). Declarations can appear in:

- **Packages**
- **Procedures/Functions**
- **Tasks**
- **Blocks** (e.g., inside `begin ... end`)

---

### **1. Variable Declarations**

#### **Basic Syntax**

```ada
Variable_Name: Type := Initial_Value;
```

#### **Examples**

```ada
-- Single variable
X: Integer;

-- Initialized variable
Y: Integer := 42;

-- Multiple variables of the same type
A, B, C: Integer := 0;

-- Constant (use 'constant' keyword)
Pi: constant Float := 3.14159;
```

**Key Points:**

- Variables **must** be declared before use.
- **Initialization is optional** but **highly recommended** (uninitialized variables can lead to undefined behavior).
- **`constant`** ensures the value cannot be changed.

---

### **2. Type Declarations**

Ada’s **strong typing** allows you to define custom types for clarity and safety.

#### **Basic Types**

```ada
-- Integer type with range
type Day_Of_Month is range 1 .. 31;

-- Floating-point type
type Temperature is digits 6 range -273.15 .. 1000.0;

-- Enumeration type
type Color is (Red, Green, Blue);

-- Boolean type
type Flag is (Success, Failure);
```

#### **Composite Types**

```ada
-- Array type
type Vector is array(1 .. 10) of Float;

-- Record type (similar to struct in C)
type Point is record
   X: Float;
   Y: Float;
end record;

-- Access type (similar to pointer in C++)
type Int_Ptr is access Integer;
```

#### **Derived Types**

```ada
-- Derived from Integer
type Counter is new Integer;

-- Derived with range
type Positive_Counter is new Integer range 1 .. 1000;
```

**Key Points:**

- **Range constraints** are checked at **runtime** (e.g., `Day_Of_Month := 32;` raises `Constraint_Error`).
- **Enumeration types** are **strongly typed** (e.g., `Red` is not an `Integer`).
- **Derived types** are **distinct** from their parent types (e.g., `Counter` ≠ `Integer`).

---

### **3. Subprogram Declarations**

#### **Procedures**

Procedures **perform actions** and do **not** return a value.

```ada
-- Declaration
procedure Print_Square(X: Integer);

-- Definition
procedure Print_Square(X: Integer) is
   Result: Integer := X * X;
begin
   Put_Line(Integer'Image(Result));
end Print_Square;
```

#### **Functions**

Functions **return a value** and cannot modify their parameters.

```ada
-- Declaration
function Square(X: Integer) return Integer;

-- Definition
function Square(X: Integer) return Integer is
begin
   return X * X;
end Square;
```

#### **Parameters**

Ada supports **three parameter modes**:


| **Mode**     | **Symbol** | **Description**                    | **Example**                            |
| ------------ | ---------- | ---------------------------------- | -------------------------------------- |
| **`in`**     | `in`       | Read-only (default for functions). | `function Add(A, B: in Integer)`       |
| **`out`**    | `out`      | Write-only (must be assigned).     | `procedure Increment(X: out Integer)`  |
| **`in out`** | `in out`   | Read and write.                    | `procedure Swap(A, B: in out Integer)` |


**Example:**

```ada
procedure Swap(A, B: in out Integer) is
   Temp: Integer := A;
begin
   A := B;
   B := Temp;
end Swap;
```

**Key Points:**

- **Default mode** for procedure parameters is `in`.
- **Functions** can only use `in` parameters.
- **`out` parameters** must be **assigned** before the subprogram exits.

---

### **4. Package Declarations**

Packages **group related declarations** into modular units. They consist of:

1. **Specification (`.ads`):** Declares what the package provides.
2. **Body (`.adb`):** Implements the declarations.

#### **Package Specification**

```ada
-- math_utils.ads
package Math_Utils is
   -- Type declarations
   type Complex is record
      Real: Float;
      Imaginary: Float;
   end record;
   
   -- Subprogram declarations
   function Add(A, B: Complex) return Complex;
   function Multiply(A, B: Complex) return Complex;
   
   -- Exception declarations
   Invalid_Input: exception;
end Math_Utils;
```

#### **Package Body**

```ada
-- math_utils.adb
package body Math_Utils is
   function Add(A, B: Complex) return Complex is
   begin
      return (A.Real + B.Real, A.Imaginary + B.Imaginary);
   end Add;
   
   function Multiply(A, B: Complex) return Complex is
   begin
      return (A.Real * B.Real - A.Imaginary * B.Imaginary,
              A.Real * B.Imaginary + A.Imaginary * B.Real);
   end Multiply;
end Math_Utils;
```

**Key Points:**

- **Specifications** define the **public interface** of the package.
- **Bodies** contain the **implementation** of the declarations.
- **Private declarations** (in the specification) are **only visible within the package**.

---

## 🔄 **Statements**

Ada statements are **executed sequentially** and must end with a **semicolon (`;`)**.

---

### **1. Assignment Statements**

```ada
-- Simple assignment
X := 42;

-- Multiple assignments
A := 1; B := 2; C := 3;

-- Assignment with type conversion
X: Integer := Integer(Float_Value);
```

**Key Points:**

- **`:=`** is the assignment operator (not `=`).
- **Type conversions** must be **explicit** (e.g., `Integer(Float_Value)`).

---

### **2. Conditional Statements (`if`)**

#### **Basic `if`**

```ada
if Condition then
   -- Statements executed if Condition is True
   Put_Line("Condition is true");
end if;
```

#### **`if-else`**

```ada
if Condition then
   Put_Line("Condition is true");
else
   Put_Line("Condition is false");
end if;
```

#### **`if-elsif-else`**

```ada
if X > 0 then
   Put_Line("Positive");
elsif X < 0 then
   Put_Line("Negative");
else
   Put_Line("Zero");
end if;
```

**Key Points:**

- **`elsif`** (not `else if`).
- **`end if;`** is required.
- **Conditions** must be of type `Boolean`.

---

### **3. Case Statements (`case`)**

The `case` statement **must be exhaustive** (all possible values must be handled).

#### **Basic `case`**

```ada
case Choice is
   when 'A' =>
      Put_Line("You chose A");
   when 'B' =>
      Put_Line("You chose B");
   when others =>
      Put_Line("Invalid choice");
end case;
```

#### **Multiple Choices**

```ada
case Day is
   when Monday | Tuesday | Wednesday | Thursday | Friday =>
      Put_Line("Weekday");
   when Saturday | Sunday =>
      Put_Line("Weekend");
end case;
```

#### **Ranges in `case`**

```ada
type Age_Group is range 0 .. 120;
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
- **Ranges** can be used for numeric types.
- **Multiple values** can be separated with `|`.

---

### **4. Loop Statements**

#### **Basic `loop`**

```ada
loop
   Put_Line("Infinite loop!");
end loop;
```

#### **`loop` with `exit`**

```ada
loop
   Put_Line("Enter a number (0 to quit): ");
   Get(X);
   exit when X = 0;
   Put_Line("You entered: " & Integer'Image(X));
end loop;
```

#### **`for` Loop**

```ada
-- Count from 1 to 10
for I in 1 .. 10 loop
   Put_Line(Integer'Image(I));
end loop;

-- Iterate in reverse
for I in reverse 1 .. 10 loop
   Put_Line(Integer'Image(I));
end loop;

-- Iterate over an array
for I in My_Array'Range loop
   Put_Line(Integer'Image(My_Array(I)));
end loop;
```

#### **`while` Loop**

```ada
while X < 10 loop
   X := X + 1;
end loop;
```

**Key Points:**

- **`exit`** can be used with a **condition** (`exit when Condition;`) or **unconditionally** (`exit;`).
- **`for` loops** iterate over **ranges** or **array indices**.
- **`while` loops** check the condition **before** each iteration.

---

### **5. `return` Statements**

Used in **functions** to return a value.

```ada
function Square(X: Integer) return Integer is
begin
   return X * X;
end Square;
```

**Key Points:**

- **`return`** is only valid in **functions** (not procedures).
- The **returned value** must match the **function’s return type**.

---

### **6. `null` Statements**

The `null` statement is a **no-op** (does nothing). It is useful as a placeholder.

```ada
if Condition then
   Do_Something;
else
   null;  -- No action
end if;
```

---

### **7. `raise` Statements**

Used to **raise exceptions**.

```ada
-- Declare an exception
My_Error: exception;

-- Raise the exception
if X < 0 then
   raise My_Error;
end if;
```

---

## 🏷 **Types**

Ada’s **type system** is **strong and static**, meaning types are checked at compile-time and cannot be implicitly converted.

---

### **1. Scalar Types**

#### **Integer Types**

```ada
-- Signed integers
type My_Int is range -100 .. 100;

-- Unsigned integers (modular)
type Byte is mod 256;
```

#### **Floating-Point Types**

```ada
-- Standard floating-point
type My_Float is digits 6;  -- ~6 decimal digits of precision

-- Floating-point with range
type Temperature is digits 6 range -273.15 .. 1000.0;
```

#### **Enumeration Types**

```ada
type Day is (Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday);

-- Enumeration with custom values
type Status is (Off, On, Error) with Size => 2;  -- Uses 2 bits
```

#### **Boolean Types**

```ada
type Flag is (Success, Failure);
```

**Key Points:**

- **Integer types** can have **ranges** (e.g., `1 .. 100`).
- **Floating-point types** specify **precision** (`digits`) and **range**.
- **Enumeration types** are **strongly typed** (e.g., `Monday` is not an `Integer`).

---

### **2. Composite Types**

#### **Arrays**

```ada
-- Fixed-length array
type Int_Array is array(1 .. 10) of Integer;

-- Unconstrained array (size determined at runtime)
type Flexible_Array is array(Integer range <>) of Integer;

-- Multidimensional array
type Matrix is array(1 .. 3, 1 .. 3) of Float;
```

**Example: Using Arrays**

```ada
-- Declare and initialize an array
A: Int_Array := (1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

-- Access array elements
A(1) := 42;

-- Iterate over an array
for I in A'Range loop
   Put_Line(Integer'Image(A(I)));
end loop;
```

**Key Points:**

- **Array bounds** are checked at **runtime**.
- **`A'Range`** returns the range of the array (e.g., `1 .. 10`).
- **`A'Length`** returns the length of the array.

---

#### **Records**

```ada
-- Simple record
type Point is record
   X: Float;
   Y: Float;
end record;

-- Record with default values
type Point is record
   X: Float := 0.0;
   Y: Float := 0.0;
end record;

-- Discriminated record (variant record)
type Shape_Kind is (Circle, Square, Triangle);
type Figure(Kind: Shape_Kind) is record
   case Kind is
      when Circle =>
         Radius: Float;
      when Square =>
         Side: Float;
      when Triangle =>
         A, B, C: Float;
   end case;
end record;
```

**Example: Using Records**

```ada
-- Declare a record
P: Point := (X => 1.0, Y => 2.0);

-- Access record fields
P.X := 3.0;
Put_Line("Y: " & Float'Image(P.Y));
```

**Key Points:**

- **Records** are similar to `struct` in C or `class` in Java.
- **Discriminated records** allow **variant types** (like unions in C or enums in Rust).
- **Default values** can be specified for fields.

---

### **3. Access Types (Pointers)**

Ada’s **access types** are similar to pointers in C/C++ but with **more safety features**.

```ada
-- Access type for Integer
type Int_Ptr is access Integer;
procedure Free is new Ada.Unchecked_Deallocation(Integer, Int_Ptr);

-- Declare a pointer
Ptr: Int_Ptr := new Integer'(42);  -- Allocate and initialize

-- Dereference the pointer
Put_Line(Integer'Image(Ptr.all));

-- Deallocate the pointer
Free(Ptr);
```

**Key Points:**

- **`new`** allocates memory on the **heap**.
- **`.all`** dereferences the pointer.
- **`Free`** deallocates the memory (prevents memory leaks).
- **No `null`:** Use `null` to represent an uninitialized pointer.

---

### **4. Private and Limited Types**

#### **Private Types**

Used to **hide the implementation** of a type.

```ada
package My_Package is
   type My_Type is private;
   function Create return My_Type;
   function Get_Value(X: My_Type) return Integer;
private
   type My_Type is new Integer;
end My_Package;

package body My_Package is
   function Create return My_Type is
   begin
      return 0;
   end Create;
   
   function Get_Value(X: My_Type) return Integer is
   begin
      return Integer(X);
   end Get_Value;
end My_Package;
```

**Key Points:**

- **Private types** hide the **implementation details** from users of the package.
- **Only the operations** declared in the public part are visible.

---

#### **Limited Types**

Used for types that **cannot be copied** (e.g., file types, task types).

```ada
package File_Manager is
   type File_Type is limited private;
   procedure Open(F: out File_Type; Name: String);
   procedure Close(F: in out File_Type);
private
   type File_Record;  -- completed in the package body
   type File_Type is access File_Record;
end File_Manager;
```

**Key Points:**

- **Limited types** cannot be **assigned or copied** (e.g., `F1 := F2;` is invalid).
- Used for **resources** like files, tasks, or protected objects.

---

### **5. Tagged Types (OOP)**

Ada supports **object-oriented programming** via **tagged types**.

```ada
-- Tagged type (base class)
type Shape is abstract tagged null record;
type Shape_Ptr is access Shape'Class;

-- Derived types (subclasses)
type Circle is new Shape with record
   Radius: Float;
end record;

type Square is new Shape with record
   Side: Float;
end record;

-- Class-wide type (can hold any Shape or derived type)
S: Shape_Ptr := new Circle'(Radius => 5.0);
```

**Example: Polymorphism**

```ada
-- Primitive operation (virtual function); declare it in the package spec
-- right after type Shape, before Circle and Square are derived
function Area(S: Shape) return Float is abstract;

-- Override for Circle
function Area(S: Circle) return Float is
begin
   return 3.14159 * S.Radius ** 2;
end Area;

-- Override for Square
function Area(S: Square) return Float is
begin
   return S.Side ** 2;
end Area;

-- Dispatching call
S: Shape_Ptr := new Circle'(Radius => 5.0);
Put_Line("Area: " & Float'Image(Area(S.all)));
```

**Key Points:**

- **Tagged types** enable **OOP** in Ada.
- **`'Class`** is used for **class-wide types** (e.g., `Shape'Class`).
- **Primitive operations** can be **overridden** in derived types.
- **Abstract operations** must be overridden in derived types.

---

## 🔄 **Advanced Syntax**

---

### **1. Generics**

Generics allow you to write **type-agnostic** code.

#### **Generic Subprograms**

```ada
-- Generic function to swap two values
generic
   type T is private;
procedure Swap(X, Y: in out T);

-- Implementation
procedure Swap(X, Y: in out T) is
   Temp: T := X;
begin
   X := Y;
   Y := Temp;
end Swap;

-- Instantiate for Integer
procedure Swap_Int is new Swap(T => Integer);
```

#### **Generic Packages**

```ada
-- Generic package for a stack
generic
   type Item is private;
   Max: Integer;
package Stack is
   procedure Push(E: Item);
   procedure Pop(E: out Item);
end Stack;

-- Instantiate for Integer with Max = 100
package Int_Stack is new Stack(Item => Integer, Max => 100);
```

**Key Points:**

- **`generic`** declares a template.
- **`new`** instantiates the template for specific types.
- **`type T is private`** allows the generic to work with **any type**.

---

### **2. Exceptions**

Ada uses **exceptions** for error handling.

#### **Declaring Exceptions**

```ada
-- Declare an exception
My_Error: exception;
```

#### **Raising Exceptions**

```ada
if X < 0 then
   raise My_Error;
end if;
```

#### **Handling Exceptions**

```ada
begin
   -- Code that may raise an exception
   Open_File(F, "data.txt");
exception
   when My_Error =>
      Put_Line("Error: Invalid input!");
   when others =>
      Put_Line("Unknown error occurred.");
end;
```

**Key Points:**

- **`raise`** throws an exception.
- **`exception`** blocks handle exceptions.
- **`when others =>`** catches all unhandled exceptions.

---

### **3. Tasking**

Ada’s **tasking model** supports **concurrent programming**.

#### **Declaring Tasks**

```ada
-- Single task
task My_Task;

-- Task type
task type Worker;
```

#### **Task Body**

```ada
task body My_Task is
begin
   Put_Line("Task running!");
end My_Task;
```

#### **Entries and Accept Statements**

```ada
task type Printer is
   entry Print(Message: String);
end Printer;

task body Printer is
begin
   loop
      accept Print(Message: String) do
         Put_Line("Printing: " & Message);
      end Print;
   end loop;
end Printer;
```

#### **Calling Entries**

```ada
P: Printer;
P.Print("Hello, Ada!");
```

**Key Points:**

- **Tasks** run **concurrently** with the main program.
- **Entries** are **synchronization points** for task communication.
- **`accept`** statements **receive** entry calls.

---

### **4. Protected Objects**

Protected objects provide **thread-safe access** to shared data.

```ada
protected type Counter is
   procedure Increment;
   function Get return Integer;
private
   Value: Integer := 0;
end Counter;

protected body Counter is
   procedure Increment is
   begin
      Value := Value + 1;
   end Increment;
   
   function Get return Integer is
   begin
      return Value;
   end Get;
end Counter;
```

**Key Points:**

- **Protected objects** ensure **thread-safe** access to shared data.
- **Procedures** inside protected objects **automatically synchronize** access.

---

### **5. Pragmas**

Pragmas provide **compiler directives** for optimization, warnings, and other controls.

#### **Common Pragmas**

```ada
-- Suppress warnings for unused variables
pragma Warnings(Off, "*unused variable*");

-- Optimize for speed
pragma Optimize(Time);

-- Assert a condition at runtime
pragma Assert(Condition, "Message");

-- Restrict to Ravenscar Profile (for real-time systems;
-- a configuration pragma: put it in gnat.adc or before the unit)
pragma Profile(Ravenscar);
```

**Key Points:**

- **Pragmas** are **compiler-specific** but widely supported.
- **`Assert`** checks conditions at runtime (can be disabled in production).

---

### **6. Attributes**

Attributes provide **metadata** about types, objects, and subprograms.

#### **Common Attributes**


| **Attribute** | **Description**                   | **Example**                         |
| ------------- | --------------------------------- | ----------------------------------- |
| **`'First`**  | First index of an array or type.  | `A'First` (e.g., `1` for `1 .. 10`) |
| **`'Last`**   | Last index of an array or type.   | `A'Last` (e.g., `10` for `1 .. 10`) |
| **`'Length`** | Length of an array or type.       | `A'Length` (e.g., `10`)             |
| **`'Range`**  | Range of an array or type.        | `A'Range` (e.g., `1 .. 10`)         |
| **`'Image`**  | String representation of a value. | `Integer'Image(42)` (e.g., `" 42"`) |
| **`'Value`**  | Converts a string to a value.     | `Integer'Value("42")` (e.g., `42`)  |
| **`'Size`**   | Size in bits of a type.           | `Integer'Size` (e.g., `32`)         |
| **`'Base`**   | Base type of a derived type.      | `My_Int'Base` (e.g., `Integer`)     |


**Example:**

```ada
A: array(1 .. 10) of Integer;
Put_Line("First index: " & Integer'Image(A'First));
Put_Line("Last index: " & Integer'Image(A'Last));
Put_Line("Length: " & Integer'Image(A'Length));
```

---

## 🤖 **LLM-Specific Considerations**

LLMs often struggle with Ada’s **strict syntax** and **unique features**. Here’s how to avoid common mistakes:

---

### **1. Always Include `end` Labels**

LLMs often **forget** to close blocks with `end` labels.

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

### **2. Use Semicolons**

LLMs often **omit semicolons** at the end of statements.

#### **❌ LLM Mistake**

```ada
X: Integer := 5  -- Missing semicolon
```

#### **✅ Correct**

```ada
X: Integer := 5;  -- Semicolon required
```

---

### **3. Initialize All Variables**

LLMs often **assume** variables are automatically initialized (unlike Ada).

#### **❌ LLM Mistake**

```ada
X: Integer;  -- Uninitialized
Y := X + 1;  -- Undefined behavior
```

#### **✅ Correct**

```ada
X: Integer := 0;  -- Explicit initialization
Y := X + 1;
```

---

### **4. Use `=>` for Generic Instantiation**

LLMs often use **commas (`,`) instead of `=>`** in generic instantiations.

#### **❌ LLM Mistake**

```ada
procedure Swap_Int is new Swap(T, Integer);  -- Wrong: comma
```

#### **✅ Correct**

```ada
procedure Swap_Int is new Swap(T => Integer);  -- Correct: =>
```

---

### **5. Use `Integer'Image` for String Conversion**

LLMs often **forget** to convert numbers to strings for output.

#### **❌ LLM Mistake**

```ada
Put_Line("Value: " & X);  -- Error: Cannot concatenate String and Integer
```

#### **✅ Correct**

```ada
Put_Line("Value: " & Integer'Image(X));  -- Convert to String
```

---

### **6. Avoid Comma-Separated Initial Values**

LLMs often use **comma-separated initial values** in declarations (invalid in Ada).

#### **❌ LLM Mistake**

```ada
A, B: Integer := 5, 10;  -- Error: Comma not allowed
```

#### **✅ Correct**

```ada
A: Integer := 5;
B: Integer := 10;  -- Separate declarations
-- OR
A, B: Integer := 5;  -- One initial value, given to both A and B
```

---

### **7. Use `begin` in Subprograms**

LLMs often **forget** the `begin` keyword in subprograms.

#### **❌ LLM Mistake**

```ada
procedure My_Proc is
   Put_Line("Hello");  -- Missing: begin
end My_Proc;
```

#### **✅ Correct**

```ada
procedure My_Proc is
begin
   Put_Line("Hello");
end My_Proc;
```

---

### **8. Use `with` Clauses for All Packages**

LLMs often **forget** to import required packages.

#### **❌ LLM Mistake**

```ada
procedure Main is
begin
   Put_Line("Hello");  -- Error: Put_Line is undefined
end Main;
```

#### **✅ Correct**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
   Put_Line("Hello");
end Main;
```

---

## 📌 **Checklist for Ada Syntax**

Use this checklist to validate your Ada code:

### **Declarations**

- [ ] All variables are **declared** before use.
- [ ] All variables are **initialized** (or explicitly left uninitialized).
- [ ] All types are **explicitly declared**.
- [ ] All subprograms have **matching `begin`/`end` blocks**.

### **Statements**

- [ ] All statements end with **semicolons (`;`)**.
- [ ] All blocks have **matching `end` labels** (e.g., `end if;`, `end loop;`).
- [ ] All `case` statements are **exhaustive** (or use `when others =>`).

### **Types**

- [ ] All type conversions are **explicit** (e.g., `Integer(Float_Value)`).
- [ ] All array indices are **within bounds**.
- [ ] All enumeration values are **valid** for their type.

### **Subprograms**

- [ ] All subprograms have **`begin`/`end` blocks**.
- [ ] All `out` parameters are **assigned** before the subprogram exits.
- [ ] All generic instantiations use **`=>`** (not `,`).

### **Packages**

- [ ] All packages have **matching `.ads` and `.adb` files**.
- [ ] All `with` clauses are **included** for used packages.

### **Tasking**

- [ ] All tasks have **bodies** (`task body`).
- [ ] All `accept` statements include **`do` blocks**.
- [ ] All `select` statements include **`terminate` or `delay`** to avoid deadlocks.

---

## 📚 **Further Reading**

- [**Ada Reference Manual**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-TOC.html) – Official syntax and semantics.
- [**Ada for the C++/Java Developer**](https://learn.adacore.com/courses/ada_for_the_cpp_or_java_developer) – Syntax comparisons.
- [**Learn Ada: Syntax Overview**](https://learn.adacore.com/courses/learn_ada/chapters/02._Basic_Constructs.html) – Beginner-friendly syntax guide.
- [**Ada Style Guide**](https://www.adacore.com/uploads/books/html/Ada_Style_Guide.html) – Best practices for writing clean Ada.

---

## 🤝 **Contributing**

Found a mistake or have additional syntax insights? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls) to share your knowledge!