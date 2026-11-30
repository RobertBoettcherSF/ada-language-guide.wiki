# Common LLM Pitfalls in Ada: Recognition and Mitigation

---

## **1. Introduction**

Large Language Models (LLMs) are powerful tools for **generating, analyzing, and assisting with Ada code**. However, due to Ada’s **strict syntax**, **strong typing**, and **unique features** (e.g., concurrency, protected objects), LLMs often produce code that contains **subtle errors, inefficiencies, or anti-patterns**. These pitfalls can lead to **compilation failures, runtime errors, or logical bugs** that are difficult to debug.

This guide identifies **common LLM pitfalls in Ada**, explains **why they occur**, and provides **strategies to recognize, avoid, and fix them**. By understanding these pitfalls, you can **improve the quality of LLM-generated Ada code** and **reduce debugging time**.

---

## **2. Why Do Pitfalls Occur in LLM-Generated Ada Code?**

### **2.1 Limited Ada Representation in Training Data**

- **Issue**: Ada is a **niche language** compared to Python, Java, or C++. Most LLMs are trained on **far fewer Ada examples**, leading to:
  - **Lower accuracy** in generating idiomatic Ada code.
  - **Poor understanding** of Ada-specific constructs (e.g., tasks, protected objects, generics).
- **Impact**: LLMs may **hallucinate syntax**, **misuse features**, or **generate non-idiomatic code**.

### **2.2 Strict Syntax and Strong Typing**

- **Issue**: Ada’s **strict syntax** and **strong typing** require **precise, explicit declarations**. LLMs may:
  - **Omit required keywords** (e.g., `end if`, `end loop`).
  - **Misuse type constraints** (e.g., ignoring range checks).
  - **Generate invalid type conversions**.
- **Impact**: Code may **fail to compile** or **behave unpredictably** at runtime.

### **2.3 Concurrency Complexities**

- **Issue**: Ada’s **tasking model** (tasks, protected objects, rendezvous) is unique and complex. LLMs may:
  - **Generate deadlocks** (e.g., circular dependencies between tasks).
  - **Introduce race conditions** (e.g., unprotected shared data).
  - **Misuse synchronization primitives** (e.g., incorrect use of `select` or `delay`).
- **Impact**: Concurrent code may **hang, crash, or produce incorrect results**.

### **2.4 Lack of Context Awareness**

- **Issue**: LLMs **lack deep context** about:
  - Project-specific **coding standards**.
  - **Domain requirements** (e.g., real-time constraints, safety-critical rules).
  - **Ada version differences** (Ada 83, Ada 95, Ada 2005, Ada 2012, Ada 2022).
- **Impact**: Generated code may **violate project rules** or **use deprecated features**.

### **2.5 Over-Reliance on Common Patterns from Other Languages**

- **Issue**: LLMs often **default to patterns** from more common languages (e.g., Python, Java), such as:
  - **Dynamic typing** (Ada is statically typed).
  - **Garbage collection** (Ada uses manual or controlled memory management).
  - **Object-oriented idioms** (Ada supports OOP but has unique features like tagged types and controlled types).
- **Impact**: Generated code may **not leverage Ada’s strengths** or **violate its paradigms**.

---

## **3. Syntax Pitfalls**

### **3.1 Missing or Incorrect Terminators**

- **Pitfall**: LLMs often **forget or misplace** Ada’s **mandatory terminators** (e.g., `end if`, `end loop`, `end case`).
- **Why?** Ada requires **explicit terminators** for all control structures, unlike languages like Python (which use indentation) or C (which use braces).

**❌ LLM-Generated (Incorrect):**

```ada
if X > 0
   Put_Line("Positive");
end; -- Missing 'end if'
```

**✅ Correct:**

```ada
if X > 0 then
   Put_Line("Positive");
end if;
```

**Mitigation:**

- **Review all control structures** in LLM-generated code.
- **Use an IDE with syntax highlighting** (e.g., GNAT Studio) to catch missing terminators.
- **Compile frequently** to catch syntax errors early.

---

### **3.2 Incorrect Use of `then` and `is`**

- **Pitfall**: LLMs may **confuse `then` and `is`** in control structures.
- **Why?** `then` follows the condition of an `if`/`elsif`; `is` follows `case X` and subprogram or package headers; loops use `loop`.

**❌ LLM-Generated (Incorrect):**

```ada
if X > 0 is -- Should be 'then'
   Put_Line("Positive");
end if;

for I in 1..10 then -- Should be 'loop'
   Put_Line(Integer'Image(I));
end loop;
```

**✅ Correct:**

```ada
if X > 0 then
   Put_Line("Positive");
end if;

for I in 1..10 loop
   Put_Line(Integer'Image(I));
end loop;
```

**Mitigation:**

- **Double-check the keywords** in control structures.
- **Use templates** for common structures (e.g., `if ... then ... end if;`).

---

### **3.3 Misplaced or Missing Semicolons**

- **Pitfall**: LLMs may **omit semicolons** or **place them incorrectly**.
- **Why?** Ada requires semicolons to **terminate every declaration and statement** (including `end if;` and `end loop;`), but not after `then`, `else`, `loop`, `is` or `begin`.

**❌ LLM-Generated (Incorrect):**

```ada
X : Integer := 10; -- Correct
Y : Integer := 20 -- Missing semicolon
Z : Integer := X + Y; -- Error: 'Y' is not a complete statement
```

**✅ Correct:**

```ada
X : Integer := 10;
Y : Integer := 20;
Z : Integer := X + Y;
```

**Mitigation:**

- **Ensure every statement ends with a semicolon**.
- **Avoid semicolons after `end`, `elsif`, or `when`**.

---

### **3.4 Incorrect Use of `'` (Tick) Notation**

- **Pitfall**: LLMs may **misuse the tick notation** (e.g., `Array'Length`, `Integer'First`).
- **Why?** The tick notation is used for **attributes** (e.g., `'Length`, `'First`, `'Last`), but LLMs may confuse it with **apostrophes in strings** or **other languages' syntax**.

**❌ LLM-Generated (Incorrect):**

```ada
Arr : array(1..10) of Integer;
Length : Integer := Arr.Length; -- Should be 'Arr'Length'
```

**✅ Correct:**

```ada
Arr : array(1..10) of Integer;
Length : Integer := Arr'Length;
```

**Mitigation:**

- **Use tick notation only for attributes** (e.g., `'Length`, `'First`, `'Last`).
- **Review all uses of `'`** in LLM-generated code.

---

### **3.5 Incorrect Array Indexing**

- **Pitfall**: LLMs may **use 0-based indexing** (common in C/Python) instead of Ada’s **1-based indexing** (or user-defined ranges).
- **Why?** Many languages use 0-based indexing, but Ada allows **arbitrary ranges**.

**❌ LLM-Generated (Incorrect):**

```ada
Arr : array(1..10) of Integer;
First_Element : Integer := Arr(0); -- Index out of range!
```

**✅ Correct:**

```ada
Arr : array(1..10) of Integer;
First_Element : Integer := Arr(1); -- Ada uses 1-based indexing by default
```

**Mitigation:**

- **Explicitly specify array ranges** (e.g., `1..10`, `0..9`).
- **Use `Array'First` and `Array'Last`** to avoid hardcoding indices.

---

### **3.6 Missing or Incorrect `with` Clauses**

- **Pitfall**: LLMs may **forget to `with` required packages** or **include unnecessary ones**.
- **Why?** Ada requires **explicit visibility** of packages via `with` clauses.

**❌ LLM-Generated (Incorrect):**

```ada
procedure Main is
begin
   Put_Line("Hello"); -- Missing 'with Ada.Text_IO'
end Main;
```

**✅ Correct:**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
begin
   Put_Line("Hello");
end Main;
```

**Mitigation:**

- **Check for missing `with` clauses** if the compiler complains about undefined names.
- **Use `use` clauses sparingly** to avoid name clashes.

---

## **4. Type System Pitfalls**

### **4.1 Ignoring Type Constraints**

- **Pitfall**: LLMs may **ignore range constraints** or **subtype declarations**, leading to **runtime `Constraint_Error` exceptions**.
- **Why?** Ada enforces **static range checks**, but LLMs may not account for them.

**❌ LLM-Generated (Incorrect):**

```ada
type Day_Type is range 1..31;
Today : Day_Type := 32; -- Raises Constraint_Error!
```

**✅ Correct:**

```ada
type Day_Type is range 1..31;
Today : Day_Type := 15; -- Valid
```

**Mitigation:**

- **Explicitly declare types with constraints** (e.g., `type Day_Type is range 1..31;`).
- **Validate inputs** before assigning to constrained types.

---

### **4.2 Incorrect Type Conversions**

- **Pitfall**: LLMs may **generate invalid type conversions** (e.g., `Integer` to `String` without a function).
- **Why?** Ada **does not allow implicit conversions** between incompatible types.

**❌ LLM-Generated (Incorrect):**

```ada
X : Integer := 42;
S : String := X; -- Invalid conversion!
```

**✅ Correct:**

```ada
X : Integer := 42;
S : String := Integer'Image(X); -- Use 'Image attribute
```

**Mitigation:**

- **Use explicit conversion functions** (e.g., `Integer'Image`, `To_String`).
- **Avoid implicit conversions** unless they are defined (e.g., between `Integer` and `Float`).

---

### **4.3 Misusing `Integer` vs. `Natural` vs. `Positive`**

- **Pitfall**: LLMs may **use `Integer` where `Natural` or `Positive` is more appropriate**, leading to **unexpected behavior**.
- **Why?** `Natural` is `0..Integer'Last`, and `Positive` is `1..Integer'Last`. Using `Integer` where `Natural` is expected can introduce **negative values** where they shouldn’t exist.

**❌ LLM-Generated (Incorrect):**

```ada
-- Count should never be negative
type Counter_Type is new Integer; -- Allows negative values!
Count : Counter_Type := -1; -- Invalid for a counter
```

**✅ Correct:**

```ada
-- Count should never be negative
type Counter_Type is new Natural; -- Ensures non-negative
Count : Counter_Type := 0;
```

**Mitigation:**

- **Use `Natural` for non-negative integers** and `Positive` for strictly positive integers.
- **Avoid `Integer` for counts or indices** unless negative values are explicitly needed.

---

### **4.4 Ignoring Discriminants in Records**

- **Pitfall**: LLMs may **forget to handle discriminants** in variant records, leading to **compilation errors** or **runtime errors**.
- **Why?** Ada’s **variant records** require **discriminants** to determine which variant is active.

**❌ LLM-Generated (Incorrect):**

```ada
type Shape is (Circle, Square);
type Shape_Data is record
   Kind : Shape;
   case Kind is
      when Circle =>
         Radius : Float;
      when Square =>
         Side : Float;
   end case;
end record;

S : Shape_Data; -- Missing discriminant initialization!
S.Radius := 5.0; -- Error: discriminant not set
```

**✅ Correct:**

```ada
type Shape_Data(Kind : Shape) is record  -- Kind is now a discriminant
   case Kind is
      when Circle =>
         Radius : Float;
      when Square =>
         Side : Float;
   end case;
end record;

S : Shape_Data(Circle); -- Initialize discriminant
S.Radius := 5.0;
```

**Mitigation:**

- **Always initialize discriminants** when declaring variant records.
- **Use aggregates** to set discriminants and variant fields together.

---

### **4.5 Misusing Access Types (Pointers)**

- **Pitfall**: LLMs may **misuse access types**, leading to **memory leaks** or **dangling pointers**.
- **Why?** Ada’s **access types** (pointers) require **explicit memory management** (e.g., `new`, `Free`).

**❌ LLM-Generated (Incorrect):**

```ada
type Int_Ptr is access Integer;
Ptr : Int_Ptr := new Integer'(42);
-- Missing 'Free' to deallocate memory!
```

**✅ Correct:**

```ada
with Ada.Unchecked_Deallocation;

type Int_Ptr is access Integer;
procedure Free is new Ada.Unchecked_Deallocation(Integer, Int_Ptr);

Ptr : Int_Ptr := new Integer'(42);
-- Use Ptr...
Free(Ptr); -- Deallocate memory
```

**Mitigation:**

- **Always deallocate access types** using `Unchecked_Deallocation` or `Ada.Finalization`.
- **Avoid unnecessary use of access types** (prefer static allocation where possible).

---

## **5. Concurrency Pitfalls**

### **5.1 Deadlocks in Task Interactions**

- **Pitfall**: LLMs may **generate circular dependencies** between tasks, leading to **deadlocks**.
- **Why?** Ada’s **rendezvous** and **entries** can create **blocking dependencies** that LLMs may not foresee.

**❌ LLM-Generated (Deadlock Prone):**

```ada
Task Task_A is
   Entry Wait_For_B;
end Task_A;

Task Task_B is
   Entry Wait_For_A;
end Task_B;

Task body Task_A is
begin
   Task_B.Wait_For_A; -- Task_A waits for Task_B
   accept Wait_For_B; -- But Task_B is waiting for Task_A!
end Task_A;

Task body Task_B is
begin
   Task_A.Wait_For_B; -- Task_B waits for Task_A
   accept Wait_For_A; -- But Task_A is waiting for Task_B!
end Task_B;
```

**✅ Correct (Avoiding Deadlocks):**

```ada
-- Use timeouts to avoid indefinite blocking
Task Task_A is
   Entry Wait_For_B;
end Task_A;

Task Task_B is
   Entry Wait_For_A;
end Task_B;

Task body Task_A is
begin
   select
      Task_B.Wait_For_A; -- Try to rendezvous
   or
      delay 1.0; -- Timeout to avoid deadlock
      Put_Line("Timeout in Task_A");
   end select;
   accept Wait_For_B;
end Task_A;

Task body Task_B is
begin
   select
      Task_A.Wait_For_B;
   or
      delay 1.0; -- Timeout to avoid deadlock
      Put_Line("Timeout in Task_B");
   end select;
   select
      accept Wait_For_A;
   or
      delay 1.0;
   end select;
end Task_B;
```

**Mitigation:**

- **Avoid circular dependencies** between tasks.
- **Use timeouts** (`select` with `delay`) to prevent indefinite blocking.
- **Order resource acquisition** consistently to avoid deadlocks.

---

### **5.2 Race Conditions in Shared Data**

- **Pitfall**: LLMs may **forget to protect shared data**, leading to **race conditions**.
- **Why?** Ada’s **concurrency model** requires **explicit synchronization** (e.g., protected objects).

**❌ LLM-Generated (Race Condition Prone):**

```ada
Shared_Counter : Integer := 0;

Task Incrementer1;
Task body Incrementer1 is
begin
   Shared_Counter := Shared_Counter + 1; -- Race condition!
end Incrementer1;

Task Incrementer2;
Task body Incrementer2 is
begin
   Shared_Counter := Shared_Counter + 1; -- Race condition!
end Incrementer2;
```

**✅ Correct (Using Protected Objects):**

```ada
protected Counter is
   procedure Increment;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter;

Task Incrementer1;
Task body Incrementer1 is
begin
   Counter.Increment; -- Safe access
end Incrementer1;

Task Incrementer2;
Task body Incrementer2 is
begin
   Counter.Increment; -- Safe access
end Incrementer2;
```

**Mitigation:**

- **Always use protected objects** for shared data in concurrent code.
- **Avoid global variables** in concurrent contexts.

---

### **5.3 Misusing `delay` for Synchronization**

- **Pitfall**: LLMs may **use `delay` for synchronization**, leading to **inefficient or incorrect** behavior.
- **Why?** `delay` is **non-deterministic** and **wastes CPU cycles** (busy-waiting).

**❌ LLM-Generated (Inefficient):**

```ada
-- Busy-waiting for a condition
while not Ready loop
   delay 0.1; -- Inefficient!
end loop;
```

**✅ Correct (Using Entries or Protected Objects):**

```ada
-- Use an entry to wait for a signal
Task Worker is
   Entry Signal_Ready;
end Worker;

Task body Worker is
begin
   -- Do work
   accept Signal_Ready;
end Worker;

-- Main procedure
procedure Main is
begin
   Worker.Signal_Ready; -- Wait here (no busy-waiting)
end Main;
```

**Mitigation:**

- **Use entries, protected objects, or condition variables** for synchronization.
- **Avoid `delay` for synchronization** (use it only for timeouts or simulations).

---

### **5.4 Priority Inversion**

- **Pitfall**: LLMs may **generate code susceptible to priority inversion**, where a **low-priority task** blocks a **high-priority task**.
- **Why?** Ada’s **priority model** can be **disrupted by unprotected shared resources**.

**❌ LLM-Generated (Priority Inversion Prone):**

```ada
protected Shared_Data is
   procedure Update(Value : Integer);
private
   Data : Integer;
end Shared_Data;

Task High_Priority is
   pragma Priority(10);
end High_Priority;

Task Low_Priority is
   pragma Priority(1);
end Low_Priority;

Task body High_Priority is
begin
   Shared_Data.Update(1); -- Can be blocked by Low_Priority
end High_Priority;

Task body Low_Priority is
begin
   Shared_Data.Update(2); -- Holds the lock, blocking High_Priority
end Low_Priority;
```

**✅ Correct (Using Priority Ceiling):**

```ada
protected Shared_Data is
   pragma Priority(10); -- Ceiling priority (with pragma Locking_Policy(Ceiling_Locking))
   procedure Update(Value : Integer);
private
   Data : Integer;
end Shared_Data;
```

**Mitigation:**

- **Use `pragma Priority_Ceiling`** for protected objects to prevent priority inversion.
- **Keep critical sections short** to minimize blocking.

---

### **5.5 Task Leaks**

- **Pitfall**: LLMs may **generate tasks that are not properly terminated**, leading to **resource leaks**.
- **Why?** Ada tasks **do not terminate automatically** unless explicitly designed to do so.

**❌ LLM-Generated (Task Leak Prone):**

```ada
-- Dynamically created tasks (risk of leaks)
task type Worker;
type Worker_Access is access Worker;
Dynamic_Task : Worker_Access := new Worker;
-- No way to terminate Dynamic_Task!
```

**✅ Correct (Static Task Creation):**

```ada
-- Static task creation (no leaks)
Task Worker is
   Entry Stop;
end Worker;

Task body Worker is
begin
   -- Do work
   loop
      select
         accept Stop;
         exit; -- Terminate the task
      or
         delay 1.0;
         -- Do periodic work
      end select;
   end loop;
end Worker;

-- Main procedure
procedure Main is
begin
   -- Worker starts automatically (static)
   Worker.Stop; -- Explicitly terminate
end Main;
```

**Mitigation:**

- **Prefer static task creation** (declare tasks at compile time).
- **Explicitly terminate tasks** when their work is done.
- **Avoid dynamic task creation** unless necessary.

---

## **6. Logical Pitfalls**

### **6.1 Off-by-One Errors in Loops**

- **Pitfall**: LLMs may **generate loops with off-by-one errors**, especially with **array bounds**.
- **Why?** Ada uses **inclusive ranges** (e.g., `1..10` includes both 1 and 10), but LLMs may default to **0-based or exclusive ranges** (common in other languages).

**❌ LLM-Generated (Off-by-One):**

```ada
Arr : array(1..10) of Integer;

for I in 1..9 loop -- Misses the last element!
   Put_Line(Integer'Image(Arr(I)));
end loop;
```

**✅ Correct:**

```ada
for I in Arr'Range loop -- Uses the full range
   Put_Line(Integer'Image(Arr(I)));
end loop;
```

**Mitigation:**

- **Use `Array'Range`** instead of hardcoding bounds.
- **Test loop boundaries** with edge cases (e.g., empty arrays, single-element arrays).

---

### **6.2 Incorrect Use of `exit` in Loops**

- **Pitfall**: LLMs may **misuse `exit`**, leading to **premature loop termination** or **infinite loops**.
- **Why?** `exit` can be used with or without a condition, and LLMs may **forget the condition** or **place it incorrectly**.

**❌ LLM-Generated (Incorrect):**

```ada
for I in 1..10 loop
   if I = 5 then
      exit; -- Exits the loop when I = 5
   end if;
   Put_Line(Integer'Image(I));
end loop;
-- Output: 1, 2, 3, 4 (misses 5..10)
```

**✅ Correct (If Intentional):**

```ada
for I in 1..10 loop
   Put_Line(Integer'Image(I));
   if I = 5 then
      exit; -- Explicitly exit after printing 5
   end if;
end loop;
-- Output: 1, 2, 3, 4, 5
```

**Mitigation:**

- **Clarify the intent** of `exit` (e.g., should it run before or after the loop body?).
- **Use `exit when` for conditional exits** to make the logic clearer.

---

### **6.3 Misusing `elsif` and `else`**

- **Pitfall**: LLMs may **generate incorrect `elsif` or `else` logic**, leading to **unexpected behavior**.
- **Why?** The **order of conditions** matters in `if`/`elsif`/`else` chains.

**❌ LLM-Generated (Incorrect Logic):**

```ada
if X > 10 then
   Put_Line("X is greater than 10");
elsif X > 5 then
   Put_Line("X is greater than 5");
else
   Put_Line("X is 5 or less");
end if;
-- For X = 7, this prints "X is greater than 5" (correct)
-- For X = 12, this prints "X is greater than 10" (correct)
-- But the logic may not match the intent if the user expects "X > 5" to include X > 10.
```

**✅ Correct (If Intent is to Check Ranges Exclusively):**

```ada
if X > 10 then
   Put_Line("X is greater than 10");
elsif X > 5 then
   Put_Line("X is greater than 5 but <= 10");
else
   Put_Line("X is 5 or less");
end if;
```

**Mitigation:**

- **Clarify the intent** of each condition in `if`/`elsif`/`else` chains.
- **Test with boundary values** (e.g., `X = 5`, `X = 10`, `X = 11`).

---

### **6.4 Incorrect Use of `case` Statements**

- **Pitfall**: LLMs may **generate `case` statements with missing or overlapping choices**, leading to **compilation errors** or **unexpected behavior**.
- **Why?** Ada requires **all possible values** of the case expression to be covered (or use `others`).

**❌ LLM-Generated (Incomplete):**

```ada
type Color is (Red, Green, Blue);
C : Color := Red;

case C is
   when Red =>
      Put_Line("Red");
   when Green =>
      Put_Line("Green");
   -- Missing 'Blue'!
end case;
```

**✅ Correct:**

```ada
case C is
   when Red =>
      Put_Line("Red");
   when Green =>
      Put_Line("Green");
   when Blue =>
      Put_Line("Blue");
end case;

-- Or use 'others' for a default case:
case C is
   when Red =>
      Put_Line("Red");
   when Green =>
      Put_Line("Green");
   when others =>
      Put_Line("Not Red or Green");
end case;
```

**Mitigation:**

- **Cover all possible values** in `case` statements.
- **Use `others`** for default cases if applicable.

---

### **6.5 Infinite Loops**

- **Pitfall**: LLMs may **generate infinite loops** due to **missing termination conditions** or **incorrect loop logic**.
- **Why?** LLMs may **forget to update loop variables** or **misplace exit conditions**.

**❌ LLM-Generated (Infinite Loop):**

```ada
I : Integer := 1;
while I < 10 loop
   Put_Line(Integer'Image(I));
   -- Missing 'I := I + 1'!
end loop;
```

**✅ Correct:**

```ada
I : Integer := 1;
while I < 10 loop
   Put_Line(Integer'Image(I));
   I := I + 1; -- Update loop variable
end loop;
```

**Mitigation:**

- **Ensure loop variables are updated** in `while` loops.
- **Prefer `for` loops** for bounded iteration.
- **Test loops with edge cases** (e.g., empty ranges, single iteration).

---

## **7. Idiomatic and Style Pitfalls**

### **7.1 Overusing or Misusing Generics**

- **Pitfall**: LLMs may **overuse generics** or **misuse generic parameters**, leading to **unnecessary complexity** or **compilation errors**.
- **Why?** Generics are powerful but can be **overkill** for simple cases.

**❌ LLM-Generated (Overly Complex):**

```ada
-- Unnecessary generic for a simple function
generic
   type T is private;
function Identity(X : T) return T;

function Identity(X : T) return T is
begin
   return X;
end Identity;

-- Could just be:
function Identity(X : Integer) return Integer is
begin
   return X;
end Identity;
```

**✅ Correct (Simpler):**

```ada
-- Use generics only when necessary
function Identity(X : Integer) return Integer is
begin
   return X;
end Identity;
```

**Mitigation:**

- **Use generics only when they provide clear benefits** (e.g., code reuse, type safety).
- **Avoid generics for simple, type-specific functions**.

---

### **7.2 Ignoring Ada’s Naming Conventions**

- **Pitfall**: LLMs may **ignore Ada’s naming conventions**, leading to **non-idiomatic code**.
- **Why?** Ada has **specific conventions** for naming (e.g., `Pascal_Case` for types, `snake_case` for variables).

**❌ LLM-Generated (Non-Idiomatic):**

```ada
type myType is range 1..100; -- Should be Pascal_Case
myVariable : myType := 5; -- Should be snake_case
```

**✅ Correct (Idiomatic):**

```ada
type My_Type is range 1..100; -- Pascal_Case for types
My_Variable : My_Type := 5; -- snake_case for variables
```

**Mitigation:**

- **Follow Ada’s naming conventions**:
  - **Types, packages, tasks**: `Pascal_Case` (e.g., `My_Type`, `Math_Operations`).
  - **Variables, constants, subprograms**: `snake_case` (e.g., `my_variable`, `calculate_sum`).
  - **Exceptions**: `Pascal_Case` (e.g., `Invalid_Input`).

---

### **7.3 Overusing `use` Clauses**

- **Pitfall**: LLMs may **overuse `use` clauses**, leading to **name clashes** or **reduced readability**.
- **Why?** `use` clauses bring all names from a package into scope, which can **hide the origin of identifiers**.

**❌ LLM-Generated (Problematic):**

```ada
with Ada.Text_IO;
use Ada.Text_IO; -- Brings all names into scope

procedure Main is
begin
   Put_Line("Hello"); -- Is 'Put_Line' from Ada.Text_IO?
end Main;
```

**✅ Correct (Explicit):**

```ada
with Ada.Text_IO;

procedure Main is
begin
   Ada.Text_IO.Put_Line("Hello"); -- Explicitly qualified
end Main;
```

**Mitigation:**

- **Avoid `use` clauses for large packages** (e.g., `Ada.Text_IO`).
- **Use explicit qualification** (e.g., `Ada.Text_IO.Put_Line`) for clarity.
- **Limit `use` to small, focused packages** where name clashes are unlikely.

---

### **7.4 Misusing Comments**

- **Pitfall**: LLMs may **generate redundant, misleading, or outdated comments**.
- **Why?** LLMs may **hallucinate explanations** or **copy comments from other contexts**.

**❌ LLM-Generated (Redundant):**

```ada
-- Increment X by 1
X := X + 1; -- This comment adds no value
```

**✅ Correct (Meaningful):**

```ada
-- Apply the discount to the total price
Total_Price := Total_Price - Discount_Amount;
```

**Mitigation:**

- **Write comments that explain *why*, not *what*** (the code should be self-explanatory for *what*).
- **Avoid redundant comments** (e.g., comments that repeat the code).
- **Keep comments up-to-date** with code changes.

---

### **7.5 Not Using Ada’s Built-in Features**

- **Pitfall**: LLMs may **reinvent the wheel** instead of using Ada’s **built-in features** (e.g., attributes, standard libraries).
- **Why?** LLMs may **default to patterns from other languages** (e.g., manual array bounds checking instead of using `'Range`).

**❌ LLM-Generated (Reinventing the Wheel):**

```ada
Arr : array(1..10) of Integer;
Length : Integer := 10; -- Hardcoded!

for I in 1..Length loop -- Should use Arr'Range
   Put_Line(Integer'Image(Arr(I)));
end loop;
```

**✅ Correct (Using Built-ins):**

```ada
Arr : array(1..10) of Integer;

for I in Arr'Range loop -- Uses built-in attribute
   Put_Line(Integer'Image(Arr(I)));
end loop;
```

**Mitigation:**

- **Leverage Ada’s built-in features**:
  - **Attributes**: `'Length`, `'First`, `'Last`, `'Range`.
  - **Standard libraries**: `Ada.Text_IO`, `Ada.Integer_Text_IO`, `Ada.Strings`.
  - **Concurrency**: `protected`, `task`, `entry`.

---

## **8. Testing and Validation Pitfalls**

### **8.1 Not Compiling Frequently**

- **Pitfall**: LLMs may generate code that **compiles but has logical errors**, and developers may **not test it thoroughly**.
- **Why?** Ada’s **strong typing** catches many errors at compile time, but **logical errors** require runtime testing.

**❌ Risky Workflow:**

1. Generate a large block of code with an LLM.
2. Paste it into the project without compiling.
3. Assume it works without testing.

**✅ Safe Workflow:**

1. Generate a **small, focused** piece of code with an LLM.
2. **Compile immediately** to catch syntax and type errors.
3. **Test with edge cases** to verify correctness.
4. **Iterate** based on feedback.

**Mitigation:**

- **Compile after every small change**.
- **Test edge cases** (e.g., empty inputs, boundary values).

---

### **8.2 Over-Reliance on LLMs for Testing**

- **Pitfall**: Assuming LLM-generated **test cases** are **comprehensive** or **correct**.
- **Why?** LLMs may **miss edge cases** or **generate invalid tests**.

**❌ Risky:**

```ada
-- LLM-generated test (may miss edge cases)
procedure Test_Add is
begin
   pragma Assert(Add(2, 3) = 5); -- Only tests one case
end Test_Add;
```

**✅ Comprehensive:**

```ada
procedure Test_Add is
begin
   -- Test positive numbers
   pragma Assert(Add(2, 3) = 5);
   
   -- Test negative numbers
   pragma Assert(Add(-1, -1) = -2);
   
   -- Test zero
   pragma Assert(Add(0, 0) = 0);
   pragma Assert(Add(5, 0) = 5);
   
   -- Test boundary values
   pragma Assert(Add(Integer'First, Integer'Last) = -1); -- Extremes (no overflow: the sum is -1)
end Test_Add;
```

**Mitigation:**

- **Manually review and supplement** LLM-generated test cases.
- **Test edge cases** (e.g., minimum/maximum values, empty inputs).

---

### **8.3 Ignoring Static Analysis Warnings**

- **Pitfall**: Ignoring warnings from **static analysis tools** (e.g., GNATcheck, CodePeer).
- **Why?** LLMs may generate code that **compiles but has subtle issues** (e.g., potential race conditions, unused variables).

**❌ Risky:**

```ada
-- LLM-generated code with unused variable
procedure Example is
   X : Integer := 10; -- Unused variable (warning)
   Y : Integer := 20;
begin
   Put_Line(Integer'Image(Y));
end Example;
```

**✅ Fixed:**

```ada
procedure Example is
   Y : Integer := 20;
begin
   Put_Line(Integer'Image(Y));
end Example;
```

**Mitigation:**

- **Run static analysis tools** (e.g., GNATcheck) on LLM-generated code.
- **Fix all warnings** before proceeding.

---

### **8.4 Not Testing Concurrent Code**

- **Pitfall**: Assuming concurrent code **works correctly** without **stress testing**.
- **Why?** Concurrent code may **hang, deadlock, or produce incorrect results** under specific timing conditions.

**❌ Risky:**

```ada
-- LLM-generated concurrent code (untested)
Task Worker1;
Task body Worker1 is
begin
   Shared_Counter := Shared_Counter + 1; -- Race condition!
end Worker1;

Task Worker2;
Task body Worker2 is
begin
   Shared_Counter := Shared_Counter + 1; -- Race condition!
end Worker2;
```

**✅ Tested:**

```ada
-- Use a protected object to avoid race conditions
protected Counter is
   procedure Increment;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter;

Task Worker1;
Task body Worker1 is
begin
   Counter.Increment;
end Worker1;

Task Worker2;
Task body Worker2 is
begin
   Counter.Increment;
end Worker2;

-- Test: Run multiple times and verify Counter.Value = 2
```

**Mitigation:**

- **Stress test concurrent code** (run multiple times with randomized delays).
- **Use static analysis tools** (e.g., CodePeer) to detect concurrency issues.

---

## **9. Case Studies: Real-World LLM Pitfalls in Ada**

### **9.1 The Missing Terminator Bug**

**Scenario:**  
An LLM generates a large Ada program with **missing `end if`** terminators. Ada rejects this at compile time, but if the LLM "repairs" it by adding `end if;` in the wrong place, the control flow silently changes.

**LLM Output (Buggy):**

```ada
procedure Process_Data is
begin
   if Data_Valid then
      Put_Line("Valid");
   else
      Put_Line("Invalid");
   -- Missing 'end if'
   
   -- GNAT rejects this: "end if;" expected for "if"
   Save_To_File;
end Process_Data;
```

**Root Cause:**  
Without the `end if` the program does not compile. Adding it after `Save_To_File` would compile, but would silently move `Save_To_File` into the `else` branch.

**Fix:**

```ada
procedure Process_Data is
begin
   if Data_Valid then
      Put_Line("Valid");
   else
      Put_Line("Invalid");
   end if; -- Added terminator
   
   Save_To_File;
end Process_Data;
```

**Lesson:**

- **Always check for missing terminators** in LLM-generated code.
- **Use an IDE with syntax highlighting** to catch such errors.

---

### **9.2 The Race Condition in a Shared Buffer**

**Scenario:**  
An LLM generates a **producer-consumer system** with a **shared buffer** but forgets to use a **protected object**, leading to **race conditions**.

**LLM Output (Buggy):**

```ada
Buffer : array(1..100) of Integer;
Head, Tail : Integer := 1;

Task Producer;
Task body Producer is
begin
   for I in 1..1000 loop
      Buffer(Tail) := I;
      Tail := (Tail mod 100) + 1; -- Race condition!
   end loop;
end Producer;

Task Consumer;
Task body Consumer is
   Item : Integer;
begin
   for I in 1..1000 loop
      Item := Buffer(Head);
      Head := (Head mod 100) + 1; -- Race condition!
   end loop;
end Consumer;
```

**Root Cause:**  
The `Head` and `Tail` indices are **modified concurrently** without protection, leading to **corrupted buffer state**.

**Fix:**

```ada
protected Buffer is
   procedure Add(Item : Integer);
   function Remove return Integer;
private
   Items : array(1..100) of Integer;
   Head, Tail : Integer := 1;
   Count : Integer := 0;
end Buffer;

Task Producer;
Task body Producer is
begin
   for I in 1..1000 loop
      Buffer.Add(I);
   end loop;
end Producer;

Task Consumer;
Task body Consumer is
   Item : Integer;
begin
   for I in 1..1000 loop
      Item := Buffer.Remove;
   end loop;
end Consumer;
```

**Lesson:**

- **Always use protected objects** for shared data in concurrent code.
- **Test concurrent code with stress tests** to expose race conditions.

---

### **9.3 The Infinite Loop in a Task**

**Scenario:**  
An LLM generates a **task that runs forever** because it **lacks a termination condition**.

**LLM Output (Buggy):**

```ada
Task Worker;
Task body Worker is
begin
   loop
      -- Do work indefinitely
      delay 1.0;
   end loop;
end Worker;
```

**Root Cause:**  
The task **never terminates**, leading to **resource leaks** if dynamically allocated.

**Fix:**

```ada
Task Worker is
   Entry Stop;
end Worker;

Task body Worker is
begin
   loop
      select
         accept Stop;
         exit; -- Terminate the task
      or
         delay 1.0;
         -- Do work
      end select;
   end loop;
end Worker;

-- Main procedure
procedure Main is
begin
   -- Worker starts automatically
   Worker.Stop; -- Explicitly terminate
end Main;
```

**Lesson:**

- **Always provide a termination condition** for tasks.
- **Avoid infinite loops** unless explicitly intended (e.g., for a server task).

---

### **9.4 The Priority Inversion Deadlock**

**Scenario:**  
An LLM generates a **real-time system** where a **low-priority task** blocks a **high-priority task** due to **priority inversion**.

**LLM Output (Buggy):**

```ada
protected Shared_Resource is
   procedure Use_Resource;
private
   Data : Integer;
end Shared_Resource;

Task High_Priority is
   pragma Priority(10);
end High_Priority;

Task Low_Priority is
   pragma Priority(1);
end Low_Priority;

Task body High_Priority is
begin
   Shared_Resource.Use_Resource; -- Can be blocked by Low_Priority
end High_Priority;

Task body Low_Priority is
begin
   Shared_Resource.Use_Resource; -- Holds the lock, blocking High_Priority
end Low_Priority;
```

**Root Cause:**  
The **low-priority task** holds the **protected object lock**, blocking the **high-priority task** indefinitely.

**Fix:**

```ada
protected Shared_Resource is
   pragma Priority(10); -- Ceiling priority (with pragma Locking_Policy(Ceiling_Locking))
   procedure Use_Resource;
private
   Data : Integer;
end Shared_Resource;
```

**Lesson:**

- **Use `pragma Priority_Ceiling`** for protected objects in real-time systems.
- **Keep critical sections short** to minimize blocking.

---

### **9.5 The Misused Generic Parameter**

**Scenario:**  
An LLM generates a **generic package** with **incorrect constraints** on the generic parameter, leading to **compilation errors**.

**LLM Output (Buggy):**

```ada
generic
   type T is range <>; -- Too narrow: only integer types
package My_Package is
   function Process(X : T) return T;
end My_Package;

-- Usage:
package Float_Package is new My_Package(Float); -- Fails: Float is not an integer type
```

**Root Cause:**  
The generic formal `T` is **too narrow**: `range <>` accepts only integer types. Use the formal that matches what the generic really needs (`(<>)` for discrete types, `digits <>` for floating point, `private` for any non-limited type).

**Fix:**

```ada
generic
   type T is private; -- Works for any (non-limited) type
package My_Package is
   function Process(X : T) return T;
end My_Package;

-- Usage:
package Float_Package is new My_Package(Float); -- Now works
```

**Lesson:**

- **Specify constraints** for generic parameters (e.g., `private`, `discrete`, `limited`).
- **Test generic instantiations** with different types.

---

## **10. How to Avoid LLM Pitfalls in Ada**

### **10.1 Review and Validate LLM Output**

- **Strategy**: **Never trust LLM-generated code blindly**. Always:
  1. **Read the code carefully** for syntax, logic, and idiomatic issues.
  2. **Compile frequently** to catch errors early.
  3. **Test thoroughly** with edge cases and stress tests.
- **Tools**: Use **GNAT Studio**, **GNATcheck**, and **CodePeer** to validate code.

### **10.2 Use Small, Focused Prompts**

- **Strategy**: Break down **complex tasks** into **smaller, focused prompts**. This reduces the chance of **errors or omissions**.
- **Example**:
  - ❌ **Bad Prompt**: "Write a full Ada program for a concurrent web server."
  - ✅ **Good Prompt**: "Write an Ada protected object for a thread-safe counter with `Increment` and `Get_Value` methods."

### **10.3 Provide Examples and Context**

- **Strategy**: Include **examples** or **templates** in your prompts to guide the LLM.
- **Example**:
  > "Here’s an example of a protected object in Ada:
  >
  > ```ada
  > protected Buffer is
  >    procedure Add(Item : Integer);
  > private
  >    Items : array(1..10) of Integer;
  > end Buffer;
  > ```
  >
  > Now, write a similar protected object for a stack with `Push` and `Pop` operations."

### **10.4 Specify Ada Version and Constraints**

- **Strategy**: Explicitly state the **Ada version** and any **constraints** (e.g., Ravenscar profile, real-time requirements).
- **Example**:
  > "Write an Ada 2022 function that sorts an array of integers using quicksort. Use **Pre/Post conditions** for correctness."

### **10.5 Iterate and Refine**

- **Strategy**: Use an **iterative approach** to refine LLM output:
  1. Generate initial code.
  2. Test and identify issues.
  3. Refine the prompt or fix the code.
  4. Repeat until the code is correct.
- **Example Workflow**:
  1. **First Prompt**: "Write an Ada function to find the maximum value in an array."
  2. **First Output**:
    ```ada
     function Find_Max(Arr : Integer_Array) return Integer is
     begin
        return Arr(1); -- Incorrect (doesn't loop)
     end Find_Max;
    ```
  3. **Refined Prompt**: "Fix the following Ada function to correctly find the maximum value in an array. The current implementation only returns the first element."

### **10.6 Use Static and Dynamic Analysis Tools**

- **Strategy**: Run **static analysis** (e.g., GNATcheck, CodePeer) and **dynamic analysis** (e.g., GNATcoverage, Valgrind) on LLM-generated code.
- **Tools**:
  - **GNATcheck**: Detects potential errors and style violations.
  - **CodePeer**: Finds runtime errors and concurrency issues.
  - **GNATcoverage**: Measures code coverage for testing.

### **10.7 Follow Ada Best Practices**

- **Strategy**: Adhere to **Ada’s best practices** to minimize pitfalls:
  - **Strong typing**: Use **constrained types** and **subtypes**.
  - **Concurrency**: Use **protected objects** for shared data.
  - **Error handling**: Use **exceptions** and **status flags** explicitly.
  - **Modularity**: Split code into **small, focused packages**.

### **10.8 Document Assumptions and Constraints**

- **Strategy**: **Explicitly document** assumptions, constraints, and edge cases in your code and prompts.
- **Example**:
  > "Write an Ada function to divide two integers. **Assume the divisor is non-zero** and **handle `Constraint_Error` if it is zero**."

---

## **11. Tools to Detect and Fix LLM Pitfalls**

### **11.1 GNAT Studio**

- **Purpose**: IDE for Ada with **syntax highlighting**, **debugging**, and **project management**.
- **How It Helps**:
  - Catches **syntax errors** (e.g., missing terminators, incorrect `with` clauses).
  - Provides **task-aware debugging** for concurrent code.
  - Supports **static analysis** (GNATcheck).
- **Link**: [GNAT Studio](https://www.adacore.com/gnatstudio)

### **11.2 GNATcheck**

- **Purpose**: Static analysis tool for **detecting potential errors and style violations**.
- **How It Helps**:
  - Detects **unused variables**, **missing `use` clauses**, and **suspicious constructs**.
  - Enforces **coding standards** (e.g., naming conventions, comment styles).
- **Usage**:
  ```bash
  gnatcheck -P my_project.gpr
  ```
- **Link**: [GNATcheck Docs](https://docs.adacore.com/gnatcheck-docs/)

### **11.3 CodePeer**

- **Purpose**: Static analysis tool for **detecting runtime errors** (e.g., dereferencing null pointers, buffer overflows).
- **How It Helps**:
  - Detects **concurrency issues** (e.g., race conditions, deadlocks).
  - Finds **potential runtime errors** (e.g., `Constraint_Error`, `Storage_Error`).
- **Usage**:
  ```bash
  codepeer -P my_project.gpr
  ```
- **Link**: [CodePeer](https://www.adacore.com/codepeer)

### **11.4 GNATcoverage**

- **Purpose**: Code coverage tool for **measuring test coverage**.
- **How It Helps**:
  - Ensures **all code paths** (including concurrent ones) are tested.
  - Identifies **untested branches** or **missing edge cases**.
- **Usage**:
  ```bash
  gnatcov instrument -P my_project.gpr
  ./my_program
  gnatcov coverage --output-dir=coverage_report -P my_project.gpr
  ```
- **Link**: [GNATcoverage Docs](https://docs.adacore.com/gnatcov-docs/)

### **11.5 AUnit**

- **Purpose**: Unit testing framework for Ada.
- **How It Helps**:
  - **Automates testing** of individual subprograms and packages.
  - **Validates LLM-generated code** with assertions.
- **Example**:
  ```ada
  with AUnit; use AUnit;
  with AUnit.Test_Cases; use AUnit.Test_Cases;

  package Math_Tests is
     type Test is new Test_Case with null record;
     overriding procedure Register_Tests(T : in out Test);
     overriding function Name(T : Test) return Message_String;
  private
     procedure Test_Add(T : in out Test_Case'Class);
  end Math_Tests;

  with AUnit.Assertions; use AUnit.Assertions;
  with Math_Operations;

  package body Math_Tests is
     use AUnit.Test_Cases.Registration;

     overriding procedure Register_Tests(T : in out Test) is
     begin
        Register_Routine(T, Test_Add'Access, "Test Add");
     end Register_Tests;

     overriding function Name(T : Test) return Message_String is
     begin
        return Format("Math tests");
     end Name;

     procedure Test_Add(T : in out Test_Case'Class) is
     begin
        Assert(Math_Operations.Add(2, 3) = 5, "2 + 3 should equal 5");
     end Test_Add;
  end Math_Tests;
  ```
- **Link**: [AUnit GitHub](https://github.com/AdaCore/aunit)

---

## **12. Exercises**

### **Exercise 1: Fix the Syntax Errors**

**Task:**  
The following LLM-generated Ada code has **syntax errors**. Identify and fix them.

**Buggy Code:**

```ada
procedure Calculate_Average is
   Sum : Integer := 0
   Count : Integer := 0
   Values : array(1..5) of Integer := (1, 2, 3, 4, 5)
begin
   for I in 1..5
      Sum := Sum + Values(I)
      Count := Count + 1
   end loop
   Average := Sum / Count
end Calculate_Average
```

**Issues:**

1. Missing semicolons after declarations.
2. Missing `loop` keyword in the `for` loop.
3. `Average` is not declared.

**Fixed Code:**

```ada
procedure Calculate_Average is
   Sum : Integer := 0;
   Count : Integer := 0;
   Values : array(1..5) of Integer := (1, 2, 3, 4, 5);
   Average : Integer;
begin
   for I in 1..5 loop
      Sum := Sum + Values(I);
      Count := Count + 1;
   end loop;
   Average := Sum / Count;
end Calculate_Average;
```

---

### **Exercise 2: Fix the Race Condition**

**Task:**  
The following LLM-generated Ada code has a **race condition**. Fix it using a **protected object**.

**Buggy Code:**

```ada
Shared_Counter : Integer := 0;

Task Incrementer1;
Task body Incrementer1 is
begin
   for I in 1..1000 loop
      Shared_Counter := Shared_Counter + 1;
   end loop;
end Incrementer1;

Task Incrementer2;
Task body Incrementer2 is
begin
   for I in 1..1000 loop
      Shared_Counter := Shared_Counter + 1;
   end loop;
end Incrementer2;
```

**Fixed Code:**

```ada
protected Counter is
   procedure Increment;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter;

Task Incrementer1;
Task body Incrementer1 is
begin
   for I in 1..1000 loop
      Counter.Increment;
   end loop;
end Incrementer1;

Task Incrementer2;
Task body Incrementer2 is
begin
   for I in 1..1000 loop
      Counter.Increment;
   end loop;
end Incrementer2;
```

---

### **Exercise 3: Fix the Deadlock**

**Task:**  
The following LLM-generated Ada code has a **deadlock**. Fix it by **reordering resource acquisition** or **using timeouts**.

**Buggy Code:**

```ada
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

**Fixed Code (Using Timeouts):**

```ada
Task Task_A is
   Entry Wait_For_B;
end Task_A;

Task Task_B is
   Entry Wait_For_A;
end Task_B;

Task body Task_A is
begin
   select
      Task_B.Wait_For_A;
   or
      delay 1.0; -- Timeout to avoid deadlock
      Put_Line("Timeout in Task_A");
   end select;
   accept Wait_For_B;
end Task_A;

Task body Task_B is
begin
   select
      Task_A.Wait_For_B;
   or
      delay 1.0; -- Timeout to avoid deadlock
      Put_Line("Timeout in Task_B");
   end select;
   select
      accept Wait_For_A;
   or
      delay 1.0;
   end select;
end Task_B;
```

---

### **Exercise 4: Fix the Priority Inversion**

**Task:**  
The following LLM-generated Ada code is susceptible to **priority inversion**. Fix it using `pragma Priority_Ceiling`.

**Buggy Code:**

```ada
protected Shared_Data is
   procedure Update(Value : Integer);
private
   Data : Integer;
end Shared_Data;

Task High_Priority is
   pragma Priority(10);
end High_Priority;

Task Low_Priority is
   pragma Priority(1);
end Low_Priority;

Task body High_Priority is
begin
   Shared_Data.Update(1);
end High_Priority;

Task body Low_Priority is
begin
   Shared_Data.Update(2);
end Low_Priority;
```

**Fixed Code:**

```ada
protected Shared_Data is
   pragma Priority(10); -- Ceiling priority (with pragma Locking_Policy(Ceiling_Locking))
   procedure Update(Value : Integer);
private
   Data : Integer;
end Shared_Data;
```

---

### **Exercise 5: Fix the Off-by-One Error**

**Task:**  
The following LLM-generated Ada code has an **off-by-one error**. Fix it to iterate over the entire array.

**Buggy Code:**

```ada
Arr : array(1..10) of Integer := (1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

for I in 1..9 loop -- Misses the last element
   Put_Line(Integer'Image(Arr(I)));
end loop;
```

**Fixed Code:**

```ada
for I in Arr'Range loop -- Uses the full range
   Put_Line(Integer'Image(Arr(I)));
end loop;
```

---

## **13. Glossary**


| Term                           | Definition                                                                                                                    |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **LLM (Large Language Model)** | A machine learning model trained on vast text data, capable of generating human-like text, including code.                    |
| **Deadlock**                   | A state where two or more tasks are blocked forever, each waiting for the other to release a resource.                        |
| **Race Condition**             | A situation where the outcome of a program depends on the timing or interleaving of tasks.                                    |
| **Priority Inversion**         | A scenario where a low-priority task holds a resource needed by a high-priority task, causing the high-priority task to wait. |
| **Strong Typing**              | A type system where types are strictly enforced, reducing type-related errors.                                                |
| **Protected Object**           | An Ada construct for safe concurrent access to shared data.                                                                   |
| **Task**                       | A concurrent unit of execution in Ada.                                                                                        |
| **Generic**                    | A template for creating reusable code that works with different types.                                                        |
| **Discriminant**               | A parameter in a record type that determines which variant of the record is active.                                           |
| **Attribute**                  | A property of a type or object in Ada, accessed with tick notation (e.g., `'Length`, `'First`).                               |
| **Rendezvous**                 | A synchronization mechanism in Ada where tasks meet to exchange data or signals.                                              |
| **Heisenbug**                  | A bug that disappears or alters its behavior when debugging tools are applied.                                                |
| **GNATcheck**                  | A static analysis tool for Ada that detects potential errors and style violations.                                            |
| **CodePeer**                   | A static analysis tool for Ada that detects runtime errors and concurrency issues.                                            |


---

## **14. References**

- Ada 2022 Reference Manual (ISO/IEC 8652:2022)
- [AdaCore Documentation](https://docs.adacore.com/)
- [GNATcheck Docs](https://docs.adacore.com/gnatcheck-docs/)
- [CodePeer](https://www.adacore.com/codepeer)
- [GNAT Studio](https://www.adacore.com/gnatstudio)
- [AUnit GitHub](https://github.com/AdaCore/aunit)

---

*Last updated: August 2, 2026*