# Declarations, Types, and Subprograms

> *Ada’s power lies in its **explicit declarations, strong typing, and modular design**. This page dives deep into the three pillars of Ada programming: **declarations** (how to define entities), **types** (how to structure data), and **subprograms** (how to encapsulate logic). Mastering these concepts is key to writing safe, reliable, and maintainable Ada code.*

---

## 🎯 **Overview**

Ada enforces a **strict separation** between **declarations** (what exists) and **statements** (what happens). This design ensures:

- **Clarity:** Code is **self-documenting** because everything must be explicitly declared.
- **Safety:** The compiler can **catch errors** at compile-time (e.g., type mismatches, uninitialized variables).
- **Modularity:** Code is organized into **packages, types, and subprograms** for reusability.

**Key Principles:**

1. **Declarations** define **entities** (variables, types, subprograms, etc.).
2. **Types** define **data structures** and their valid operations.
3. **Subprograms** encapsulate **logic** (procedures and functions).

---

## 📝 **Declarations**

Declarations **introduce names** into the program. They can appear in:

- **Packages** (`.ads` or `.adb` files)
- **Subprograms** (procedures or functions)
- **Blocks** (e.g., inside `begin ... end`)
- **Tasks**
- **Protected objects**

### **1. Basic Declaration Syntax**

```ada
-- General form: Name: Type [:= Initial_Value];
Identifier: Type;
Identifier: Type := Initial_Value;
```

---

### **2. Variable Declarations**

#### **Single Variable**

```ada
X: Integer;  -- Uninitialized (not recommended)
Y: Integer := 42;  -- Initialized
```

#### **Multiple Variables**

```ada
-- Same type, separate declarations
A: Integer := 1;
B: Integer := 2;

-- Same type, single declaration (one initial value for both)
C, D: Integer := 0;

-- Different types
X: Integer := 1;
Y: Float := 3.14;
```

**Key Points:**

- **Initialization is optional** but **strongly recommended** (uninitialized variables can lead to undefined behavior).
- **Ada does not allow** comma-separated initial values in a single declaration (e.g., `A, B: Integer := 5, 10;` is invalid). Use **aggregates** or **separate declarations** instead.

---

### **3. Constant Declarations**

Constants are **immutable** and must be initialized at declaration.

```ada
-- Basic constant
Pi: constant Float := 3.14159;

-- Constant array
Days: constant array(1 .. 7) of String(1 .. 9) := 
   ("Monday   ", "Tuesday  ", "Wednesday", "Thursday ", 
    "Friday   ", "Saturday ", "Sunday   ");

-- Constant record
Origin: constant Point := (X => 0.0, Y => 0.0);
```

**Key Points:**

- **`constant`** keyword ensures the value cannot be changed.
- **Must be initialized** at declaration.

---

### **4. Type Declarations**

Types define **data structures** and their valid values/operations.

#### **Basic Syntax**

```ada
type Type_Name is Type_Definition;
```

#### **Examples**

```ada
-- Integer type with range
type Day_Of_Month is range 1 .. 31;

-- Floating-point type
type Temperature is digits 6 range -273.15 .. 1000.0;

-- Enumeration type
type Color is (Red, Green, Blue);

-- Record type
type Point is record
   X: Float;
   Y: Float;
end record;

-- Array type
type Vector is array(1 .. 10) of Float;
```

**Key Points:**

- **Type names** should be **descriptive** (e.g., `Day_Of_Month` instead of `Int1`).
- **Ranges** are checked at **runtime** (e.g., assigning `32` to a `Day_Of_Month` raises `Constraint_Error`).

---

### **5. Subprogram Declarations**

Subprograms are **procedures** (no return value) or **functions** (return a value).

#### **Procedure Declaration**

```ada
-- Declaration
procedure Procedure_Name(Parameters);

-- Definition
procedure Procedure_Name(Parameters) is
   -- Declarations
begin
   -- Statements
end Procedure_Name;
```

#### **Function Declaration**

```ada
-- Declaration
function Function_Name(Parameters) return Return_Type;

-- Definition
function Function_Name(Parameters) return Return_Type is
   -- Declarations
begin
   -- Statements
   return Value;
end Function_Name;
```

**Key Points:**

- **Procedures** perform actions (no `return` value).
- **Functions** return a value (must have `return`).
- **Parameter modes** (`in`, `out`, `in out`) specify how parameters are passed.

---

### **6. Package Declarations**

Packages **group related declarations** into modular units. They consist of:

1. **Specification (`.ads`):** Declares the **public interface**.
2. **Body (`.adb`):** Implements the **declarations**.

#### **Package Specification**

```ada
-- math_ops.ads
package Math_Ops is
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
end Math_Ops;
```

#### **Package Body**

```ada
-- math_ops.adb
package body Math_Ops is
   function Add(A, B: Complex) return Complex is
   begin
      return (A.Real + B.Real, A.Imaginary + B.Imaginary);
   end Add;
   
   function Multiply(A, B: Complex) return Complex is
   begin
      return (A.Real * B.Real - A.Imaginary * B.Imaginary,
              A.Real * B.Imaginary + A.Imaginary * B.Real);
   end Multiply;
end Math_Ops;
```

**Key Points:**

- **Specifications** define the **public interface** (what users of the package can see).
- **Bodies** contain the **implementation** (how the declarations work).
- **Private declarations** (in the specification) are **only visible within the package**.

---

### **7. Renaming Declarations**

Renaming allows you to **create aliases** for existing entities.

```ada
-- Rename a subprogram
function "+" (X, Y: Integer) return Integer renames Add;

-- Rename a package
package Math renames Math_Ops;

-- "Rename" a type (a subtype with no constraint is an alias)
subtype Int is Integer;
```

**Key Points:**

- **Renaming** is useful for **clarity** or **avoiding name conflicts**.
- **`renames`** keyword creates an alias.

---

### **8. `use` Clauses**

The `use` clause **brings names into scope**, reducing the need for qualification.

```ada
-- Without use clause
Ada.Text_IO.Put_Line("Hello");

-- With use clause
with Ada.Text_IO; use Ada.Text_IO;
Put_Line("Hello");
```

**Key Points:**

- **`with`** imports a package.
- **`use`** brings the names from the package into the current scope.
- **Avoid overusing `use`** to prevent name conflicts (e.g., `use Ada.Text_IO; use Ada.Integer_Text_IO;` may conflict on `Put`).

---

## 🏷 **Types**

Ada’s **type system** is **strong and static**, meaning:

- Types are **checked at compile-time**.
- **No implicit conversions** between types (e.g., `Integer` to `Float` requires explicit conversion).
- Types **document intent** and **prevent errors**.

---

### **1. Scalar Types**

Scalar types represent **single values** (e.g., integers, floats, booleans).

#### **Integer Types**

##### **Signed Integers**

```ada
-- Default integer type (implementation-defined range)
type My_Int is range -1000 .. 1000;

-- Predefined integer types (ranges as in GNAT on 64-bit Linux;
-- the standard only requires Integer to have at least 16 bits)
-- Integer       : -2**31 .. 2**31 - 1
-- Short_Integer : -2**15 .. 2**15 - 1
-- Long_Integer  : -2**63 .. 2**63 - 1
```

##### **Modular Integers**

```ada
-- Unsigned integers (wrap around)
type Byte is mod 256;  -- Values: 0 .. 255
type Nibble is mod 16;  -- Values: 0 .. 15
```

**Key Points:**

- **Range constraints** are checked at **runtime** (e.g., `My_Int := 1001;` raises `Constraint_Error`).
- **Modular types** wrap around (e.g., `Byte := 255 + 1;` results in `0`).

---

#### **Floating-Point Types**

```ada
-- Default floating-point type (implementation-defined precision)
type My_Float is digits 6;  -- ~6 decimal digits of precision

-- Predefined floating-point types (GNAT values)
-- Float      : digits 6
-- Long_Float : digits 15 (the standard requires at least 11 if it exists)

-- Floating-point with range
type Temperature is digits 6 range -273.15 .. 1000.0;
```

**Key Points:**

- **`digits`** specifies the **number of decimal digits** of precision.
- **Range constraints** are checked at **runtime**.

---

#### **Enumeration Types**

Enumeration types define **a set of named values**.

```ada
-- Basic enumeration
type Day is (Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday);

-- Enumeration with custom representation
type Status is (Off, On, Error) with Size => 2;  -- Uses 2 bits

-- Character enumeration
type Vowel is ('A', 'E', 'I', 'O', 'U');
```

**Key Points:**

- **Strongly typed:** `Monday` is **not** an `Integer` (e.g., `Monday + 1` is invalid).
- **Ordered:** Enumeration values have a **defined order** (e.g., `Monday < Tuesday`).
- **`Succ` and `Pred`** functions return the next/previous value in the enumeration.

**Example:**

```ada
Today: Day := Monday;
Tomorrow: Day := Day'Succ(Today);  -- Tuesday
```

---

#### **Boolean Types**

```ada
-- Predefined Boolean type (declared in package Standard as)
-- type Boolean is (False, True);

-- Custom Boolean type
type Flag is (Success, Failure);
```

**Key Points:**

- **`Boolean`** is a predefined type with values `False` and `True`.
- **Short-circuit operators:** `and`, `or`, `and then`, `or else`.

---

### **2. Composite Types**

Composite types **combine multiple values** into a single entity.

---

#### **Arrays**

Arrays are **ordered collections** of elements of the same type.

##### **Constrained Arrays**

```ada
-- Fixed-length array
type Int_Array is array(1 .. 10) of Integer;

-- Multidimensional array
type Matrix is array(1 .. 3, 1 .. 3) of Float;

-- Character array (string)
type String_10 is array(1 .. 10) of Character;
```

##### **Unconstrained Arrays**

```ada
-- Size determined at runtime
type Flexible_Array is array(Integer range <>) of Integer;

-- Example usage
A: Flexible_Array(1 .. 10);  -- Array of 10 integers
B: Flexible_Array(1 .. N);  -- Array of N integers (N must be known at runtime)
```

**Key Points:**

- **Array bounds** are checked at **runtime** (e.g., `A(11) := 5;` raises `Constraint_Error`).
- **`A'First`**, **`A'Last`**, **`A'Length`**, **`A'Range`** are attributes for array metadata.

**Example:**

```ada
A: Int_Array := (1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

-- Access elements
A(1) := 42;

-- Iterate over array
for I in A'Range loop
   Put_Line(Integer'Image(A(I)));
end loop;
```

---

#### **Records**

Records are **collections of named fields** (similar to `struct` in C or `class` in Java).

##### **Basic Records**

```ada
type Point is record
   X: Float;
   Y: Float;
end record;

-- Declare and initialize a record
P: Point := (X => 1.0, Y => 2.0);

-- Access fields
P.X := 3.0;
Put_Line("Y: " & Float'Image(P.Y));
```

##### **Records with Default Values**

```ada
type Point is record
   X: Float := 0.0;
   Y: Float := 0.0;
end record;

-- Declare with default values
P: Point;  -- X and Y are automatically initialized to 0.0
```

##### **Discriminated Records (Variant Records)**

Discriminated records allow **different fields** based on a **discriminant**.

```ada
-- Define the discriminant type
type Shape_Type is (Circle, Square, Triangle);

-- Define the record with variants
type Shape(Shape_Kind: Shape_Type) is record
   case Shape_Kind is
      when Circle =>
         Radius: Float;
      when Square =>
         Side: Float;
      when Triangle =>
         A, B, C: Float;  -- Three sides
   end case;
end record;

-- Declare and initialize a discriminated record
S: Shape := (Shape_Kind => Circle, Radius => 5.0);

-- Access fields (depends on discriminant)
if S.Shape_Kind = Circle then
   Put_Line("Radius: " & Float'Image(S.Radius));
end if;
```

**Key Points:**

- **Discriminant** (`Shape_Kind`) determines which **variant** is active.
- **Only the fields** for the active variant are accessible.
- **Must initialize** the discriminant and its associated fields.

---

### **3. Access Types (Pointers)**

Access types are Ada’s version of **pointers** (similar to C/C++ pointers but with more safety).

#### **Basic Access Types**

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

#### **Access to Constants**

```ada
type Const_Int_Ptr is access constant Integer;
Ptr: Const_Int_Ptr := new Integer'(42);
Put_Line(Integer'Image(Ptr.all));  -- Read-only
-- Ptr.all := 10;  -- ❌ Error: Cannot modify a constant
```

#### **Access to Arrays**

```ada
type Int_Array_10 is array(1 .. 10) of Integer;
type Int_Array_Ptr is access Int_Array_10;
Ptr: Int_Array_Ptr := new Int_Array_10'(others => 0);
Ptr.all(1) := 42;
```

**Key Points:**

- **`new`** allocates memory on the **heap**.
- **`.all`** dereferences the pointer.
- **`Free`** deallocates the memory (prevents memory leaks).
- **No `null`:** Use `null` to represent an uninitialized pointer.
- **Access types are limited:** Cannot be copied (use `access constant` for read-only pointers).

---

### **4. Private and Limited Types**

#### **Private Types**

Private types **hide the implementation** from users of the type.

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

Limited types **cannot be copied** (e.g., file types, task types).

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

### **5. Tagged Types (Object-Oriented Programming)**

Tagged types enable **object-oriented programming** in Ada.

#### **Basic Tagged Type**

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
```

#### **Primitive Operations**

Primitive operations are **subprograms** that can be **overridden** in derived types.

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
```

#### **Dispatching Calls**

Ada supports **dynamic dispatch** (like virtual functions in C++).

```ada
-- Declare a class-wide pointer
S: Shape_Ptr := new Circle'(Radius => 5.0);

-- Dispatching call (calls the correct Area function)
Put_Line("Area: " & Float'Image(Area(S.all)));
```

**Key Points:**

- **Tagged types** enable **OOP** in Ada.
- **`'Class`** is used for **class-wide types** (e.g., `Shape'Class`).
- **Primitive operations** can be **overridden** in derived types.
- **Abstract operations** must be overridden in derived types.

---

### **6. Derived Types**

Derived types **extend** existing types with new properties.

```ada
-- Derived from Integer
type Counter is new Integer;

-- Derived with range
type Positive_Counter is new Integer range 1 .. 1000;

-- Derived record (type extension needs a tagged parent)
type Point_2D is tagged record
   X, Y: Float;
end record;

type Point_3D is new Point_2D with record
   Z: Float;
end record;
```

**Key Points:**

- **Derived types** are **distinct** from their parent types (e.g., `Counter` ≠ `Integer`).
- **Inherit operations** from the parent type.
- **Can add new fields** (for records) or **constraints** (for scalar types).

---

### **7. Type Conversion**

Ada **requires explicit type conversions** (no implicit conversions).

```ada
X: Integer := 5;
Y: Float := 3.14;

-- Explicit conversion
Z: Float := Float(X);  -- Convert Integer to Float
W: Integer := Integer(Y);  -- Convert Float to Integer (truncates)
```

**Key Points:**

- **No implicit conversions** (e.g., `X := Y;` is invalid).
- **Use type names as functions** for conversion (e.g., `Integer(Float_Value)`).

---

### **8. Type Attributes**

Attributes provide **metadata** about types.


| **Attribute** | **Description**                              | **Example**                          |
| ------------- | -------------------------------------------- | ------------------------------------ |
| **`'First`**  | First value of a type or array.              | `Integer'First` (e.g., `-2**31`)     |
| **`'Last`**   | Last value of a type or array.               | `Integer'Last` (e.g., `2**31 - 1`)   |
| **`'Succ`**   | Successor of a value (for discrete types).   | `Day'Succ(Monday)` (e.g., `Tuesday`) |
| **`'Pred`**   | Predecessor of a value (for discrete types). | `Day'Pred(Tuesday)` (e.g., `Monday`) |
| **`'Image`**  | String representation of a value.            | `Integer'Image(42)` (e.g., `" 42"`)  |
| **`'Value`**  | Converts a string to a value.                | `Integer'Value("42")` (e.g., `42`)   |
| **`'Size`**   | Size in bits of a type.                      | `Integer'Size` (e.g., `32`)          |
| **`'Base`**   | Base type of a derived type.                 | `My_Int'Base` (e.g., `Integer`)      |


**Example:**

```ada
-- Print the range of Integer
Put_Line("Integer range: " & Integer'Image(Integer'First) & " .. " & Integer'Image(Integer'Last));

-- Get the next day
Today: Day := Monday;
Tomorrow: Day := Day'Succ(Today);  -- Tuesday
```

---

## 🔄 **Subprograms**

Subprograms are **procedures** (no return value) or **functions** (return a value). They encapsulate **logic** and **promote reusability**.

---

### **1. Procedures vs. Functions**


| **Feature**            | **Procedure**           | **Function**                   |
| ---------------------- | ----------------------- | ------------------------------ |
| **Return Value**       | ❌ No                    | ✅ Yes                          |
| **`return` Statement** | ❌ Not allowed           | ✅ Required                     |
| **Parameter Modes**    | ✅ `in`, `out`, `in out` | ✅ `in` only                    |
| **Side Effects**       | ✅ Allowed               | ⚡ Discouraged (should be pure) |


---

### **2. Parameter Modes**

Ada supports **three parameter modes**:


| **Mode**     | **Symbol** | **Description**                    | **Example**                            |
| ------------ | ---------- | ---------------------------------- | -------------------------------------- |
| **`in`**     | `in`       | Read-only (default for functions). | `function Add(A, B: in Integer)`       |
| **`out`**    | `out`      | Write-only (must be assigned).     | `procedure Increment(X: out Integer)`  |
| **`in out`** | `in out`   | Read and write.                    | `procedure Swap(A, B: in out Integer)` |


**Example:**

```ada
-- in mode (default)
procedure Print_Value(X: Integer) is  -- Equivalent to: X: in Integer
begin
   Put_Line(Integer'Image(X));
end Print_Value;

-- out mode
procedure Get_Input(X: out Integer) is
begin
   Put("Enter a number: ");
   Get(X);  -- X must be assigned
end Get_Input;

-- in out mode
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

### **3. Default Parameters**

Ada supports **default parameter values** (since Ada 2012).

```ada
procedure Print_Message(Message: String := "Hello") is
begin
   Put_Line(Message);
end Print_Message;

-- Call with default parameter
Print_Message;  -- Prints "Hello"

-- Call with explicit parameter
Print_Message("Goodbye");  -- Prints "Goodbye"
```

**Key Points:**

- **Default parameters** must be **of a static type** (e.g., `Integer`, `String`, but not `access` types).
- **Trailing defaults** can be omitted (e.g., if the last two parameters have defaults, you can omit them).

---

### **4. Overloading**

Ada allows **overloading** subprograms with the same name but **different parameter profiles**.

```ada
-- Overloaded procedures
procedure Print(X: Integer);
procedure Print(X: Float);
procedure Print(X: String);

procedure Print(X: Integer) is
begin
   Put_Line(Integer'Image(X));
end Print;

procedure Print(X: Float) is
begin
   Put_Line(Float'Image(X));
end Print;

procedure Print(X: String) is
begin
   Put_Line(X);
end Print;

-- Calls are resolved based on parameter types
Print(42);       -- Calls Print(X: Integer)
Print(3.14);     -- Calls Print(X: Float)
Print("Hello");  -- Calls Print(X: String)
```

**Key Points:**

- **Overloading** is resolved based on **parameter types and modes**.
- **Avoid ambiguous calls** (e.g., `Print(5)` where `5` could be `Integer` or `Float`).

---

### **5. Recursion**

Ada supports **recursive subprograms** (subprograms that call themselves).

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

**Key Points:**

- **Base case** is required to prevent infinite recursion.
- **Stack overflow** can occur for deep recursion (use iteration for large `N`).

---

### **6. Generic Subprograms**

Generics allow you to write **type-agnostic** subprograms.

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

-- Use the instantiated subprogram
A: Integer := 5;
B: Integer := 10;
Swap_Int(A, B);
```

**Key Points:**

- **`generic`** declares a template.
- **`new`** instantiates the template for specific types.
- **`type T is private`** allows the generic to work with **any type**.

---

### **7. Formal vs. Actual Parameters**


| **Term**             | **Description**                                                       | **Example**                                   |
| -------------------- | --------------------------------------------------------------------- | --------------------------------------------- |
| **Formal Parameter** | The parameter **declared** in the subprogram specification.           | `X: Integer` in `procedure Print(X: Integer)` |
| **Actual Parameter** | The **value or variable** passed to the subprogram when it is called. | `42` in `Print(42)`                           |


**Example:**

```ada
-- Formal parameter
procedure Print(X: Integer) is
begin
   Put_Line(Integer'Image(X));
end Print;

-- Actual parameter
Print(42);  -- 42 is the actual parameter
```

---

## 🤖 **LLM-Specific Considerations**

LLMs often struggle with Ada’s **strict syntax** and **unique features**. Here’s how to avoid common mistakes:

---

### **1. Always Include `end` Labels**

LLMs often **forget** to close blocks with `end` labels.

#### **❌ LLM Mistake**

```ada
procedure My_Proc is
   Put_Line("Hello");
-- Missing: end My_Proc;
```

#### **✅ Correct**

```ada
procedure My_Proc is
begin
   Put_Line("Hello");
end My_Proc;  -- Required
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

### **9. Use Explicit Type Conversions**

LLMs often **assume** implicit type conversions (unlike Ada).

#### **❌ LLM Mistake**

```ada
X: Integer := 5;
Y: Float := 3.14;
X := Y;  -- Error: Type mismatch
```

#### **✅ Correct**

```ada
X: Integer := 5;
Y: Float := 3.14;
X := Integer(Y);  -- Explicit conversion
```

---

## 📌 **Checklist for Declarations, Types, and Subprograms**

### **Declarations**

- [ ] All variables are **declared** before use.
- [ ] All variables are **initialized** (or explicitly left uninitialized).
- [ ] All types are **explicitly declared**.
- [ ] All subprograms have **matching `begin`/`end` blocks**.
- [ ] All `with` clauses are **included** for used packages.

### **Types**

- [ ] All type conversions are **explicit** (e.g., `Integer(Float_Value)`).
- [ ] All array indices are **within bounds**.
- [ ] All enumeration values are **valid** for their type.
- [ ] All discriminated records have **initialized discriminants**.

### **Subprograms**

- [ ] All subprograms have **`begin`/`end` blocks**.
- [ ] All `out` parameters are **assigned** before the subprogram exits.
- [ ] All generic instantiations use **`=>`** (not `,`).
- [ ] All overloaded subprograms have **distinct parameter profiles**.

---

## 📚 **Further Reading**

- [**Ada Reference Manual: Declarations**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-3-1.html) – Official guide to declarations.
- [**Ada Reference Manual: Types**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-3-2.html) – Official guide to types.
- [**Ada Reference Manual: Subprograms**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-6.html) – Official guide to subprograms.
- [**Learn Ada: Declarations**](https://learn.adacore.com/courses/learn_ada/chapters/03._Declarations.html) – Beginner-friendly guide.
- [**Ada Style Guide**](https://www.adacore.com/uploads/books/html/Ada_Style_Guide.html) – Best practices for writing clean Ada.

---

## 🤝 **Contributing**

Found a mistake or have additional insights on declarations, types, or subprograms? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls) to share your knowledge!