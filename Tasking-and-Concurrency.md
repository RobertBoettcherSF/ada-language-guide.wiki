# Tasking and Concurrency

> *Ada’s **tasking** model is one of its most powerful features, enabling **safe, concurrent, and parallel** programming. This guide covers the fundamentals of Ada tasking, synchronization, and best practices—especially for LLMs.*

---

## 🎯 **Introduction to Ada Tasking**

Ada’s **tasking** model is designed for:

- **Concurrency:** Running multiple operations simultaneously.
- **Parallelism:** Executing tasks on multi-core processors.
- **Safety:** Preventing race conditions and ensuring deterministic behavior.
- **Real-Time Systems:** Supporting strict timing constraints (e.g., avionics, embedded systems).

### **Key Concepts**


| **Concept**          | **Description**                                                                          | **Example**                                          |
| -------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Task**             | A **concurrent unit** of execution (similar to a thread in other languages).             | `task My_Task;`                                      |
| **Task Type**        | A **type** that defines a task’s interface (entries, parameters).                        | `task type Worker;`                                  |
| **Task Body**        | The **implementation** of a task or task type.                                           | `task body My_Task is ... end My_Task;`              |
| **Entry**            | A **synchronization point** for communication between tasks.                             | `entry Start;`                                       |
| **Accept Statement** | **Receives** a call to an entry and executes a block of code.                            | `accept Start do ... end Start;`                     |
| **Select Statement** | **Conditionally** accepts entries or delays.                                             | `select accept Start; or delay 1.0; end select;`     |
| **Rendezvous**       | A **synchronized interaction** between two tasks (caller and acceptor).                  | Caller: `My_Task.Start;` Acceptor: `accept Start;`   |
| **Protected Object** | A **shared data structure** with synchronized access (alternative to low-level tasking). | `protected type Shared_Data is ... end Shared_Data;` |


---

## 🏗 **Basic Tasking**

### **1. Declaring and Using Tasks**

#### **Single Task**

A **single task** is declared and defined in one place. It runs **concurrently** with the main program.

##### **Example: Simple Task**

```ada
-- Declare a single task
procedure Main is
   -- Task declaration
   task Hello_Task;
   
   -- Task body (implementation)
   task body Hello_Task is
   begin
      Put_Line("Hello from Hello_Task!");
   end Hello_Task;

begin
   -- Main program continues while Hello_Task runs
   Put_Line("Hello from Main!");
   
   -- Wait for Hello_Task to complete (not strictly necessary here)
   null;
end Main;
```

#### **Output (Order May Vary):**

```
Hello from Hello_Task!
Hello from Main!
-- or --
Hello from Main!
Hello from Hello_Task!
```

---

### **2. Task Types**

A **task type** defines a **reusable** task template. You can declare **multiple instances** of the same task type.

##### **Example: Task Type**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   -- Define a task type
   task type Worker;
   
   -- Task body for Worker
   task body Worker is
   begin
      Put_Line("Worker task running!");
   end Worker;
   
   -- Declare two instances of Worker
   W1: Worker;
   W2: Worker;

begin
   Put_Line("Main program running!");
end Main;
```

#### **Output (Order May Vary):**

```
Main program running!
Worker task running!
Worker task running!
```

---

## 🔄 **Task Communication**

Tasks communicate via **entries** (synchronization points) and **rendezvous** (synchronized interactions).

### **1. Entries and Accept Statements**

An **entry** is like a **method** that another task can call. The task **accepts** the call and executes a block of code.

##### **Example: Task with an Entry**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   -- Task type with an entry
   task type Printer is
      entry Print(Message: String);
   end Printer;
   
   -- Task body with accept statement
   task body Printer is
   begin
      loop
         -- Accept a call to the Print entry
         select
            accept Print(Message: String) do
               Put_Line("Printing: " & Message);
            end Print;
         or
            terminate;  -- lets the program finish
         end select;
      end loop;
   end Printer;
   
   -- Declare a Printer task
   P: Printer;

begin
   -- Call the Print entry
   P.Print("Hello, Ada!");
   P.Print("Tasking is powerful!");
end Main;
```

#### **Output:**

```
Printing: Hello, Ada!
Printing: Tasking is powerful!
```

---

### **2. Parameters in Entries**

Entries can have **parameters** (similar to subprograms). Use `in`, `out`, or `in out` modes.

##### **Example: Entry with Parameters**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   task type Calculator is
      entry Add(X, Y: Integer; Result: out Integer);
   end Calculator;
   
   task body Calculator is
   begin
      loop
         select
            accept Add(X, Y: Integer; Result: out Integer) do
               Result := X + Y;
            end Add;
         or
            terminate;  -- lets the program finish
         end select;
      end loop;
   end Calculator;
   
   C: Calculator;
   Sum: Integer;

begin
   -- Call the Add entry
   C.Add(3, 5, Sum);
   Put_Line("3 + 5 = " & Integer'Image(Sum));
end Main;
```

#### **Output:**

```
3 + 5 = 8
```

---

## ⚡ **Synchronization with `select`**

The `select` statement allows tasks to **conditionally accept entries** or **time out** (e.g., with `delay` or `terminate`).

### **1. Conditional Entry Acceptance**

Use `select` to **accept one of multiple entries** or **delay** if no entry is called.

##### **Example: Conditional Accept**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   task type Server is
      entry Start;
      entry Stop;
   end Server;
   
   task body Server is
   begin
      loop
         select
            accept Start do
               Put_Line("Server started!");
            end Start;
         or
            accept Stop do
               Put_Line("Server stopped!");
            end Stop;
            exit;  -- cannot exit the loop from inside the accept body
         or
            delay 1.0;  -- Timeout after 1 second
            Put_Line("Server idle...");
         end select;
      end loop;
   end Server;
   
   S: Server;

begin
   S.Start;
   delay 1.5;  -- one 1-second timeout passes
   S.Stop;
end Main;
```

#### **Output:**

```
Server started!
Server idle...
Server stopped!
```

---

### **2. Terminate Alternative**

Use `terminate` to **exit the task** when the main program finishes.

##### **Example: Terminate Alternative**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   task type Background_Task is
      entry Do_Work;
   end Background_Task;
   
   task body Background_Task is
   begin
      loop
         select
            accept Do_Work do
               Put_Line("Working...");
            end Do_Work;
         or
            terminate;  -- Exit when the main program finishes
         end select;
      end loop;
   end Background_Task;
   
   B: Background_Task;

begin
   B.Do_Work;
   -- Main program ends here; Background_Task will terminate
end Main;
```

---

## 🛡 **Protected Objects**

**Protected objects** provide a **higher-level** way to synchronize access to shared data, avoiding the complexity of low-level tasking.

### **1. Basic Protected Object**

A **protected object** encapsulates **data** and **operations** that access it, with **automatic synchronization**.

##### **Example: Protected Counter**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   -- Define a protected type
   protected type Counter is
      -- Procedures to modify data
      procedure Increment;
      procedure Decrement;
      
      -- Function to read data
      function Get return Integer;
   private
      -- Data (must be in the private part)
      Value: Integer := 0;
   end Counter;
   
   -- Implement the protected type
   protected body Counter is
      procedure Increment is
      begin
         Value := Value + 1;
      end Increment;
      
      procedure Decrement is
      begin
         Value := Value - 1;
      end Decrement;
      
      function Get return Integer is
      begin
         return Value;
      end Get;
   end Counter;
   
   -- Declare a protected object
   C: Counter;

begin
   C.Increment;
   C.Increment;
   Put_Line("Counter value: " & Integer'Image(C.Get));
   
   C.Decrement;
   Put_Line("Counter value: " & Integer'Image(C.Get));
end Main;
```

#### **Output:**

```
Counter value: 2
Counter value: 1
```

---

### **2. Protected Objects with Entries**

Protected objects can also have **entries** for more complex synchronization.

##### **Example: Protected Buffer**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   -- Protected buffer type
   protected type Buffer(Size: Positive) is
      -- Entries for synchronized access
      entry Append(Char: Character);
      entry Take(Char: out Character);
      
      -- Function to check if buffer is empty
      function Is_Empty return Boolean;
   private
      -- Data (must be in the private part)
      Data: String(1 .. Size);
      Length: Integer := 0;
   end Buffer;
   
   -- Implement the protected buffer
   protected body Buffer is
      entry Append(Char: Character) when Length < Size is
      begin
         Length := Length + 1;
         Data(Length) := Char;
      end Append;
      
      entry Take(Char: out Character) when Length > 0 is
      begin
         Char := Data(1);
         Data(1 .. Length - 1) := Data(2 .. Length);
         Length := Length - 1;
      end Take;
      
      function Is_Empty return Boolean is
      begin
         return Length = 0;
      end Is_Empty;
   end Buffer;
   
   -- Declare a buffer of size 10
   B: Buffer(10);
   C: Character;

begin
   -- Append characters
   B.Append('A');
   B.Append('B');
   B.Append('C');
   
   -- Take characters
   B.Take(C);
   Put_Line("Took: " & C);
   
   B.Take(C);
   Put_Line("Took: " & C);
end Main;
```

#### **Output:**

```
Took: A
Took: B
```

---

## 🚨 **Common Pitfalls for LLMs**

LLMs often struggle with Ada tasking due to its **unique syntax** and **synchronization requirements**. Here are common mistakes and how to avoid them:


| **Mistake**                      | **Example of LLM Mistake**                    | **Fix**                                                         | **Explanation**                                                         |
| -------------------------------- | --------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Missing task body                | `task My_Task;` (no body)                     | `task My_Task; task body My_Task is ... end My_Task;`           | Every task must have a body.                                            |
| Incorrect `accept` syntax        | `accept Start;` (no `do` block)               | `accept Start do ... end Start;`                                | `accept` statements must include a `do` block.                          |
| Infinite loops without `select`  | `loop accept Start; end loop;`                | `loop select accept Start; or terminate; end select; end loop;` | Always include a `terminate` or `delay` alternative to avoid deadlocks. |
| Forgetting `or` in `select`      | `select accept A; accept B; end select;`      | `select accept A; or accept B; end select;`                     | Use `or` to separate alternatives in `select`.                          |
| Incorrect entry parameters       | `entry Add(X: Integer, Y);` (missing mode)    | `entry Add(X, Y: in Integer; Result: out Integer);`             | Always specify parameter modes (`in`, `out`, `in out`).                 |
| Race conditions with shared data | Directly modifying shared variables in tasks. | Use **protected objects** or **entries** for synchronization.   | Ada does not allow direct shared variable access between tasks.         |
| Not handling task termination    | Tasks run forever without `terminate`.        | Include `terminate` in `select` statements.                     | Ensures tasks exit when the main program finishes.                      |


---

## 🤖 **LLM-Specific Tips for Tasking**

### **1. Always Include Task Bodies**

LLMs may forget to define the **body** of a task. **Always pair task declarations with bodies.**

#### **❌ Bad (Missing Body)**

```ada
procedure Main is
   task My_Task;  -- Error: No body
begin
   null;
end Main;
```

#### **✅ Good (With Body)**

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

---

### **2. Use `select` with `terminate`**

LLMs may create tasks that **run forever**. Use `select` with `terminate` to allow tasks to exit.

#### **❌ Bad (Infinite Loop)**

```ada
task body My_Task is
begin
   loop
      accept Do_Something;
   end loop;  -- Runs forever
end My_Task;
```

#### **✅ Good (With Terminate)**

```ada
task body My_Task is
begin
   loop
      select
         accept Do_Something;
      or
         terminate;  -- Exits when main program finishes
      end select;
   end loop;
end My_Task;
```

---

### **3. Avoid Direct Shared Variable Access**

LLMs may try to **share variables directly** between tasks, leading to race conditions. Use **protected objects** or **entries** instead.

#### **❌ Bad (Direct Shared Access)**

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

#### **✅ Good (Protected Object)**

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

---

### **4. Use `delay` for Timeouts**

LLMs may not account for **blocking** in tasks. Use `delay` in `select` statements to avoid deadlocks.

#### **❌ Bad (Blocking Forever)**

```ada
task body My_Task is
begin
   accept Start;  -- Blocks forever if Start is never called
end My_Task;
```

#### **✅ Good (With Timeout)**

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

---

### **5. Specify Entry Modes**

LLMs may omit **parameter types and modes** (`in`, `out`, `in out`) in entries. Types are required; modes default to `in`, but **always specify modes** for clarity.

#### **❌ Bad (Missing Modes)**

```ada
entry Add(X, Y);  -- Error: missing parameter types (modes default to in)
```

#### **✅ Good (With Modes)**

```ada
entry Add(X, Y: in Integer; Result: out Integer);
```

---

## 📌 **Checklist for Tasking and Concurrency**

- [ ] **All tasks have bodies** (e.g., `task body My_Task is ...`).
- [ ] **All `accept` statements include `do` blocks** (e.g., `accept Start do ... end Start;`).
- [ ] **`select` statements include `terminate` or `delay`** to avoid deadlocks.
- [ ] **Shared data is protected** (use **protected objects** or **entries**).
- [ ] **Entry parameters have modes** (e.g., `in`, `out`, `in out`).
- [ ] **Tasks are not left running forever** (use `terminate` or timeouts).

---

## 🌟 **Real-World Use Cases**

### **1. Producer-Consumer Pattern**

A **producer** task generates data, and a **consumer** task processes it using a **protected buffer**.

#### **Example: Producer-Consumer**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Producer_Consumer is
   -- Protected buffer type
   protected type Buffer is
      entry Append(Char: Character);
      entry Take(Char: out Character);
   private
      Data: String(1 .. 10);
      Length: Integer := 0;
   end Buffer;
   
   protected body Buffer is
      entry Append(Char: Character) when Length < 10 is
      begin
         Length := Length + 1;
         Data(Length) := Char;
      end Append;
      
      entry Take(Char: out Character) when Length > 0 is
      begin
         Char := Data(1);
         Data(1 .. Length - 1) := Data(2 .. Length);
         Length := Length - 1;
      end Take;
   end Buffer;
   
   -- Buffer instance
   B: Buffer;
   
   -- Producer task
   task Producer;
   task body Producer is
   begin
      for C in Character range 'A' .. 'Z' loop
         B.Append(C);
         delay 0.1;  -- Simulate work
      end loop;
   end Producer;
   
   -- Consumer task
   task Consumer;
   task body Consumer is
      Char: Character;
   begin
      for I in 1 .. 26 loop  -- one Take per produced letter
         B.Take(Char);
         Put_Line("Consumed: " & Char);
      end loop;
   end Consumer;

begin
   null;  -- Main program waits for tasks to finish
end Producer_Consumer;
```

---

### **2. Parallel Computation**

Use tasks to **parallelize computations** (e.g., matrix multiplication, simulations).

#### **Example: Parallel Sum**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Parallel_Sum is
   -- Shared result
   protected type Result is
      procedure Add(X: Integer);
      function Get return Integer;
   private
      Value: Integer := 0;
   end Result;
   
   protected body Result is
      procedure Add(X: Integer) is
      begin
         Value := Value + X;
      end Add;
      
      function Get return Integer is
      begin
         return Value;
      end Get;
   end Result;
   
   R: Result;
   
   -- Worker task type
   task type Worker(Start, Finish: Integer);  -- "end" is reserved
   task body Worker is
      Sum: Integer := 0;
   begin
      for I in Start .. Finish loop
         Sum := Sum + I;
      end loop;
      R.Add(Sum);
   end Worker;
   
   -- Create worker tasks
   W1: Worker(1, 100);
   W2: Worker(101, 200);
   W3: Worker(201, 300);

begin
   delay 1.0;  -- Wait for tasks to finish
   Put_Line("Total sum: " & Integer'Image(R.Get));
end Parallel_Sum;
```

#### **Output:**

```
Total sum: 45150
```

---

## 📚 **Further Reading**

- [**Ada Reference Manual: Tasking**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-9-1.html) – Official specification for tasking.
- [**Ada Reference Manual: Protected Objects**](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-9-4.html) – Official specification for protected objects.
- [**AdaCore’s Concurrency Guide**](https://www.adacore.com/papers/concurrency/) – In-depth guide to Ada concurrency.
- [**Learn Ada: Tasking**](https://learn.adacore.com/courses/ada_for_the_cpp_or_java_developer/chapters/19._Tasking.html) – Tutorials and examples.
- [**GNAT’s Tasking Implementation**](https://docs.adacore.com/gnat_rm-docs/html/gnat_rm/gnat_rm.html#the-gnat-implementation-of-tasking) – GNAT-specific details.

---

## 🤝 **Contributing**

Found a mistake or have additional examples for tasking and concurrency? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls)!