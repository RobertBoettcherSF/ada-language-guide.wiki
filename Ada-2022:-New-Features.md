# Ada 2022: New Features

**Ada 2022** is the latest revision of the **Ada programming language**, bringing **modern features, enhanced expressiveness, and improved support for contemporary programming paradigms**. It builds on the strengths of **Ada 2012** while introducing **new capabilities** for **parallelism, contract-based programming, containers, and more**. This guide explores the **key new features** in Ada 2022, their **use cases**, and **examples** to help you leverage them in your projects.

---

## **1. Overview of Ada 2022**

Ada 2022 is the **fifth major revision** of the Ada language, standardized as **ISO/IEC 8652:2023**. It was developed by the **ISO/IEC JTC1/SC22/WG9 (Ada Working Group)** and reflects the **evolving needs** of the Ada community, particularly in **safety-critical, embedded, and high-assurance systems**.

### **Key Goals of Ada 2022**

- **Enhanced Parallelism**: Better support for **multi-core and distributed systems**.
- **Improved Contract-Based Programming**: More **expressive and flexible** contracts.
- **Modern Containers**: Built-in **container libraries** for common data structures.
- **Type System Improvements**: More **flexibility and safety** in type definitions.
- **Better Integration**: Improved **interoperability with C/C++ and other languages**.
- **Simplified Syntax**: **Cleaner and more intuitive** syntax for common operations.

---

## **2. Standardization Process**

The **Ada 2022 standard** was developed through a **collaborative process** involving:

1. **Requirements Gathering**: Input from **industry, academia, and the Ada community**.
2. **Design and Proposals**: **AI-12** (Ada Issues) documents were created to propose and discuss new features.
3. **Public Review**: The **draft standard** was reviewed by the community and revised based on feedback.
4. **Finalization**: The standard was **approved by ISO/IEC** in 2023.

### **Ada 2022 Timeline**


| **Year**      | **Milestone**              | **Description**                                         |
| ------------- | -------------------------- | ------------------------------------------------------- |
| **2012**      | Ada 2012 Published         | Previous standard (ISO/IEC 8652:2012).                  |
| **2015-2020** | Requirements and Proposals | Gathering requirements and designing Ada 2022 features. |
| **2021**      | Draft Standard             | Public review of the Ada 2022 draft.                    |
| **2022**      | Final Draft                | Final revisions based on feedback.                      |
| **2023**      | ISO/IEC 8652:2023          | Ada 2022 officially published.                          |


---

## **3. Major New Features in Ada 2022**

---

## **4. Contract-Based Programming Enhancements**

Ada 2022 **expands and refines** its support for **contract-based programming**, making it easier to **specify, verify, and enforce** preconditions, postconditions, and invariants.

### **A. Subtype Predicates as Contracts**

Since Ada 2012, **subtype predicates** can be used as **contracts** for functions and procedures. This allows for **more expressive and reusable** specifications.

#### **Example: Subtype Predicates as Contracts**

```ada
-- Define a subtype with a predicate
subtype Positive_Integer is Integer with
   Dynamic_Predicate => Positive_Integer > 0;

-- Use the subtype in a function contract
function Square (X : Positive_Integer) return Positive_Integer with
   Pre => X > 0,
   Post => Square'Result = X * X;
```

---

### **B. Contract Cases**

**Contract cases** (the GNAT/SPARK aspect `Contract_Cases`, not part of standard Ada 2022) allow you to **specify different contracts** for a subprogram based on **dynamic conditions**. This is useful for **overloaded subprograms** or **generic units** where the contract depends on the input.

#### **Example: Contract Cases**

```ada
-- Contract_Cases is a GNAT/SPARK aspect (not part of the Ada 2022 standard)
function Process (X : Integer) return Integer with
   Pre => X > -100 and X < 100,
   Contract_Cases =>
     (X < 0  => Process'Result = -X,
      X >= 0 => Process'Result = X);
```

---

### **C. Ghost Code in Contracts**

**Ghost code** is **code that is only used for verification** (e.g., in SPARK) and does not affect the runtime behavior of the program. GNAT and SPARK support it through the **`Ghost` aspect** (not part of the Ada standard); ghost entities may be used in **contracts and assertions**.

#### **Example: Ghost Code**

```ada
function Add (A, B : Integer) return Integer with
   Pre => A > 0 and B > 0 and A <= Integer'Last - B,
   Post => Add'Result = A + B
is
   Result : constant Integer := A + B;
   -- Ghost code: only used for verification (GNAT/SPARK aspect Ghost);
   -- it is removed when assertions are disabled
   Old_A : constant Integer := A with Ghost;
begin
   pragma Assert (Result > Old_A and Result > B);
   return Result;
end Add;
```

---

### **D. Contract Inheritance**

Since Ada 2012, **class-wide contracts** (`Pre'Class`, `Post'Class`, `Type_Invariant'Class`) are **inherited** by derived types, which may weaken preconditions and strengthen postconditions.

#### **Example: Contract Inheritance**

```ada
package Contracts is
   type Base is tagged private with
      Type_Invariant'Class => Value (Base) in 1 .. 200;

   function Value (X : Base) return Integer;

   procedure Process (X : in out Base) with
      Pre'Class  => Value (X) in 1 .. 50,
      Post'Class => Value (X) in 51 .. 200;

   type Derived is new Base with private;

   -- Derived inherits the class-wide contracts of Base
   overriding procedure Process (X : in out Derived) with
      Pre'Class  => Value (X) in 1 .. 100,   -- OR-ed with the parent's precondition
      Post'Class => Value (X) in 101 .. 200; -- AND-ed with the parent's postcondition
private
   type Base is tagged record
      V : Integer := 1;
   end record;
   type Derived is new Base with null record;
end Contracts;
```

---

## **5. Parallelism and Concurrency**

Ada 2022 **significantly enhances** its support for **parallelism and concurrency**, making it easier to write **multi-threaded and distributed applications**.

### **A. Parallel Loops**

**Parallel loops** allow you to **execute loop iterations concurrently** using **parallel tasking**. This is particularly useful for **CPU-bound workloads** on multi-core systems.

#### **Example: Parallel Loop**

```ada
-- Process an array in parallel (Ada 2022 syntax; GNAT 14 does not
-- implement parallel loops yet)
procedure Process_Array (Arr : in out Integer_Array) is
begin
   parallel for I in Arr'Range loop
      Arr(I) := Arr(I) * 2;
   end loop;
end Process_Array;
```

---

### **B. Tasking Improvements**

Single task declarations like the one below have existed since Ada 83. Ada 2022's tasking additions are mainly:

- **Parallel blocks and loops** (see above).
- The **Jorvik** tasking profile (a less restrictive Ravenscar).
- **Atomic operations** packages (see below).

#### **Example: Inline Task Declaration**

```ada
-- Declare and start a task inline
procedure Main is
   task T is
      entry Start;
   end T;

   task body T is
   begin
      accept Start;
      Put_Line ("Task started!");
   end T;
begin
   T.Start; -- Start the task
end Main;
```

---

### **C. Atomic Types and Operations**

Ada 2022 introduces **atomic types** to support **lock-free concurrent programming**. This is useful for **high-performance, low-latency applications**.

#### **Example: Atomic Operations**

```ada
with System.Atomic_Operations.Integer_Arithmetic;

-- Declare an atomic integer type and instantiate the Ada 2022 operations
type Atomic_Integer is new Integer with Atomic;
package Atomic_Int_Ops is
   new System.Atomic_Operations.Integer_Arithmetic (Atomic_Integer);

Counter : aliased Atomic_Integer := 0;

-- Increment the counter atomically
procedure Increment is
begin
   Atomic_Int_Ops.Atomic_Add (Counter, 1);
end Increment;
```

---

### **D. Distributed Tasking**

Ada 2022 does not add distributed tasking: distribution has been covered by the **Distributed Systems Annex** (Annex E) since Ada 95 and needs a partition communication subsystem such as PolyORB. The task below is an ordinary, local task.

#### **Example: Distributed Tasking**

```ada
-- An ordinary task type (distribution itself is handled by Annex E)
task type Distributed_Task is
   entry Start (Node : String);
end Distributed_Task;

-- Implement the distributed task
task body Distributed_Task is
begin
   accept Start (Node : String) do
      Put_Line ("Task started on node: " & Node);
   end Start;
end Distributed_Task;

-- Create and start a task ("task" is a reserved word)
Worker : Distributed_Task;
Worker.Start ("Node1");
```

---

## **6. Container Libraries**

The standard **container library** (since Ada 2005, extended in Ada 2012 and Ada 2022) provides **standardized, type-safe, and efficient** implementations of common data structures.

### **A. Standard Containers**

The following **container types** are part of the Ada standard library:

- **Vectors** (dynamic arrays)
- **Doubly Linked Lists**
- **Hash Tables** (maps and sets)
- **Priority Queues**
- **Multiway Trees**

#### **Example: Using Vectors**

```ada
with Ada.Containers.Vectors;
with Ada.Text_IO; use Ada.Text_IO;

procedure Vector_Example is
   package Integer_Vectors is new Ada.Containers.Vectors (Index_Type => Natural, Element_Type => Integer);
   use Integer_Vectors;

   Vec : Vector;
begin
   -- Append elements to the vector
   Vec.Append (42);
   Vec.Append (100);
   Vec.Append (-5);

   -- Iterate over the vector
   for I in Vec.First_Index .. Vec.Last_Index loop
      Put_Line ("Element " & Natural'Image (I) & ": " & Integer'Image (Vec.Element (I)));
   end loop;
end Vector_Example;
```

---

### **B. Container Iterators**

Ada 2012 introduced **iterators** for containers (`for E of Container`), making it easier to **traverse and manipulate** container elements.

#### **Example: Using Iterators**

```ada
with Ada.Containers.Vectors;
with Ada.Text_IO; use Ada.Text_IO;

procedure Iterator_Example is
   package Integer_Vectors is new Ada.Containers.Vectors (Index_Type => Natural, Element_Type => Integer);
   use Integer_Vectors;

   Vec : Vector;
   Position : Cursor;
begin
   Vec.Append (42);
   Vec.Append (100);

   -- Iterate using a cursor
   Position := Vec.First;
   while Has_Element (Position) loop
      Put_Line (Integer'Image (Element (Position)));
      Next (Position);
   end loop;
end Iterator_Example;
```

---

### **C. Container Aggregates**

Ada 2022 allows you to **initialize containers** using **aggregate syntax**, similar to arrays.

#### **Example: Container Aggregates**

```ada
with Ada.Containers.Vectors;
with Ada.Text_IO; use Ada.Text_IO;

procedure Aggregate_Example is
   package Integer_Vectors is new Ada.Containers.Vectors (Index_Type => Natural, Element_Type => Integer);
   use Integer_Vectors;

   -- Initialize a vector with an aggregate
   Vec : Vector := [42, 100, -5];
begin
   for E of Vec loop
      Put_Line (Integer'Image (E));
   end loop;
end Aggregate_Example;
```

---

## **7. Type System Improvements**

Ada 2022 introduces **several enhancements to the type system**, making it more **flexible and expressive**.

### **A. Conditional Expressions in Types**

**Conditional expressions** (Ada 2012) can be used in **static expressions**, for example in the bounds of a type or subtype.

#### **Example: Conditional Type Definition**

```ada
-- A discriminant cannot select a range, but conditional expressions
-- (Ada 2012) may appear in static bounds:
Signed : constant Boolean := False;

subtype Dynamic_Integer is Integer range
   (if Signed then -100 else 1) .. (if Signed then -1 else 100);

-- Usage
Value : Dynamic_Integer := 50;
```

---

### **B. Anonymous Access Types**

Since Ada 2005, **anonymous access types** are allowed in more contexts (such as function results), reducing the need for explicit type declarations.

#### **Example: Anonymous Access Types**

```ada
-- Declare a function returning an anonymous access type
function Create_Integer return access Integer is
begin
   return new Integer'(42);
end Create_Integer;

-- Usage
Ptr : access Integer := Create_Integer;
Put_Line (Ptr.all'Image);
```

---

### **C. Type Inference for Access Parameters**

**Access parameters** (since Ada 95) accept `'Access` of any aliased object of the designated type, without a named access type.

#### **Example: Type Inference for Access Parameters**

```ada
-- Define a procedure with an access parameter
procedure Print_Integer (Ptr : access Integer) is
begin
   Put_Line (Ptr.all'Image);
end Print_Integer;

-- Call the procedure with type inference
declare
   X : aliased Integer := 42;
begin
   Print_Integer (X'Access); -- Type is inferred
end;
```

---

### **D. Static Expressions in Types**

Ada 2022 adds **static expression functions** (aspect `Static`), whose calls can be used in **static expressions** such as type bounds.

#### **Example: Static Expressions in Types**

```ada
-- Ada 2022 static expression function: usable in static contexts
function Square (X : Integer) return Integer is (X * X) with Static;

-- The bound is computed at compile time
type Static_Array is array (1 .. Square (3)) of Integer;  -- 9 elements
```

---

## **8. Expression Functions**

Ada 2012 introduced **expression functions**, which allow you to **define simple functions** in a **single expression**, similar to lambda functions in other languages.

### **Example: Expression Functions**

```ada
-- Define an expression function
function Square (X : Integer) return Integer is (X * X);

-- Usage
Result : Integer := Square (5); -- Result = 25
```

---

### **Example: Expression Functions in Containers**

```ada
with Ada.Containers.Vectors;

procedure Example is
   package Integer_Vectors is new Ada.Containers.Vectors (Index_Type => Natural, Element_Type => Integer);
   use Integer_Vectors;

   Vec : Vector := [1, 2, 3, 4];

   -- Use an expression function to double each element
   procedure Double_Elements is
      function Double (X : Integer) return Integer is (X * 2);
   begin
      for I in Vec.First_Index .. Vec.Last_Index loop
         Vec.Replace_Element (I, Double (Vec.Element (I)));
      end loop;
   end Double_Elements;
begin
   Double_Elements;
end Example;
```

---

## **9. Aspects and Pragmas**

Aspects (Ada 2012) and implementation-defined pragmas provide **additional control and flexibility** over program behavior.

### **A. Aspect Specifications**

**Aspect specifications** allow you to **attach properties** to entities (e.g., types, subprograms) in a **declarative way**.

#### **Example: Aspect Specifications**

```ada
-- Specify aspects for a procedure (SPARK flow contracts)
procedure My_Procedure with
   Global => (In_Out => My_Variable),
   Depends => (My_Variable =>+ null)  -- new value depends on the old one
is
begin
   My_Variable := My_Variable + 1;
end My_Procedure;
```

---

### **B. New Pragmas**

GNAT provides **implementation-defined pragmas** for **optimization, debugging, and verification**, such as `Loop_Optimize`.

#### **Example: New Pragmas**

```ada
-- GNAT-specific pragma: ask the optimizer to vectorize a loop
procedure Vector_Loop is
   Arr : array (1 .. 100) of Integer := (others => 1);
begin
   for I in Arr'Range loop
      pragma Loop_Optimize (Vector);
      Arr(I) := Arr(I) * 2;
   end loop;
end Vector_Loop;
```

---

## **10. Interoperability with Other Languages**

Ada 2022 **improves interoperability** with **C, C++, and other languages**, making it easier to **integrate Ada with existing codebases**.

### **A. Improved C Interoperability**

Interfacing with C uses the `Import`/`Convention` aspects (Ada 2012 syntax for the older pragmas); Ada 2022 adds no special support for C macros or inline functions.

#### **Example: Interfacing with C**

```ada
-- Declare a C function
function C_Function (X : Integer) return Integer with
   Import,
   Convention => C,
   External_Name => "c_function";

-- Call the C function
Result : Integer := C_Function (42);
```

---

### **B. C++ Interoperability**

GNAT supports **C++ interoperability** through the implementation-defined `CPP` convention (not part of the Ada standard).

#### **Example: Interfacing with C++**

```ada
-- Declare a C++ function
function Cpp_Function (X : Integer) return Integer with
   Import,
   Convention => CPP,
   External_Name => "cpp_function";

-- Call the C++ function
Result : Integer := Cpp_Function (42);
```

---

## **11. Other Notable Features**

### **A. Enhanced String Handling**

Ada 2022 extends **`'Image` to all types** (records, arrays, ...) and lets you customize it with the `Put_Image` aspect. There are no `Split`/`Join` operations on `String`.

#### **Example: New String Operations**

```ada
-- Ada 2022: 'Image works for any type, including records and arrays
type Point is record
   X, Y : Integer;
end record;

P : constant Point := (X => 1, Y => 2);

S : constant String := P'Image;  -- "(X =>  1, Y =>  2)" (GNAT may break lines)
```

---

### **B. Enhanced Array Handling**

Slicing and concatenation have always been part of Ada; Ada 2022 adds **square-bracket array aggregates** (including `[]` for an empty array).

#### **Example: Array Slicing**

```ada
-- Define an array type (bracket aggregates are new in Ada 2022)
type Int_Array is array (Positive range <>) of Integer;
Arr : Int_Array := [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

-- Slice the array (slices have always existed in Ada)
Slice : Int_Array := Arr (1 .. 5);
```

---

### **C. Enhanced Exception Handling**

Exception handling is essentially unchanged in Ada 2022; `raise ... with "message"` dates from Ada 2005.

#### **Example: Enhanced Exception Handling**

```ada
-- Catch specific exceptions
begin
   -- Code that may raise an exception
   raise Constraint_Error with "Custom error message";
exception
   when Constraint_Error =>
      Put_Line ("Caught Constraint_Error");
   when others =>
      Put_Line ("Caught unknown exception");
end;
```

---

### **D. Enhanced Generic Programming**

Ada 2022 introduces **new features for generic programming**, including **more flexible generic parameters** and **default values**.

#### **Example: Default Generic Parameters**

```ada
-- Define a generic package with default parameters
generic
   type T is private;
   with function "+" (Left, Right : T) return T is <>;  -- default actual: the visible "+"
package My_Package is
   -- Package body
end My_Package;

-- Instantiate the package; "+" is taken by default
package Int_Package is new My_Package (T => Integer);
```

---

## **12. Comparison: Ada 2012 vs. Ada 2022**


| **Feature**                    | **Ada 2012**                           | **Ada 2022**                                                             | **Improvement**                                        |
| ------------------------------ | -------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------ |
| **Contract-Based Programming** | Pre/Post, predicates, type invariants, class-wide contracts. | **`Global` aspect**, `Default_Initial_Condition`, `Stable_Properties`. | More precise contracts.                |
| **Parallelism**                | Tasks and protected objects.           | **Parallel blocks and loops**, Jorvik profile, `System.Atomic_Operations`. | Better support for multi-core systems. |
| **Containers**                 | Full container library (since 2005).   | **Container aggregates**, stable views, bounded indefinite holders.     | More convenient data structures.       |
| **Type System**                | Expression functions, conditional expressions. | **Static expression functions**, user-defined literals.        | More compile-time computation.         |
| **Expression Functions**       | Introduced in Ada 2012.                | **Declare expressions**, delta aggregates, `@` target name.             | Shorter, clearer expressions.          |
| **Interoperability**           | `Import`/`Export`/`Convention` aspects. | Mostly unchanged.                                                      | —                                      |
| **String Handling**            | `'Image` for scalars only.             | **`'Image` for all types**, `Put_Image`, `Ada.Strings.Text_Buffers`.     | Easier debugging output.               |
| **Array Handling**             | Parenthesized aggregates.              | **`[ ]` aggregates**, iterated component associations.                  | Clearer aggregates.                    |
| **Exception Handling**         | Unchanged since Ada 2005.              | Unchanged.                                                             | —                                      |
| **Generic Programming**        | Formal defaults with `is <>`.          | Mostly unchanged.                                                      | —                                      |


---

## **13. Migration Guide: Ada 2012 to Ada 2022**

### **A. Backward Compatibility**

Ada 2022 is **largely backward compatible** with Ada 2012, meaning most **Ada 2012 code will compile and run** in Ada 2022 without changes. However, some **new features** may require **adjustments** to fully leverage Ada 2022.

---

### **B. Steps to Migrate**

1. **Update Your Compiler**: Ensure you are using a **GNAT compiler** that supports Ada 2022 (e.g., GNAT 12 or later).
2. **Review New Features**: Familiarize yourself with the **new features** in Ada 2022 and identify areas where they can **improve your code**.
3. **Test Your Code**: Run your **existing code** with the Ada 2022 compiler to check for **compatibility issues**.
4. **Adopt New Features**: Gradually **incorporate new features** (e.g., containers, parallelism) into your codebase.
5. **Update Dependencies**: Ensure your **libraries and dependencies** are compatible with Ada 2022.

---

### **C. Common Migration Issues**


| **Issue**                   | **Cause**                                                      | **Solution**                                                       |
| --------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Compiler Errors**         | Use of **deprecated features** or **syntax changes**.          | Update code to use **Ada 2022 syntax**.                            |
| **Library Incompatibility** | Libraries not yet **updated for Ada 2022**.                    | Check for **updated versions** or **fork and update** the library. |
| **New Warnings**            | Ada 2022 introduces **new warnings** for potential issues.     | Review warnings and **update code** to address them.               |
| **Performance Differences** | Changes in **compiler optimizations** or **runtime behavior**. | Profile your code and **adjust optimizations** as needed.          |


---

## **14. Resources for Learning Ada 2022**

### **A. Official Documentation**


| **Resource**               | **Description**                                          | **Link**                                                                                                 |
| -------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Ada 2022 LRM**           | The **official ISO/IEC 8652:2023 standard**.             | [Ada 2022 LRM](https://www.adaic.org/resources/add_content/standards/22aarm/html/AA-RM.html)             |
| **Ada 2022 Rationale**     | Explanation of the **design decisions** behind Ada 2022. | [Ada 2022 Rationale](https://www.adaic.org/resources/add_content/standards/22aarm/html/AA-RM-INTRO.html) |
| **GNAT 12+ Documentation** | Documentation for **GNAT with Ada 2022 support**.        | [GNAT Docs](https://docs.adacore.com/)                                                                   |


---

### **B. Books and Tutorials**


| **Resource**                                                                                         | **Description**                                   | **Link**                                                                        |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------- |
| [**Programming in Ada 2022**](https://www.amazon.com/Programming-Ada-2012-John-Barnes/dp/1107425139) | **Updated for Ada 2022**, covering new features.  | [Amazon](https://www.amazon.com/Programming-Ada-2012-John-Barnes/dp/1107425139) |
| [**Ada 2022 Tutorials**](https://learn.adacore.com/)                                                 | **Interactive tutorials** for Ada 2022.           | [Learn Ada](https://learn.adacore.com/)                                         |
| [**Ada 2022 Examples**](https://github.com/AdaCore/ada-2022-examples)                                | **Example code** demonstrating Ada 2022 features. | [Ada 2022 Examples](https://github.com/AdaCore/ada-2022-examples)               |


---

### **C. Community Resources**


| **Resource**                                                    | **Description**                               | **Link**                                                   |
| --------------------------------------------------------------- | --------------------------------------------- | ---------------------------------------------------------- |
| [**AdaCore Forums**](https://forums.adacore.com/)               | **Discussions** on Ada 2022 and its features. | [AdaCore Forums](https://forums.adacore.com/)              |
| [**comp.lang.ada**](https://groups.google.com/g/comp.lang.ada)  | **Usenet group** for Ada discussions.         | [comp.lang.ada](https://groups.google.com/g/comp.lang.ada) |
| [**Ada on Reddit**](https://www.reddit.com/r/ada/)              | **Subreddit** for Ada news and discussions.   | [r/ada](https://www.reddit.com/r/ada/)                     |
| [**Ada 2022 GitHub Topics**](https://github.com/topics/ada2022) | **GitHub repositories** tagged with Ada 2022. | [Ada 2022 on GitHub](https://github.com/topics/ada2022)    |


---

## **15. Example: Full Ada 2022 Program**

Here’s a **complete example** demonstrating several Ada 2022 features:

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Containers.Vectors;

procedure Ada_2022_Example is
   -- Use a container library (Vectors)
   package Integer_Vectors is new Ada.Containers.Vectors (Index_Type => Natural, Element_Type => Integer);
   use Integer_Vectors;

   -- Define an expression function
   function Square (X : Integer) return Integer is (X * X);

   -- Define a subtype with a predicate
   subtype Positive_Integer is Integer with
     Dynamic_Predicate => Positive_Integer > 0;

   -- Square every element (iterating by reference with "of")
   procedure Process_Array (Arr : in out Integer_Vectors.Vector) is
   begin
      for E of Arr loop
         E := Square (E);
      end loop;
   end Process_Array;

   Vec : Integer_Vectors.Vector := [1, 2, 3, 4, 5];
begin
   Put_Line ("Original vector:");
   for E of Vec loop
      Put_Line (Integer'Image (E));
   end loop;

   -- Process the vector
   Process_Array (Vec);

   Put_Line ("Squared vector:");
   for E of Vec loop
      Put_Line (Integer'Image (E));
   end loop;
end Ada_2022_Example;
```

---

## **16. Summary of Key Takeaways**

1. **Ada 2022 is a major step forward** for the language, introducing **modern features** while maintaining its **focus on safety, reliability, and maintainability**.
2. **Contract-based programming** is enhanced with **subtype predicates, contract cases, ghost code, and inheritance**.
3. **Parallelism and concurrency** are significantly improved with **parallel loops, atomic types, and distributed tasking**.
4. **Container libraries** provide **standardized, type-safe, and efficient** data structures.
5. **Type system improvements** make Ada more **flexible and expressive**.
6. **Interoperability** with C/C++ is enhanced, making Ada **easier to integrate** with existing codebases.
7. **Ada 2022 is largely backward compatible** with Ada 2012, so **migrating is straightforward**.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue! If you have additional examples or use cases for Ada 2022 features, feel free to share them.