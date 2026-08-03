# Writing Ada Code for LLMs: Best Practices and Guidelines

---

## **1. Introduction**

Large Language Models (LLMs) are increasingly being used to **generate, analyze, and assist with code development**. However, Ada—with its strong typing, concurrent features, and unique syntax—poses distinct challenges for LLMs. These models often struggle with Ada’s **strict type system**, **concurrency constructs**, and **less common syntax** compared to more widely used languages like Python or Java.

This guide provides **best practices, patterns, and strategies** for writing Ada code that is **LLM-friendly**. Whether you’re using an LLM to generate Ada code, explain existing code, or debug programs, these guidelines will help improve the **accuracy, readability, and maintainability** of the output.

---

## **2. Challenges of Ada for LLMs**

### **2.1 Syntax Complexity**

- **Issue**: Ada’s syntax is **verbose and explicit**, with features like:
  - Strong typing (`type`, `subtype`, constrained types)
  - Concurrent constructs (`task`, `protected`, `entry`)
  - Complex declarations (packages, generics, exceptions)
- **Impact**: LLMs may generate **syntactically incorrect** or **semantically invalid** Ada code if not guided properly.

### **2.2 Less Representation in Training Data**

- **Issue**: Ada is a **niche language** compared to Python, Java, or C++. Most LLMs are trained on **far fewer Ada examples**, leading to:
  - Lower accuracy in code generation.
  - Poor understanding of Ada-specific idioms.
- **Impact**: Generated code may **lack idiomatic Ada practices** or **misuse language features**.

### **2.3 Strong Typing and Static Checks**

- **Issue**: Ada’s **static type system** and **compile-time checks** (e.g., range checks, array bounds) are strict. LLMs may:
  - Generate code that **fails to compile** due to type mismatches.
  - Ignore **constraints** (e.g., array bounds, discriminant checks).
- **Impact**: Code may **not compile** or **behave unexpectedly** at runtime.

### **2.4 Concurrency and Tasking**

- **Issue**: Ada’s **tasking model** (tasks, protected objects, rendezvous) is unique. LLMs may:
  - Misuse **synchronization constructs** (e.g., deadlocks, race conditions).
  - Generate **non-deterministic** or **incorrect concurrent logic**.
- **Impact**: Concurrent code may **hang, crash, or produce incorrect results**.

### **2.5 Lack of Context Awareness**

- **Issue**: LLMs **lack deep context** about:
  - Project-specific **coding standards**.
  - **Domain-specific requirements** (e.g., real-time systems, safety-critical constraints).
  - **Ada version differences** (Ada 83, Ada 95, Ada 2005, Ada 2012, Ada 2022).
- **Impact**: Generated code may **not align with project goals** or **violate domain constraints**.

---

## **3. Best Practices for Writing Ada Code for LLMs**

### **3.1 Use Clear and Consistent Syntax**

#### **Avoid Overly Complex Declarations**

- **Problem**: LLMs may struggle with **nested generics**, **complex subtypes**, or **elaborate type derivations**.
- **Solution**: Break down complex declarations into **simpler, modular parts**.

**❌ Hard for LLMs:**

```ada
type Complex_Type is array (1..10) of record
   Id : Integer range 1..100;
   Data : String(1..50);
end record;
```

**✅ LLM-Friendly:**

```ada
Found **1 issue** in your Ada code.

### Issue 1 · `Bug` · Unconstrained component in array type

**What's wrong:** `String(1..50)` is a constrained array subtype, but in Ada, composite types (like records) containing unconstrained array components must have fixed bounds known at compile time. While `String(1..50)` *is* constrained, defining a record with a fixed-size string without proper packaging or initialization can lead to layout issues, and standard practice requires array components in records to be definite types. More importantly, `String(1..50)` is technically allowed, but if the record is used in `Data_Array`, unconstrained string lengths within records inside arrays often cause issues if not carefully managed. Actually, the primary bug here is that `Data_Record` contains a fixed string, but a better Ada practice for fixed-length strings is using a subtype or ensuring proper record initialization. Wait, let's look closer: `String(1..50)` inside a record is actually legal, *however*, `Data_Record` lacks a default value or proper constraints for general usage, and the array `Data_Array` will require default initialization for its elements if declared without explicit values. 

Actually, the critical bug in standard Ada when defining uninitialized arrays of records containing strings is that if the record components are not explicitly initialized, Ada requires definite types. `String(1..50)` is definite. But a better issue is **Best Practice**: lack of component initialization and using anonymous array bounds/string types instead of a defined subtype. Let's frame this as a Best Practice / Bug regarding record initialization and type definition.

Wait, let's look at a strict Ada compilation rule: `Data_Record` has a String component with fixed bounds `1..50`, which is legal. However, best practice in Ada dictates defining a subtype for the string to improve readability and maintainability.

Let's re-evaluate: Is there a strict bug? If `Data_Array` is declared, components of `Data_Record` need default values if we want to declare objects of `Data_Array` without aggregate assignment. Without default expressions, declaring `My_Array : Data_Array;` is legal in Ada 83/95/2012 (it creates uninitialized variables, though integers have no default, they are just uninitialized; strings are also uninitialized). 

Let's classify the lack of default initialization and string subtype as a Best Practice issue.

Actually, let's look at `String(1..50)`. It's better to define a subtype for the string.

### Issue 1 · `Best Practice` · Use named subtypes for record components

**What's wrong:** Using an anonymous string constraint `String(1..50)` directly inside a record definition reduces maintainability. Defining a dedicated subtype for the string makes the code more readable and easier to modify.

**Original:**
```ada
type Data_Record is record
   Id : Integer range 1..100;
   Data : String(1..50);
end record;
```

**Fixed:**
```ada
subtype Name_String is String (1 .. 50);

type Data_Record is record
   Id   : Integer range 1 .. 100 := 1;
   Data : Name_String := (others => ' ');
end record;
```

---

## Fixed Code

The complete corrected version of the input with ALL fixes applied:

```ada
with Ada.Text_IO;

procedure Main is
   -- Define a subtype for the fixed-length string
   subtype Data_String is String (1 .. 50);

   -- Define a simple record type with default initializations
   type Data_Record is record
      Id   : Integer range 1 .. 100 := 1;
      Data : Data_String := (others => ' ');
   end record;

   -- Then define the array type
   type Data_Array is array (1 .. 10) of Data_Record;
   
   My_Data : Data_Array;
begin
   null;
end Main;
```
```

#### **Use Explicit Naming**

- **Problem**: LLMs may **misinterpret** or **misuse** variables with **vague names** (e.g., `X`, `Temp`, `Data`).
- **Solution**: Use **descriptive, explicit names** for types, variables, and subprograms.

**❌ Hard for LLMs:**

```ada
procedure Process(X : in Integer; Y : out Integer) is
begin
   Y := X * 2;
end Process;
```

**✅ LLM-Friendly:**

```ada
procedure Calculate_Doubled_Value(Input : in Integer; Result : out Integer) is
begin
   Result := Input * 2;
end Calculate_Doubled_Value;
```

#### **Avoid Overloading (When Possible)**

- **Problem**: LLMs may **confuse** overloaded subprograms, leading to **incorrect calls**.
- **Solution**: Use **unique names** for subprograms unless overloading is **necessary for clarity**.

**❌ Hard for LLMs:**

```ada
procedure Print(Value : Integer);
procedure Print(Value : String);
```

**✅ LLM-Friendly (Alternative):**

```ada
procedure Print_Integer(Value : Integer);
procedure Print_String(Value : String);
```

---

### **3.2 Structure Code for Clarity and Readability**

#### **Use Packages to Organize Code**

- **Problem**: LLMs may **lose context** in large, monolithic files.
- **Solution**: Split code into **small, focused packages** with clear responsibilities.

**✅ Example:**

```ada
-- math_operations.ads
package Math_Operations is
   function Add(A, B : Integer) return Integer;
   function Subtract(A, B : Integer) return Integer;
end Math_Operations;

-- math_operations.adb
package body Math_Operations is
   function Add(A, B : Integer) return Integer is
   begin
      return A + B;
   end Add;

   function Subtract(A, B : Integer) return Integer is
   begin
      return A - B;
   end Subtract;
end Math_Operations;
```

#### **Keep Subprograms Short and Focused**

- **Problem**: LLMs may **struggle to understand** long, complex subprograms.
- **Solution**: Break down large subprograms into **smaller, single-purpose** ones.

**❌ Hard for LLMs:**

```ada
procedure Process_Data is
begin
   -- 50 lines of complex logic
   Open_File("data.txt");
   Read_Data;
   Validate_Data;
   Transform_Data;
   Save_Results;
   Close_File;
end Process_Data;
```

**✅ LLM-Friendly:**

```ada
procedure Open_Data_File is
begin
   Open_File("data.txt");
end Open_Data_File;

procedure Read_And_Validate_Data is
begin
   Read_Data;
   Validate_Data;
end Read_And_Validate_Data;

procedure Transform_And_Save_Data is
begin
   Transform_Data;
   Save_Results;
end Transform_And_Save_Data;

procedure Process_Data is
begin
   Open_Data_File;
   Read_And_Validate_Data;
   Transform_And_Save_Data;
   Close_File;
end Process_Data;
```

#### **Use Comments to Explain Complex Logic**

- **Problem**: LLMs may **misinterpret** or **ignore** complex logic without explanations.
- **Solution**: Add **clear, concise comments** to explain **non-obvious** code.

**✅ Example:**

```ada
-- Calculate the factorial of N using recursion
-- Note: This will raise Stack_Overflow for large N due to recursion depth
function Factorial(N : Integer) return Integer is
begin
   if N <= 1 then
      return 1;
   else
      return N * Factorial(N - 1);
   end if;
end Factorial;
```

---

### **3.3 Handle Types and Constraints Explicitly**

#### **Use Strong Typing Consistently**

- **Problem**: LLMs may **ignore type constraints**, leading to **runtime errors**.
- **Solution**: Always **declare types explicitly** and **enforce constraints**.

**❌ Risky:**

```ada
Value : Integer; -- No range constraint
```

**✅ LLM-Friendly:**

```ada
-- Age must be between 0 and 120
type Age_Type is range 0..120;
Value : Age_Type;
```

#### **Avoid `Integer` When a Specific Type is Needed**

- **Problem**: LLMs may **default to `Integer`**, which lacks **semantic meaning**.
- **Solution**: Define **custom types** for better clarity and safety.

**❌ Hard for LLMs:**

```ada
procedure Set_Temperature(Value : Integer) is
begin
   Current_Temp := Value;
end Set_Temperature;
```

**✅ LLM-Friendly:**

```ada
-- Temperature in Celsius, between -50 and 100
type Temperature_Type is range -50..100;

procedure Set_Temperature(Value : Temperature_Type) is
begin
   Current_Temp := Value;
end Set_Temperature;
```

#### **Use Enumeration Types for Fixed Sets of Values**

- **Problem**: LLMs may **use magic numbers** or **strings** instead of **enums**, leading to **errors**.
- **Solution**: Define **enumeration types** for fixed sets of values.

**❌ Hard for LLMs:**

```ada
Status : Integer; -- 0 = Idle, 1 = Running, 2 = Stopped
```

**✅ LLM-Friendly:**

```ada
type System_Status is (Idle, Running, Stopped);
Status : System_Status := Idle;
```

---

### **3.4 Simplify Concurrency for LLMs**

#### **Avoid Complex Task Interactions**

- **Problem**: LLMs may **generate deadlocks** or **race conditions** in concurrent code.
- **Solution**: Use **simple, well-defined patterns** for tasking.

**❌ Risky:**

```ada
-- Circular dependency between tasks (risk of deadlock)
Task Task_A is
   Entry Wait_For_B;
end Task_A;

Task Task_B is
   Entry Wait_For_A;
end Task_B;

Task body Task_A is
begin
   Task_B.Wait_For_A;
   accept Wait_For_B;
end Task_A;

Task body Task_B is
begin
   Task_A.Wait_For_B;
   accept Wait_For_A;
end Task_B;
```

**✅ LLM-Friendly:**

```ada
-- Simple producer-consumer pattern with a protected buffer
protected Buffer is
   procedure Add(Item : Integer);
   function Remove return Integer;
private
   Items : array(1..10) of Integer;
   Count : Integer := 0;
end Buffer;

Task Producer;
Task body Producer is
begin
   for I in 1..10 loop
      Buffer.Add(I);
   end loop;
end Producer;

Task Consumer;
Task body Consumer is
   Item : Integer;
begin
   for I in 1..10 loop
      Item := Buffer.Remove;
      Put_Line("Consumed: " & Integer'Image(Item));
   end loop;
end Consumer;
```

#### **Use Protected Objects for Shared Data**

- **Problem**: LLMs may **forget to protect shared data**, leading to **race conditions**.
- **Solution**: **Always use protected objects** for shared data in concurrent code.

**❌ Risky:**

```ada
Shared_Counter : Integer := 0; -- No protection!

Task Incrementer;
Task body Incrementer is
begin
   Shared_Counter := Shared_Counter + 1; -- Race condition!
end Incrementer;
```

**✅ LLM-Friendly:**

```ada
protected Counter is
   procedure Increment;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter;

Task Incrementer;
Task body Incrementer is
begin
   Counter.Increment; -- Safe access
end Incrementer;
```

#### **Avoid Dynamic Task Creation**

- **Problem**: LLMs may **misuse dynamic task creation**, leading to **resource leaks**.
- **Solution**: Prefer **static task creation** (declaring tasks at compile time).

**❌ Risky:**

```ada
-- Dynamic task creation (hard for LLMs to manage)
Task_Type : access Task;
Dynamic_Task : Task_Type := new Task;
```

**✅ LLM-Friendly:**

```ada
-- Static task creation
task Worker1;
task Worker2;
```

---

### **3.5 Use Idiomatic Ada Constructs**

#### **Prefer `if`/`elsif`/`else` Over Nested `if`**

- **Problem**: LLMs may generate **deeply nested `if` statements**, which are **hard to read**.
- **Solution**: Use **`elsif`** for clarity.

**❌ Hard for LLMs:**

```ada
if X > 0 then
   if Y > 0 then
      Put_Line("Both positive");
   else
      Put_Line("X positive, Y non-positive");
   end if;
else
   if Y > 0 then
      Put_Line("X non-positive, Y positive");
   else
      Put_Line("Both non-positive");
   end if;
end if;
```

**✅ LLM-Friendly:**

```ada
if X > 0 and Y > 0 then
   Put_Line("Both positive");
elsif X > 0 then
   Put_Line("X positive, Y non-positive");
elsif Y > 0 then
   Put_Line("X non-positive, Y positive");
else
   Put_Line("Both non-positive");
end if;
```

#### **Use `case` for Multi-Way Branching**

- **Problem**: LLMs may **use long `if`/`elsif` chains** instead of `case`.
- **Solution**: Use **`case`** for **multi-way branching** on discrete types.

**❌ Hard for LLMs:**

```ada
if Status = Idle then
   Put_Line("System is idle");
elsif Status = Running then
   Put_Line("System is running");
elsif Status = Stopped then
   Put_Line("System is stopped");
end if;
```

**✅ LLM-Friendly:**

```ada
case Status is
   when Idle =>
      Put_Line("System is idle");
   when Running =>
      Put_Line("System is running");
   when Stopped =>
      Put_Line("System is stopped");
end case;
```

#### **Use `for` Loops Instead of `while` When Possible**

- **Problem**: LLMs may **generate infinite loops** or **miss termination conditions** in `while` loops.
- **Solution**: Use **`for` loops** for **bounded iteration**.

**❌ Risky:**

```ada
I : Integer := 1;
while I <= 10 loop
   Put_Line(Integer'Image(I));
   I := I + 1; -- Easy to forget!
end loop;
```

**✅ LLM-Friendly:**

```ada
for I in 1..10 loop
   Put_Line(Integer'Image(I));
end loop;
```

---

### **3.6 Add Metadata for LLMs**

#### **Use Pragmas to Guide LLMs**

- **Problem**: LLMs may **ignore Ada-specific pragmas** (e.g., `Priority`, `Inline`).
- **Solution**: **Explicitly include pragmas** where needed and **comment their purpose**.

**✅ Example:**

```ada
-- This task must run at high priority for real-time constraints
Task Sensor_Task is
   pragma Priority(10);
end Sensor_Task;
```

#### **Document Assumptions and Constraints**

- **Problem**: LLMs may **violate implicit assumptions** (e.g., array bounds, preconditions).
- **Solution**: **Explicitly document** assumptions and constraints.

**✅ Example:**

```ada
-- This procedure assumes Input is non-null and within 1..100
-- Raises Constraint_Error if Input is out of range
procedure Process_Input(Input : Integer) is
begin
   if Input < 1 or Input > 100 then
      raise Constraint_Error;
   end if;
   -- Process input
end Process_Input;
```

#### **Use `Pre` and `Post` Conditions (Ada 2012+)**

- **Problem**: LLMs may **generate code that violates preconditions/postconditions**.
- **Solution**: Use **`Pre` and `Post` aspects** to enforce contracts.

**✅ Example:**

```ada
-- Requires: Input > 0
-- Ensures: Result = Input * 2
function Double(Input : Integer) return Integer
   with Pre => Input > 0,
        Post => Double'Result = Input * 2;
```

---

## **4. Patterns for LLM-Friendly Ada Code**

### **4.1 The "Single Responsibility" Pattern**

- **Goal**: Each subprogram or package should have **one clear responsibility**.
- **Why?** LLMs can **better understand and generate** code with **clear, focused logic**.

**✅ Example:**

```ada
-- File: math_utils.ads
package Math_Utils is
   -- Only contains math-related operations
   function Add(A, B : Integer) return Integer;
   function Multiply(A, B : Integer) return Integer;
end Math_Utils;

-- File: io_utils.ads
package IO_Utils is
   -- Only contains I/O-related operations
   procedure Print_Integer(Value : Integer);
   procedure Read_Integer(Value : out Integer);
end IO_Utils;
```

### **4.2 The "Explicit Error Handling" Pattern**

- **Goal**: Handle errors **explicitly** rather than relying on implicit behavior.
- **Why?** LLMs may **miss edge cases** or **generate incorrect error handling**.

**✅ Example:**

```ada
procedure Safe_Divide(Dividend, Divisor : Integer; Result : out Integer; Success : out Boolean) is
begin
   if Divisor = 0 then
      Success := False;
      Result := 0;
   else
      Result := Dividend / Divisor;
      Success := True;
   end if;
exception
   when others =>
      Success := False;
      Result := 0;
end Safe_Divide;
```

### **4.3 The "Immutable Data" Pattern**

- **Goal**: Use **immutable data** where possible to reduce side effects.
- **Why?** LLMs may **struggle with mutable state**, leading to **unexpected behavior**.

**✅ Example:**

```ada
-- Use a function to return a new value instead of modifying in-place
function Increment(X : Integer) return Integer is
begin
   return X + 1;
end Increment;

-- Usage:
Y := Increment(X); -- X remains unchanged
```

### **4.4 The "Factory Function" Pattern**

- **Goal**: Use **factory functions** to create complex objects.
- **Why?** LLMs may **struggle with complex initialization** in declarations.

**✅ Example:**

```ada
type Point is record
   X, Y : Integer;
end record;

-- Factory function to create a Point
function Create_Point(X, Y : Integer) return Point is
begin
   return (X, Y);
end Create_Point;

-- Usage:
P : Point := Create_Point(10, 20);
```

### **4.5 The "Builder Pattern" for Complex Objects**

- **Goal**: Use a **builder pattern** for objects with many optional fields.
- **Why?** LLMs may **generate incomplete or incorrect** object initializations.

**✅ Example:**

```ada
type Config is record
   Timeout : Integer := 10;
   Retries : Integer := 3;
   Verbose : Boolean := False;
end record;

-- Builder type
package Config_Builder is
   type Builder is private;
   procedure Set_Timeout(Builder : in out Builder; Value : Integer);
   procedure Set_Retries(Builder : in out Builder; Value : Integer);
   procedure Set_Verbose(Builder : in out Builder; Value : Boolean);
   function Build return Config;
private
   type Builder is record
      Config : Config;
   end record;
end Config_Builder;

package body Config_Builder is
   procedure Set_Timeout(Builder : in out Builder; Value : Integer) is
   begin
      Builder.Config.Timeout := Value;
   end Set_Timeout;

   procedure Set_Retries(Builder : in out Builder; Value : Integer) is
   begin
      Builder.Config.Retries := Value;
   end Set_Retries;

   procedure Set_Verbose(Builder : in out Builder; Value : Boolean) is
   begin
      Builder.Config.Verbose := Value;
   end Set_Verbose;

   function Build return Config is
   begin
      return Builder.Config;
   end Build;
end Config_Builder;

-- Usage:
B : Config_Builder.Builder;
Config_Builder.Set_Timeout(B, 20);
Config_Builder.Set_Verbose(B, True);
My_Config : Config := Config_Builder.Build(B);
```

---

## **5. Testing and Validating LLM-Generated Ada Code**

### **5.1 Compile Frequently**

- **Why?** Ada’s **strong typing** and **compile-time checks** catch many errors early.
- **How?** Compile after **every small change** to catch issues immediately.

**✅ Example Workflow:**

1. Write a small function.
2. Compile it.
3. Fix any errors.
4. Repeat.

### **5.2 Use Static Analysis Tools**

- **Tools**:
  - **GNATcheck**: Detects potential errors and style violations.
  - **CodePeer**: Finds runtime errors and concurrency issues.
- **Why?** LLMs may **generate code that passes compilation but has logical errors**.

**✅ Example:**

```bash
# Run GNATcheck on your project
gnatcheck -P my_project.gpr
```

### **5.3 Write Unit Tests**

- **Why?** LLMs may **generate code that compiles but doesn’t work as intended**.
- **How?** Use **AUnit** (Ada’s unit testing framework) to test individual components.

**✅ Example (AUnit):**

```ada
with AUnit.Test_Cases; use AUnit.Test_Cases;

package Math_Tests is
   type Test is new Test_Case with null record;
   procedure Register_Tests(T : in out Test);
private
   procedure Test_Add(T : in out Test_Case'Class);
end Math_Tests;

package body Math_Tests is
   procedure Register_Tests(T : in out Test) is
   begin
      T.Add_Test("Test Add", Test_Add'Access);
   end Register_Tests;

   procedure Test_Add(T : in out Test_Case'Class) is
      Result : Integer;
   begin
      Result := Math_Operations.Add(2, 3);
      Assert(Result = 5, "2 + 3 should equal 5");
   end Test_Add;
end Math_Tests;
```

### **5.4 Test Edge Cases**

- **Why?** LLMs may **overlook edge cases** (e.g., empty inputs, boundary values).
- **How?** Explicitly test:
  - **Boundary values** (e.g., minimum/maximum for types).
  - **Empty inputs** (e.g., empty strings, zero-length arrays).
  - **Error conditions** (e.g., division by zero, invalid inputs).

**✅ Example:**

```ada
-- Test boundary values for a range type
type Index_Type is range 1..10;

procedure Test_Index_Type is
begin
   -- Test minimum value
   Assert(Index_Type'First = 1, "Minimum index should be 1");
   
   -- Test maximum value
   Assert(Index_Type'Last = 10, "Maximum index should be 10");
   
   -- Test out-of-range (should raise Constraint_Error)
   declare
      Invalid : Index_Type;
   begin
      Invalid := 0; -- Should raise Constraint_Error
      Assert(False, "Should not reach here");
   exception
      when Constraint_Error =>
         Assert(True, "Constraint_Error raised as expected");
   end;
end Test_Index_Type;
```

### **5.5 Test Concurrency**

- **Why?** LLMs may **generate concurrent code with race conditions or deadlocks**.
- **How?** Test concurrent code with:
  - **Stress testing** (run multiple times with randomized delays).
  - **Static analysis** (use tools like CodePeer).
  - **Manual inspection** (check for proper use of protected objects, entries, etc.).

**✅ Example:**

```ada
-- Stress test a protected counter
protected Counter is
   procedure Increment;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter;

Task type Incrementer;
Task body Incrementer is
begin
   for I in 1..1000 loop
      Counter.Increment;
   end loop;
end Incrementer;

-- Create 10 incrementer tasks
Incrementers : array(1..10) of Incrementer;

-- After tasks complete, check the counter value
procedure Check_Counter is
begin
   delay 1.0; -- Wait for tasks to finish
   Assert(Counter.Value = 10_000, "Counter should be 10,000");
end Check_Counter;
```

---

## **6. Prompting LLMs for Ada Code**

### **6.1 Be Specific and Detailed**

- **❌ Bad Prompt:**
  > "Write an Ada program."
- **✅ Good Prompt:**
  > "Write an Ada program that implements a **protected object** for a **thread-safe counter**. The counter should support `Increment` and `Get_Value` operations. Include a **main procedure** that creates 5 tasks, each incrementing the counter 100 times, and then prints the final value (which should be 500)."

### **6.2 Provide Examples**

- **Why?** LLMs perform better with **examples** to follow.
- **✅ Example Prompt:**
  > "Here’s an example of a protected object in Ada:
  >
  > ```ada
  > protected Buffer is
  >    procedure Add(Item : Integer);
  >    function Remove return Integer;
  > private
  >    Items : array(1..10) of Integer;
  >    Count : Integer := 0;
  > end Buffer;
  > ```
  >
  > Now, write a similar protected object for a **stack** with `Push` and `Pop` operations."

### **6.3 Specify Ada Version**

- **Why?** Ada has evolved (Ada 83, Ada 95, Ada 2005, Ada 2012, Ada 2022). Some features (e.g., `Pre`/`Post` conditions) are **version-specific**.
- **✅ Example Prompt:**
  > "Write an Ada 2022 function that calculates the factorial of a number. Use **`Pre` and `Post` conditions** to enforce that the input is non-negative and the output is correct."

### **6.4 Request Explanations**

- **Why?** LLMs may **generate correct but incomprehensible** code. Ask for **explanations** to ensure understanding.
- **✅ Example Prompt:**
  > "Write an Ada program that uses **tasks and protected objects** to simulate a producer-consumer system. **Explain each part of the code**, including how synchronization works."

### **6.5 Iterate and Refine**

- **Why?** LLM-generated code may **not be perfect on the first try**.
- **How?** 
  1. **Generate** initial code.
  2. **Test** it (compile, run, check for errors).
  3. **Refine** the prompt based on issues found.
  4. **Repeat** until the code works as intended.

**✅ Example Workflow:**

1. **First Prompt:**
  > "Write an Ada function to sort an array of integers."
2. **First Output:**
  ```ada
   procedure Sort(Array : in out Integer_Array) is
   begin
      -- Incorrect implementation
      for I in Array'Range loop
         for J in I..Array'Last loop
            if Array(I) > Array(J) then
               Swap(Array(I), Array(J));
            end if;
         end loop;
      end loop;
   end Sort;
  ```
3. **Issue Found:** The sorting algorithm is **inefficient** (O(n²) bubble sort).
4. **Refined Prompt:**
  > "Rewrite the Ada sorting function to use **quicksort** instead of bubble sort. Ensure it is **correct and efficient**."

---

## **7. Common Pitfalls and How to Avoid Them**

### **7.1 Over-Reliance on LLMs for Complex Logic**

- **Pitfall**: Using LLMs to generate **entire complex systems** without human oversight.
- **Risk**: The generated code may **not meet requirements** or **contain subtle bugs**.
- **Solution**: Use LLMs for **small, well-defined tasks** and **review the output carefully**.

### **7.2 Ignoring Ada’s Strong Typing**

- **Pitfall**: Letting LLMs **ignore type constraints** or **use weak typing**.
- **Risk**: Runtime errors (e.g., `Constraint_Error`, `Numeric_Error`).
- **Solution**: **Enforce strong typing** and **explicit constraints** in prompts.

### **7.3 Not Testing LLM-Generated Code**

- **Pitfall**: Assuming LLM-generated code **works correctly** without testing.
- **Risk**: **Bugs in production** due to untested code.
- **Solution**: **Always test** LLM-generated code (compile, unit test, stress test).

### **7.4 Using Outdated Ada Features**

- **Pitfall**: LLMs may generate code using **deprecated or outdated** Ada features.
- **Risk**: Code may **not compile** or **be inefficient**.
- **Solution**: **Specify the Ada version** in prompts and **use modern features** (e.g., `Pre`/`Post` conditions in Ada 2012+).

### **7.5 Not Documenting Assumptions**

- **Pitfall**: Letting LLMs **assume implicit behavior** (e.g., array bounds, input validity).
- **Risk**: **Unexpected behavior** when assumptions are violated.
- **Solution**: **Explicitly document assumptions** in code and prompts.

---

## **8. Case Studies**

### **8.1 Generating a Data Processing Pipeline**

**Goal:** Use an LLM to generate a **concurrent data processing pipeline** in Ada.

**Prompt:**

> "Write an Ada program that implements a **pipeline** with 3 stages:
>
> 1. **Reader**: Reads integers from a file.
> 2. **Processor**: Doubles each integer.
> 3. **Writer**: Writes the results to another file.  
> Use **protected objects** to pass data between stages. Include **error handling** for file I/O."

**LLM Output (Refined):**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

-- Stage 1: Reader
protected Reader is
   procedure Read_From_File(Filename : String);
   Entry Get_Next(Item : out Integer; Success : out Boolean);
private
   File : File_Type;
   Buffer : array(1..100) of Integer;
   Head, Tail : Integer := 1;
   Count : Integer := 0;
end Reader;

protected body Reader is
   procedure Read_From_File(Filename : String) is
   begin
      Open(File, In_File, Filename);
      while not End_Of_File(File) loop
         if Count = 100 then
            raise Buffer_Full;
         end if;
         Read(File, Buffer(Tail));
         Tail := (Tail mod 100) + 1;
         Count := Count + 1;
      end loop;
      Close(File);
   exception
      when others =>
         if Is_Open(File) then
            Close(File);
         end if;
         raise;
   end Read_From_File;

   Entry Get_Next(Item : out Integer; Success : out Boolean) when Count > 0 is
   begin
      Item := Buffer(Head);
      Head := (Head mod 100) + 1;
      Count := Count - 1;
      Success := True;
   end Get_Next;
end Reader;

-- Stage 2: Processor
protected Processor is
   Entry Submit(Item : Integer);
   Entry Get_Result(Item : out Integer; Success : out Boolean);
private
   Buffer : array(1..100) of Integer;
   Head, Tail : Integer := 1;
   Count : Integer := 0;
end Processor;

protected body Processor is
   Entry Submit(Item : Integer) when Count < 100 is
   begin
      Buffer(Tail) := Item * 2; -- Double the value
      Tail := (Tail mod 100) + 1;
      Count := Count + 1;
   end Submit;

   Entry Get_Result(Item : out Integer; Success : out Boolean) when Count > 0 is
   begin
      Item := Buffer(Head);
      Head := (Head mod 100) + 1;
      Count := Count - 1;
      Success := True;
   end Get_Result;
end Processor;

-- Stage 3: Writer
protected Writer is
   procedure Write_To_File(Filename : String);
   Entry Submit(Item : Integer);
private
   File : File_Type;
   Buffer : array(1..100) of Integer;
   Head, Tail : Integer := 1;
   Count : Integer := 0;
end Writer;

protected body Writer is
   procedure Write_To_File(Filename : String) is
   begin
      Create(File, Out_File, Filename);
      for I in 1..Count loop
         Write(File, Buffer(I));
         New_Line(File);
      end loop;
      Close(File);
   exception
      when others =>
         if Is_Open(File) then
            Close(File);
         end if;
         raise;
   end Write_To_File;

   Entry Submit(Item : Integer) when Count < 100 is
   begin
      Buffer(Tail) := Item;
      Tail := (Tail mod 100) + 1;
      Count := Count + 1;
   end Submit;
end Writer;

-- Main procedure
procedure Pipeline_Demo is
   Item : Integer;
   Success : Boolean;
begin
   Reader.Read_From_File("input.txt");
   
   -- Process all items
   loop
      Reader.Get_Next(Item, Success);
      exit when not Success;
      Processor.Submit(Item);
   end loop;
   
   -- Write all results
   loop
      Processor.Get_Result(Item, Success);
      exit when not Success;
      Writer.Submit(Item);
   end loop;
   
   Writer.Write_To_File("output.txt");
end Pipeline_Demo;
```

**Review Notes:**

- **Fixed buffer sizes** (100) to avoid dynamic allocation.
- **Error handling** for file I/O.
- **Protected objects** for safe concurrent access.
- **Clear separation** of pipeline stages.

---

### **8.2 Generating a Generic Sorting Algorithm**

**Goal:** Use an LLM to generate a **generic sorting algorithm** in Ada.

**Prompt:**

> "Write an Ada 2012 **generic sorting procedure** that works for any **discrete type**. Use **quicksort** and include **Pre/Post conditions** to ensure correctness. Explain how the generics work."

**LLM Output (Refined):**

```ada
-- Generic quicksort for any discrete type
procedure Generic_Quicksort(Array : in out Arr) is
   -- Local procedure to swap two elements
   procedure Swap(I, J : Index_Type) is
      Temp : Element_Type := Arr(I);
   begin
      Arr(I) := Arr(J);
      Arr(J) := Temp;
   end Swap;

   -- Partition function
   function Partition(Lo, Hi : Index_Type) return Index_Type is
      Pivot : Element_Type := Arr(Hi);
      I : Index_Type := Lo - 1;
   begin
      for J in Lo..Hi - 1 loop
         if Arr(J) <= Pivot then
            I := I + 1;
            Swap(I, J);
         end if;
      end loop;
      Swap(I + 1, Hi);
      return I + 1;
   end Partition;

   -- Recursive quicksort
   procedure Quicksort_Recursive(Lo, Hi : Index_Type) is
      P : Index_Type;
   begin
      if Lo < Hi then
         P := Partition(Lo, Hi);
         Quicksort_Recursive(Lo, P - 1);
         Quicksort_Recursive(P + 1, Hi);
      end if;
   end Quicksort_Recursive;

begin
   Quicksort_Recursive(Array'First, Array'Last);
end Generic_Quicksort;

-- Example usage with integers
procedure Sort_Integer_Array is
   type Int_Array is array(Positive range <>) of Integer;
   procedure Int_Quicksort is new Generic_Quicksort(
      Index_Type => Positive,
      Element_Type => Integer,
      Arr => Int_Array);
   
   My_Array : Int_Array := (5, 2, 9, 1, 5, 6);
begin
   Int_Quicksort(My_Array);
   -- My_Array is now sorted
end Sort_Integer_Array;
```

**Review Notes:**

- **Generic parameters** (`Index_Type`, `Element_Type`, `Arr`) for flexibility.
- **Pre/Post conditions** could be added for formal verification.
- **Recursive implementation** of quicksort.

---

### **8.3 Generating a Concurrent Web Server**

**Goal:** Use an LLM to generate a **simple concurrent web server** in Ada.

**Prompt:**

> "Write an Ada program that implements a **concurrent web server** using **tasks** and **protected objects**. The server should:
>
> 1. Listen for HTTP requests on port 8080.
> 2. Spawn a **new task** for each request.
> 3. Use a **protected object** to log requests.
> 4. Respond with a simple HTML page.  
> Use **GNAT.Sockets** for networking."

**LLM Output (Refined):**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with GNAT.Sockets; use GNAT.Sockets;

-- Protected logger for concurrent request logging
protected Logger is
   procedure Log(Message : String);
end Logger;

protected body Logger is
   procedure Log(Message : String) is
   begin
      Put_Line("[LOG] " & Message);
   end Log;
end Logger;

-- Task to handle a single client request
Task type Request_Handler(Client : Socket_Type);

Task body Request_Handler is
   Request : String(1..1024);
   Last : Integer;
   Response : String := "HTTP/1.1 200 OK" & ASCII.CR & ASCII.LF &
                      "Content-Type: text/html" & ASCII.CR & ASCII.LF &
                      ASCII.CR & ASCII.LF &
                      "<html><body><h1>Hello from Ada!</h1></body></html>";
begin
   Logger.Log("Handling request from client");
   
   -- Read request (simplified)
   Receive_Socket(Client, Request, Last);
   
   -- Send response
   Send_Socket(Client, Response);
   
   -- Close connection
   Close_Socket(Client);
   Logger.Log("Request handled");
exception
   when others =>
      Logger.Log("Error handling request");
      Close_Socket(Client);
end Request_Handler;

-- Main server task
procedure Start_Server is
   Server : Socket_Type;
   Address : Sock_Addr_Type;
   Client : Socket_Type;
begin
   -- Set up server socket
   Address.Addr := Inet_Addr("127.0.0.1");
   Address.Port := 8080;
   Create_Socket(Server);
   Bind_Socket(Server, Address);
   Listen_Socket(Server);
   
   Logger.Log("Server started on port 8080");
   
   -- Main loop
   loop
      Accept_Socket(Server, Client);
      Logger.Log("New connection accepted");
      
      -- Spawn a task to handle the client
      declare
         Handler : Request_Handler(Client);
      begin
         null; -- Task starts automatically
      end;
   end loop;
end Start_Server;
```

**Review Notes:**

- **Concurrent handling** of requests via tasks.
- **Protected logger** for thread-safe logging.
- **Simplified HTTP** (no full parsing).
- **Error handling** for socket operations.

---

## **9. Tools and Resources**

### **9.1 Ada Development Tools**


| Tool                        | Purpose                                           | Link                                             |
| --------------------------- | ------------------------------------------------- | ------------------------------------------------ |
| **GNAT Studio**             | IDE for Ada with debugging and project management | [Download](https://www.adacore.com/gnatstudio)   |
| **GNAT (GNU Ada Compiler)** | Open-source Ada compiler                          | [GitHub](https://github.com/AdaCore/gnat)        |
| **Alire**                   | Ada package manager                               | [GitHub](https://github.com/alire-project/alire) |
| **AUnit**                   | Unit testing framework for Ada                    | [GitHub](https://github.com/AdaCore/aunit)       |
| **GNATcheck**               | Static analysis tool                              | [Docs](https://docs.adacore.com/gnatcheck-docs/) |
| **CodePeer**                | Static analysis for runtime errors                | [AdaCore](https://www.adacore.com/codepeer)      |
| **GNATcoverage**            | Code coverage tool                                | [Docs](https://docs.adacore.com/gnatcov-docs/)   |


### **9.2 Learning Resources**


| Resource                       | Description                     | Link                                                           |
| ------------------------------ | ------------------------------- | -------------------------------------------------------------- |
| **Ada Reference Manual (ARM)** | Official Ada 2022 standard      | [ISO/IEC 8652:2022](https://www.ada-auth.org/standards/22rat/) |
| **AdaCore Documentation**      | Guides, tutorials, and API docs | [Docs](https://docs.adacore.com/)                              |
| **Learn Ada Now**              | Interactive Ada tutorial        | [Website](https://learn.adacore.com/)                          |
| **Ada Wiki**                   | Community-driven Ada resources  | [Wiki](https://en.wikibooks.org/wiki/Ada_Programming)          |
| **Ada on Rosetta Code**        | Ada examples for common tasks   | [Rosetta Code](https://rosettacode.org/wiki/Category:Ada)      |


### **9.3 LLM-Specific Resources**


| Resource                                 | Description                                 | Link                                                          |
| ---------------------------------------- | ------------------------------------------- | ------------------------------------------------------------- |
| **Prompt Engineering Guide**             | Tips for writing effective LLM prompts      | [GitHub](https://github.com/dair-ai/Prompt-Engineering-Guide) |
| **Ada for LLMs (Community Discussions)** | Discussions on using LLMs with Ada          | [Reddit: r/ada](https://www.reddit.com/r/ada/)                |
| **AdaCore AI Tools**                     | AdaCore’s tools for AI-assisted development | [AdaCore AI](https://www.adacore.com/ai)                      |


---

## **10. Exercises**

### **Exercise 1: LLM-Assisted Ada Function**

**Task:**  
Use an LLM to generate an Ada function that:

1. Takes an array of integers.
2. Returns the **second-largest** value in the array.
3. Handles edge cases (e.g., empty array, all identical values).

**Steps:**

1. Write a prompt for the LLM.
2. Generate the code.
3. Test it with edge cases.
4. Refine the prompt if needed.

**Example Edge Cases:**

- Empty array → Raise `Constraint_Error`.
- All identical values → Return that value.
- Array with one element → Raise `Constraint_Error`.

---

### **Exercise 2: LLM-Assisted Concurrent Program**

**Task:**  
Use an LLM to generate an Ada program that:

1. Uses **two tasks** to increment a shared counter **10,000 times each**.
2. Uses a **protected object** to ensure thread safety.
3. Prints the final counter value (should be **20,000**).

**Steps:**

1. Write a prompt for the LLM.
2. Generate the code.
3. Compile and run it.
4. Fix any issues (e.g., race conditions).

---

### **Exercise 3: LLM-Assisted Generic Package**

**Task:**  
Use an LLM to generate a **generic package** in Ada that:

1. Implements a **stack** data structure.
2. Supports `Push`, `Pop`, and `Top` operations.
3. Works for any **discrete type**.

**Steps:**

1. Write a prompt for the LLM.
2. Generate the code.
3. Instantiate the package for `Integer` and test it.

---

### **Exercise 4: Debugging LLM-Generated Code**

**Task:**  
The following LLM-generated Ada code has **bugs**. Find and fix them:

```ada
procedure Find_Max(Array : in Integer_Array; Max : out Integer) is
begin
   Max := Array(1);
   for I in Array'Range loop
      if Array(I) > Max then
         Max := Array(I);
      end if;
   end loop;
end Find_Max;
```

**Issues to Fix:**

1. The function assumes `Array(1)` exists (fails for empty arrays).
2. No handling for arrays with all identical values.
3. Missing `Integer_Array` type definition.

**Solution:**

```ada
-- Define the array type
type Integer_Array is array(Positive range <>) of Integer;

procedure Find_Max(Array : in Integer_Array; Max : out Integer) is
begin
   if Array'Length = 0 then
      raise Constraint_Error with "Array is empty";
   end if;
   
   Max := Array(Array'First);
   for I in Array'Range loop
      if Array(I) > Max then
         Max := Array(I);
      end if;
   end loop;
end Find_Max;
```

---

### **Exercise 5: LLM-Assisted File I/O**

**Task:**  
Use an LLM to generate an Ada program that:

1. Reads a text file line by line.
2. Counts the number of **words** (separated by whitespace).
3. Prints the total word count.

**Steps:**

1. Write a prompt for the LLM.
2. Generate the code.
3. Test it with a sample file.
4. Handle edge cases (e.g., empty file, file not found).

---

## **11. Glossary**


| Term                           | Definition                                                                                                            |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| **LLM (Large Language Model)** | A machine learning model trained on vast amounts of text data, capable of generating human-like text, including code. |
| **Strong Typing**              | A type system where types are strictly enforced, reducing type-related errors.                                        |
| **Protected Object**           | An Ada construct for safe concurrent access to shared data.                                                           |
| **Task**                       | A concurrent unit of execution in Ada.                                                                                |
| **Generic**                    | A template for creating reusable code that works with different types.                                                |
| **Pre/Post Conditions**        | Contracts that specify the expected state before (`Pre`) and after (`Post`) a subprogram executes.                    |
| **Heisenbug**                  | A bug that disappears or alters its behavior when debugging tools are applied.                                        |
| **Deadlock**                   | A state where two or more tasks are blocked forever, each waiting for the other to release a resource.                |
| **Race Condition**             | A situation where the outcome of a program depends on the timing or interleaving of tasks.                            |
| **AUnit**                      | A unit testing framework for Ada.                                                                                     |
| **GNAT**                       | The GNU Ada Translator, a free Ada compiler.                                                                          |


---

## **12. References**

- Ada 2022 Reference Manual (ISO/IEC 8652:2022)
- [AdaCore Documentation](https://docs.adacore.com/)
- [Learn Ada Now](https://learn.adacore.com/)
- [Ada Wiki](https://en.wikibooks.org/wiki/Ada_Programming)
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)

---

*Last updated: August 2, 2026*