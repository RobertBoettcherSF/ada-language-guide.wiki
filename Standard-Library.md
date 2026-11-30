# Standard Library

> *Ada’s Standard Library provides a rich set of built-in packages for input/output, data structures, mathematics, and more. This guide covers the most commonly used packages, their purposes, and how to use them effectively—especially for LLMs.*

---

## 📚 **Overview of Ada’s Standard Library**

The Ada Standard Library is **predefined** and **automatically available** in any Ada program. It includes packages for:

- **Input/Output (I/O)**
- **Text and String Manipulation**
- **Numeric Operations**
- **Data Structures (Containers)**
- **Calendar and Time**
- **Random Number Generation**
- **Exception Handling**

All packages are defined in the **Ada Reference Manual (ARM)** and are **implementation-independent** (work across compilers like GNAT).

---

## 📂 **Core Packages**

### **1. Input/Output (I/O) Packages**

Ada’s I/O packages are **strongly typed**, meaning you need separate packages for different data types (e.g., `Integer`, `Float`, `String`).


| **Package**                    | **Purpose**                                                                     | **Key Subprograms**                                           | **Example**                                        |
| ------------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| `Ada.Text_IO`                  | Text I/O for **strings** and **characters**.                                    | `Put_Line`, `Get_Line`, `Put`, `Get`, `New_Line`              | `Put_Line("Hello, Ada!");`                         |
| `Ada.Integer_Text_IO`          | Text I/O for **integers**.                                                      | `Put`, `Get`, `Put(Item => X, Width => 5)`                    | `Put(Item => 42, Width => 3);` (prints `42`)       |
| `Ada.Float_Text_IO`            | Text I/O for **floating-point numbers**.                                        | `Put`, `Get`, `Put(Item => X, Fore => 2, Aft => 3, Exp => 0)` | `Put(Item => 3.14159, Aft => 2);` (prints `3.14`)  |
| `Ada.Numerics.Discrete_Random` | Random number generation for **discrete types** (e.g., integers, enumerations). | `Random`, `Reset`                                             | `X := Random(G);` (where `G` is a generator)       |
| `Ada.Numerics.Float_Random`    | Random number generation for **floating-point numbers**.                        | `Random`, `Reset`                                             | `X := Random(G);` (where `G` is a float generator) |


---

#### **Example: Basic I/O**

```ada
with Ada.Text_IO;         use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure Basic_IO is
   Name: String(1 .. 10);
   Length: Integer;
   Age: Integer;
begin
   -- Read a string
   Put_Line("Enter your name:");
   Get_Line(Name, Length);
   
   -- Read an integer
   Put_Line("Enter your age:");
   Get(Age);
   
   -- Print output
   Put_Line("Hello, " & Name(1 .. Length) & "! You are " & Integer'Image(Age) & " years old.");
end Basic_IO;
```

---

#### **Example: Formatted Output**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Float_Text_IO; use Ada.Float_Text_IO;

procedure Formatted_Output is
   Pi: Float := 3.14159;
begin
   -- Print with 2 decimal places
   Put(Item => Pi, Aft => 2, Exp => 0);  -- Output: 3.14 (Exp => 0: no exponent)
   New_Line;
   
   -- Print with fixed width and decimal places
   Put(Item => Pi, Fore => 3, Aft => 3, Exp => 0);  -- Output:   3.142
end Formatted_Output;
```

---

### **2. String and Character Packages**


| **Package**              | **Purpose**                                                             | **Key Subprograms/Types**                               | **Example**                                              |
| ------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------- |
| `Ada.Strings`            | General string operations.                                              | `Length`, `Fixed`, `Bounded`, `Unbounded` (subpackages) |                                                          |
| `Ada.Strings.Fixed`      | Operations on **fixed-length strings**.                                 | `Move`, `Copy`, `Concatenate`, `Trim`, `Index`, `Slice` | `S := " Hello "; S := Trim(S, Both);` (trims whitespace) |
| `Ada.Strings.Bounded`    | Operations on **bounded-length strings** (dynamic but with max length). | `To_Bounded_String`, `Append`, `Length`                 | `S := To_Bounded_String("Hello", Max_Length => 10);`     |
| `Ada.Strings.Unbounded`  | Operations on **unbounded strings** (fully dynamic).                    | `To_Unbounded_String`, `Append`, `Length`, `To_String`  | `S := To_Unbounded_String("Hello"); Append(S, " Ada");`  |
| `Ada.Characters.Latin_1` | Character constants and classification.                                 | `Is_Letter`, `Is_Digit`, `To_Upper`, `To_Lower`         | `C := To_Upper('a');` (converts to 'A')                  |


---

#### **Example: String Manipulation**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Strings; use Ada.Strings;  -- Both
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings.Fixed;    use Ada.Strings.Fixed;

procedure String_Example is
   S: Unbounded_String := To_Unbounded_String("  Hello, Ada!  ");
begin
   -- Trim whitespace
   S := To_Unbounded_String(Trim(To_String(S), Both));
   
   -- Append
   Append(S, " How are you?");
   
   -- Print length
   Put_Line("Length:" & Integer'Image(Length(S)));
   
   -- Convert to string
   Put_Line("Result:" & To_String(S));
end String_Example;
```

---

### **3. Numeric Packages**


| **Package**                         | **Purpose**                                                 | **Key Types/Subprograms**                 | **Example**                                                |
| ----------------------------------- | ----------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------- |
| `Ada.Numerics`                      | General numeric operations.                                 | `Pi`, `E`, `Sqrt`, `Sin`, `Cos`, `Log`    | `X := Sqrt(16.0);` (returns `4.0`)                         |
| `Ada.Numerics.Elementary_Functions` | Elementary math functions (e.g., trigonometry, logarithms). | `Sin`, `Cos`, `Tan`, `Exp`, `Log`, `Sqrt` | `Y := Sin(0.0);` (returns `0.0`)                           |
| `Ada.Numerics.Discrete_Random`      | Random numbers for discrete types.                          | `Random`, `Reset`, `Random_Number`        | `X := Random(G);` (where `G` is a generator for `Integer`) |
| `Ada.Numerics.Float_Random`         | Random numbers for floating-point types.                    | `Random`, `Reset`, `Random_Number`        | `X := Random(G);` (where `G` is a generator for `Float`)   |


---

#### **Example: Math Operations**

```ada
with Ada.Numerics.Elementary_Functions; use Ada.Numerics.Elementary_Functions;
with Ada.Numerics;                          use Ada.Numerics;
with Ada.Text_IO; use Ada.Text_IO;

procedure Math_Example is
   Angle: Float := 0.0;
   Radius: Float := 5.0;
begin
   -- Calculate sin and cos
   Put_Line("Sin(" & Float'Image(Angle) & ") = " & Float'Image(Sin(Angle)));
   Put_Line("Cos(" & Float'Image(Angle) & ") = " & Float'Image(Cos(Angle)));
   
   -- Calculate area of a circle
   Put_Line("Area of circle with radius " & Float'Image(Radius) & " = " & Float'Image(Pi * Radius ** 2));
end Math_Example;
```

---

#### **Example: Random Numbers**

```ada
with Ada.Numerics.Discrete_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure Random_Example is
   -- Define a random number generator for integers 1..100
   type Random_Range is range 1 .. 100;
   package Random_Int is new Ada.Numerics.Discrete_Random(Random_Range);
   use Random_Int;
   G: Generator;
   X: Random_Range;
begin
   -- Initialize the generator
   Reset(G);
   
   -- Generate a random number
   X := Random(G);
   Put_Line("Random number:" & Random_Range'Image(X));
end Random_Example;
```

---

### **4. Calendar and Time Packages**


| **Package**               | **Purpose**                                    | **Key Types/Subprograms**                                                                   | **Example**                                                           |
| ------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Ada.Calendar`            | Calendar and time operations.                  | `Time`, `Date`, `Clock`, `Year`, `Month`, `Day`, `Day_Number`, `Second`, `Split`, `Time_Of` | `T := Clock;` (gets current time)                                     |
| `Ada.Calendar.Formatting` | Formatting dates and times.                    | `Day_Number'Image`, `Month_Number'Image`, `Year'Image`                                      | `Put_Line("Today is " & Day_Number'Image(Today) & " of the month.");` |
| `Ada.Calendar.Arithmetic` | Time arithmetic (e.g., adding days to a date). | `"+"`, `"-"`, `To_Duration`, `To_Time`                                                      | `T := Clock + To_Duration(1.0);` (adds 1 second to current time)      |


---

#### **Example: Working with Dates**

```ada
with Ada.Calendar;           use Ada.Calendar;
with Ada.Text_IO;            use Ada.Text_IO;

procedure Calendar_Example is
   Now: Time := Clock;
   Year: Year_Number;
   Month: Month_Number;
   Day: Day_Number;
   Seconds: Day_Duration;
begin
   -- Split current time into components
   Split(Now, Year, Month, Day, Seconds);
   
   -- Print formatted date
   Put_Line("Today is " & 
            Day_Number'Image(Day) & "/" & 
            Month_Number'Image(Month) & "/" & 
            Year_Number'Image(Year));
end Calendar_Example;
```

---

### **5. Container Packages**

Ada’s **generic containers** (introduced in Ada 2005) provide dynamic data structures like vectors, lists, and maps.


| **Package**                          | **Purpose**                                   | **Key Types/Subprograms**                                                  | **Example**                              |
| ------------------------------------ | --------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------- |
| `Ada.Containers.Vectors`             | Dynamic arrays (resizable).                   | `Vector`, `Append`, `Prepend`, `Insert`, `Delete`, `Length`, `Element`     | `V.Append(42);`                          |
| `Ada.Containers.Doubly_Linked_Lists` | Doubly linked lists.                          | `List`, `Append`, `Prepend`, `Insert`, `Delete`, `Length`, `First`, `Next` | `L.Append(42);`                          |
| `Ada.Containers.Hashed_Maps`         | Hash maps (key-value pairs).                  | `Map`, `Insert`, `Delete`, `Find`, `Length`, `Key`, `Element`              | `M.Insert(Key => "Ada", Value => 1983);` |
| `Ada.Containers.Indefinite_Vectors`  | Vectors for indefinite types (e.g., strings). | `Vector`, `Append`, `Prepend`, `Insert`, `Delete`                          | `V.Append("Hello");`                     |


---

#### **Example: Using Vectors**

```ada
with Ada.Containers.Vectors;
with Ada.Text_IO; use Ada.Text_IO;

procedure Vector_Example is
   -- Define a vector of integers
   package Integer_Vectors is new Ada.Containers.Vectors(
      Index_Type => Positive,
      Element_Type => Integer
   );
   use Integer_Vectors;
   
   V: Vector;
begin
   -- Append elements
   V.Append(10);
   V.Append(20);
   V.Append(30);
   
   -- Insert at beginning
   V.Prepend(5);
   
   -- Print all elements
   for I in V.First_Index .. V.Last_Index loop
      Put_Line("Element " & Integer'Image(I) & ": " & Integer'Image(Element(V, I)));
   end loop;
end Vector_Example;
```

---

#### **Example: Using Hashed Maps**

```ada
with Ada.Containers.Indefinite_Hashed_Maps;
with Ada.Strings.Hash;
with Ada.Text_IO; use Ada.Text_IO;

procedure Map_Example is
   -- Define a map from String to Integer
   package String_Integer_Maps is new Ada.Containers.Indefinite_Hashed_Maps(
      Key_Type => String,
      Element_Type => Integer,
      Hash => Ada.Strings.Hash,
      Equivalent_Keys => "="
   );
   use String_Integer_Maps;
   
   M: Map;
   Position: Cursor;
begin
   -- Insert key-value pairs
   M.Insert(Key => "Ada", New_Item => 1983);
   M.Insert(Key => "C", New_Item => 1972);
   M.Insert(Key => "Python", New_Item => 1991);
   
   -- Find and print a value
   Position := M.Find(Key => "Ada");
   if Has_Element(Position) then
      Put_Line("Ada was created in " & Integer'Image(Element(Position)));
   end if;
end Map_Example;
```

---

### **6. Exception Handling Packages**


| **Package**      | **Purpose**                   | **Key Subprograms/Types**                                                   | **Example**                                                       |
| ---------------- | ----------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `Ada.Exceptions` | Exception handling utilities. | `Exception_Name`, `Exception_Message`, `Raise_Exception`, `Save_Occurrence` | `Put_Line(Exception_Name(E));` (prints the name of exception `E`) |


---

#### **Example: Custom Exceptions**

```ada
with Ada.Exceptions; use Ada.Exceptions;
with Ada.Text_IO; use Ada.Text_IO;

procedure Exception_Example is
   -- Define a custom exception
   My_Error: exception;
   
   procedure Risky_Operation is
   begin
      raise My_Error with "Something went wrong!";
   end Risky_Operation;
   
   E: Exception_Occurrence;
begin
   Risky_Operation;
exception
   when E: My_Error =>
      Put_Line("Caught: " & Exception_Message(E));
   when others =>
      Put_Line("Unknown error occurred.");
end Exception_Example;
```

---

## 🤖 **LLM-Specific Tips for Standard Library Usage**

### **1. Always Specify `with` Clauses**

LLMs often forget to include `with` clauses for standard library packages. **Always explicitly import** the packages you use.

#### **❌ Bad (Missing `with`)**

```ada
procedure Main is
begin
   Put_Line("Hello");  -- Error: Put_Line is undefined
end Main;
```

#### **✅ Good (Explicit `with`)**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
   Put_Line("Hello");
end Main;
```

---

### **2. Use `use` Clauses for Clarity**

The `use` clause allows you to **directly access** subprograms from a package without prefixing them with the package name.

#### **❌ Bad (No `use` Clause)**

```ada
with Ada.Text_IO;

procedure Main is
begin
   Ada.Text_IO.Put_Line("Hello");  -- Verbose
end Main;
```

#### **✅ Good (With `use` Clause)**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
   Put_Line("Hello");  -- Cleaner
end Main;
```

---

### **3. Handle I/O Errors Gracefully**

LLMs may not account for **input errors** (e.g., reading a non-integer as an integer). Use `exception` blocks to handle such cases.

#### **❌ Bad (No Error Handling)**

```ada
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure Main is
   X: Integer;
begin
   Get(X);  -- Crashes if input is not an integer
end Main;
```

#### **✅ Good (With Error Handling)**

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

---

### **4. Use Containers for Dynamic Data**

LLMs may default to arrays, but **containers** (e.g., `Vectors`, `Maps`) are often more flexible and safer for dynamic data.

#### **❌ Bad (Fixed-Size Array)**

```ada
-- Limited to 100 elements
A: array(1 .. 100) of Integer;
```

#### **✅ Good (Dynamic Vector)**

```ada
with Ada.Containers.Vectors;

procedure Main is
   package Integer_Vectors is new Ada.Containers.Vectors(
      Index_Type => Natural,
      Element_Type => Integer
   );
   use Integer_Vectors;
   
   V: Vector;
begin
   -- Dynamically append elements
   V.Append(1);
   V.Append(2);
   V.Append(3);
end Main;
```

---

### **5. Prefer `Unbounded_String` for Dynamic Strings**

LLMs may use fixed-length strings, which can lead to **buffer overflows** or **truncation**. Use `Unbounded_String` for dynamic string manipulation.

#### **❌ Bad (Fixed-Length String)**

```ada
S: String(1 .. 10) := "Hello";
S := S & " Ada";  -- Error: String length exceeds 10
```

#### **✅ Good (Unbounded String)**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;

procedure Main is
   S: Unbounded_String := To_Unbounded_String("Hello");
begin
   S := S & " Ada";  -- No length restrictions
end Main;
```

---

## 📌 **Checklist for Using the Standard Library**

- [ ] **All `with` clauses are included** for the packages you use.
- [ ] **`use` clauses are added** for frequently used packages (e.g., `Ada.Text_IO`).
- [ ] **I/O operations include error handling** (e.g., `Data_Error` for invalid input).
- [ ] **Containers are used for dynamic data** (e.g., `Vectors`, `Maps`).
- [ ] **Strings are `Unbounded_String`** if dynamic length is needed.
- [ ] **Exceptions are handled** for operations that may fail (e.g., file I/O, user input).

---

## 📚 **Further Reading**

- [**Ada Reference Manual: Standard Library**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-A-1.html) – Official specification of the standard library.
- [**AdaCore’s Standard Library Documentation**](https://docs.adacore.com/) – Detailed guides for each package.
- [**Learn Ada: Standard Library**](https://learn.adacore.com/courses/ada_for_the_cpp_or_java_developer/chapters/16._The_Ada_Standard_Library.html) – Tutorials and examples.
- [**GNAT’s Implementation of the Standard Library**](https://docs.adacore.com/gnat_rm-docs/html/gnat_rm/gnat_rm.html) – GNAT-specific details.

---

## 🤝 **Contributing**

Found a mistake or have additional examples for the standard library? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls)!