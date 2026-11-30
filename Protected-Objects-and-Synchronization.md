# Ada: **Protected Objects and Synchronization**

---

## **Overview**

**Protected objects** in Ada are a **lightweight, type-safe mechanism** for **synchronizing access to shared data** in concurrent programs. Unlike tasks, which are **active** (execute code), protected objects are **passive** (protect data) and provide **mutual exclusion** for operations on shared resources.

Protected objects are ideal for:

- **Shared data protection** (e.g., global variables, counters, buffers).
- **Fine-grained synchronization** (e.g., locks, semaphores).
- **Efficient concurrency** (lower overhead than tasks).
- **Deterministic synchronization** (avoids race conditions and deadlocks).

---

## **1. Why Use Protected Objects?**


| Feature              | Benefit                                                               |
| -------------------- | --------------------------------------------------------------------- |
| **Mutual Exclusion** | Ensures **only one task** can access the protected data at a time.    |
| **Type Safety**      | Compile-time checks for **protected operations**.                     |
| **Lightweight**      | Lower overhead than tasks (no separate thread of execution).          |
| **Deterministic**    | Predictable synchronization behavior.                                 |
| **Flexible**         | Supports **procedures, functions, and entries** for synchronization.  |
| **Reusable**         | Can be instantiated as **generic packages** for different data types. |


---

## **2. Core Concepts**

### **Key Terms**


| Term                      | Description                                                                             |
| ------------------------- | --------------------------------------------------------------------------------------- |
| **`Protected Object`**    | A **passive** entity that encapsulates **shared data** and **synchronized operations**. |
| **`Protected Type`**      | A **type** for declaring protected objects (like a class for protected objects).        |
| **`Protected Procedure`** | A **synchronized operation** that modifies protected data.                              |
| **`Protected Function`**  | A **synchronized operation** that reads protected data.                                 |
| **`Protected Entry`**     | A **synchronized operation** that can **block** (like a task entry).                    |
| **`Barrier`**             | A **synchronization point** that requires all tasks to wait until a condition is met.   |
| **`Requeue`**             | **Transfer control** from one protected operation to another.                           |


---

## **3. Declaring Protected Objects**

### **Single Protected Object**

Declare a **single protected object** (like a global variable):

```ada
protected Counter is
   procedure Increment;
   procedure Decrement;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter;

protected body Counter is
   procedure Increment is
   begin
      Count := Count + 1;
   end Increment;

   procedure Decrement is
   begin
      Count := Count - 1;
   end Decrement;

   function Value return Integer is
   begin
      return Count;
   end Value;
end Counter;
```

---

### **Protected Type**

Declare a **protected type** to create multiple instances:

```ada
protected type Counter_Type is
   procedure Increment;
   procedure Decrement;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter_Type;

protected body Counter_Type is
   procedure Increment is
   begin
      Count := Count + 1;
   end Increment;

   procedure Decrement is
   begin
      Count := Count - 1;
   end Decrement;

   function Value return Integer is
   begin
      return Count;
   end Value;
end Counter_Type;

-- Create instances
C1, C2 : Counter_Type;
```

---

### **Example: Simple Protected Object**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Simple_Protected_Object_Example is
   protected Counter is
      procedure Increment;
      procedure Decrement;
      function Value return Integer;
   private
      Count : Integer := 0;
   end Counter;

   protected body Counter is
      procedure Increment is
      begin
         Count := Count + 1;
      end Increment;

      procedure Decrement is
      begin
         Count := Count - 1;
      end Decrement;

      function Value return Integer is
      begin
         return Count;
      end Value;
   end Counter;

begin
   Counter.Increment;
   Counter.Increment;
   Put_Line("Count: " & Integer'Image(Counter.Value));
   Counter.Decrement;
   Put_Line("Count: " & Integer'Image(Counter.Value));
end Simple_Protected_Object_Example;
```

**Output:**

```
Count:  2
Count:  1
```

---

## **4. Protected Operations**

Protected objects support **three types of operations**:


| Operation Type            | Description                                              | Syntax                             |
| ------------------------- | -------------------------------------------------------- | ---------------------------------- |
| **`Protected Procedure`** | **Modifies** protected data (exclusive access).          | `procedure Op;`                    |
| **`Protected Function`**  | **Reads** protected data (concurrent access allowed).    | `function Op return T;`            |
| **`Protected Entry`**     | **Blocks** until a condition is met (like a task entry). | `entry Op(Params) when Condition;` |


---

### **Rules for Protected Operations**

1. **Protected Procedures**: **Exclusive access** (only one task can execute at a time).
2. **Protected Functions**: **Concurrent access** (multiple tasks can read simultaneously).
3. **Protected Entries**: **Blocking** (tasks queue until the condition is true).

---

### **Example: Protected Procedures and Functions**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Protected_Operations_Example is
   protected Shared_Data is
      procedure Set(Value : Integer);
      function Get return Integer;
   private
      Data : Integer := 0;
   end Shared_Data;

   protected body Shared_Data is
      procedure Set(Value : Integer) is
      begin
         Data := Value;
      end Set;

      function Get return Integer is
      begin
         return Data;
      end Get;
   end Shared_Data;

begin
   Shared_Data.Set(42);
   Put_Line("Data: " & Integer'Image(Shared_Data.Get));
end Protected_Operations_Example;
```

---

## **5. Protected Entries**

Protected entries allow **conditional synchronization** (like task entries). They can **block** until a condition is met.

### **Declaring Protected Entries**

```ada
type Data_Array is array (1..10) of Integer;  -- components need a named type

protected Buffer is
   entry Insert(Item : Integer);
   entry Remove(Item : out Integer);
   function Is_Empty return Boolean;
private
   Data : Data_Array;
   In_Index, Out_Index : Integer := 1;
   Count : Integer := 0;
end Buffer;

protected body Buffer is
   entry Insert(Item : Integer) when Count < 10 is
   begin
      Data(In_Index) := Item;
      In_Index := (In_Index mod 10) + 1;
      Count := Count + 1;
   end Insert;

   entry Remove(Item : out Integer) when Count > 0 is
   begin
      Item := Data(Out_Index);
      Out_Index := (Out_Index mod 10) + 1;
      Count := Count - 1;
   end Remove;

   function Is_Empty return Boolean is
   begin
      return Count = 0;
   end Is_Empty;
end Buffer;
```

---

### **Example: Using Protected Entries**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Protected_Entries_Example is
   type Data_Array is array (1..5) of Integer;

   protected Buffer is
      entry Insert(Item : Integer);
      entry Remove(Item : out Integer);
      function Is_Empty return Boolean;
   private
      Data : Data_Array;
      In_Index, Out_Index : Integer := 1;
      Count : Integer := 0;
   end Buffer;

   protected body Buffer is
      entry Insert(Item : Integer) when Count < 5 is
      begin
         Data(In_Index) := Item;
         In_Index := (In_Index mod 5) + 1;
         Count := Count + 1;
      end Insert;

      entry Remove(Item : out Integer) when Count > 0 is
      begin
         Item := Data(Out_Index);
         Out_Index := (Out_Index mod 5) + 1;
         Count := Count - 1;
      end Remove;

      function Is_Empty return Boolean is
      begin
         return Count = 0;
      end Is_Empty;
   end Buffer;

   Item : Integer;
begin
   -- Insert items
   Buffer.Insert(1);
   Buffer.Insert(2);

   -- Remove items
   Buffer.Remove(Item);
   Put_Line("Removed: " & Integer'Image(Item));

   Buffer.Remove(Item);
   Put_Line("Removed: " & Integer'Image(Item));
end Protected_Entries_Example;
```

**Output:**

```
Removed:  1
Removed:  2
```

---

## **6. Barriers**

A **barrier** is a **synchronization point** that forces all tasks to **wait** until a **condition** is met. Barriers are useful for **coordinating** multiple tasks.

### **Declaring Barriers**

```ada
protected Barrier is
   entry Wait;
   procedure Release;
private
   Released : Boolean := False;
end Barrier;

protected body Barrier is
   entry Wait when Released or Wait'Count = N is
   begin
      -- Opens once N tasks are queued on Wait (or after Release)
      Released := True;
   end Wait;

   procedure Release is
   begin
      Released := True;
   end Release;
end Barrier;
```

---

### **Example: Simple Barrier**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Barrier_Example is
   N : constant Integer := 3;

   protected Sync is
      entry Wait;
      procedure Release;
   private
      Released : Boolean := False;
   end Sync;

   protected body Sync is
      entry Wait when Released or Wait'Count = N is
      begin
         -- Opens once N tasks are queued on Wait (or after Release)
         Released := True;
      end Wait;

      procedure Release is
      begin
         Released := True;
      end Release;
   end Sync;

   task type Worker(Id : Integer);

   task body Worker is
   begin
      Put_Line("Worker " & Integer'Image(Id) & " waiting at barrier.");
      Sync.Wait;
      Put_Line("Worker " & Integer'Image(Id) & " passed barrier.");
   end Worker;

   -- Discriminated tasks without defaults can't be array components
   W1 : Worker(1);
   W2 : Worker(2);
   W3 : Worker(3);

begin
   delay 1.0;  -- Let workers reach the barrier
   Sync.Release;  -- Release all workers
end Barrier_Example;
```

**Possible Output:**

```
Worker  1 waiting at barrier.
Worker  2 waiting at barrier.
Worker  3 waiting at barrier.
Worker  1 passed barrier.
Worker  2 passed barrier.
Worker  3 passed barrier.
```

---

## **7. Requeue Statements**

A **`requeue`** statement allows a **protected entry** to **transfer control** to another **protected entry** (either in the same or a different protected object). This is useful for **priority handling** or **multi-stage synchronization**.

### **Syntax**

```ada
entry First_Stage;
entry Second_Stage;

-- In the body:
entry First_Stage when Condition is
begin
   -- Do something
   requeue Second_Stage;
end First_Stage;

entry Second_Stage when Other_Condition is
begin
   -- Do something else
end Second_Stage;
```

---

### **Example: Requeue**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Requeue_Example is
   protected Resource is
      entry Request(Priority : Integer);
      entry Process_High;
      entry Process_Low;
   private
      High_Priority_Queue : Integer := 0;
      Low_Priority_Queue : Integer := 0;
   end Resource;

   protected body Resource is
      -- Barriers cannot refer to entry parameters: test inside the body
      entry Request(Priority : Integer) when True is
      begin
         if Priority = 1 then
            requeue Process_High;
         else
            requeue Process_Low;
         end if;
      end Request;

      entry Process_High when High_Priority_Queue < 5 is
      begin
         High_Priority_Queue := High_Priority_Queue + 1;
         Put_Line("Processing high priority request.");
      end Process_High;

      entry Process_Low when Low_Priority_Queue < 5 is
      begin
         Low_Priority_Queue := Low_Priority_Queue + 1;
         Put_Line("Processing low priority request.");
      end Process_Low;
   end Resource;

begin
   Resource.Request(1);  -- High priority
   Resource.Request(0);  -- Low priority
end Requeue_Example;
```

**Possible Output:**

```
Processing high priority request.
Processing low priority request.
```

---

## **8. Protected Object Attributes**

Ada provides **attributes** to inspect protected object properties:


| Attribute        | Description                                 | Example      |
| ---------------- | ------------------------------------------- | ------------ |
| **`E'Count`**    | Number of tasks queued on entry `E` (usable in barriers). | `Wait'Count` |


---

## **9. Generic Protected Objects**

Protected objects can be placed in a **generic package** to work with **different types** (here, any integer type):

```ada
generic
   type T is range <>;  -- any integer type (needs + and -)
package Generic_Counter is
   protected Counter is
      procedure Increment;
      procedure Decrement;
      function Value return T;
   private
      Count : T := 0;
   end Counter;
end Generic_Counter;

-- Instantiate for Integer
package Integer_Counter is new Generic_Counter(T => Integer);
```

---

### **Example: Generic Protected Counter**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Generic_Protected_Example is
   generic
      type T is range <>;  -- any integer type (needs + and -)
   package Generic_Counter is
      protected Counter is
         procedure Increment;
         procedure Decrement;
         function Value return T;
      private
         Count : T := 0;
      end Counter;
   end Generic_Counter;

   package body Generic_Counter is
      protected body Counter is
         procedure Increment is
         begin
            Count := Count + 1;
         end Increment;

         procedure Decrement is
         begin
            Count := Count - 1;
         end Decrement;

         function Value return T is
         begin
            return Count;
         end Value;
      end Counter;
   end Generic_Counter;

   -- Instantiate for Integer
   package Integer_Counter is new Generic_Counter(T => Integer);
   use Integer_Counter;

begin
   Counter.Increment;
   Counter.Increment;
   Put_Line("Count: " & Integer'Image(Counter.Value));
end Generic_Protected_Example;
```

---

## **10. Protected Objects vs. Tasks**


| Feature               | Protected Objects                       | Tasks                  |
| --------------------- | --------------------------------------- | ---------------------- |
| **Concurrency Model** | Passive (protects data)                 | Active (executes code) |
| **Overhead**          | Low                                     | High                   |
| **Synchronization**   | Mutual exclusion for procedures/entries | Rendezvous             |
| **Communication**     | Shared data access                      | Entries, rendezvous    |
| **Blocking**          | Entries can block                       | Entries always block   |
| **Use Case**          | Shared data protection                  | Parallel execution     |


---

### **When to Use Protected Objects**

- **Shared data protection** (e.g., global variables, counters, buffers).
- **Lightweight synchronization** (e.g., locks, semaphores).
- **Fine-grained control** (e.g., conditional access with `when` clauses).

### **When to Use Tasks**

- **Parallel execution** (e.g., running multiple computations concurrently).
- **Asynchronous operations** (e.g., background tasks, event handling).
- **Distributed systems** (e.g., client-server models).

---

## **11. Best Practices**

### **✅ Do**

- **Use protected objects for shared data** (avoid manual locks or mutexes).
- **Minimize the scope of protected operations** (keep them short to reduce blocking).
- **Use `when` clauses for conditional synchronization** (e.g., buffer full/empty conditions).
- **Prefer protected functions for read-only access** (allows concurrent reads).
- **Use `requeue` for multi-stage synchronization** (e.g., priority queues).
- **Handle exceptions in protected operations** (avoid abnormal termination).
- **Use generic protected objects** for reusable synchronization primitives.

### **❌ Avoid**

- **Long-running protected operations** (can block other tasks).
- **Nested protected operations** (can lead to deadlocks).
- **Using protected objects for parallel execution** (use tasks instead).
- **Assuming FIFO order for entries** (Ada does not guarantee FIFO for entry queues).
- **Ignoring priority inversion** (use `pragma Priority` for real-time systems).

---

## **12. Common Pitfalls**


| Issue                   | Solution                                                         |
| ----------------------- | ---------------------------------------------------------------- |
| **Deadlock**            | Use `when` clauses to avoid indefinite blocking.                 |
| **Priority Inversion**  | Use `pragma Priority` to assign priorities to protected objects. |
| **Starvation**          | Use fair scheduling policies (e.g., `FIFO_Within_Priorities`).   |
| **Long Blocking Times** | Keep protected operations short.                                 |
| **Race Conditions**     | Ensure all shared data access is through protected objects.      |


---

## **13. Example: Thread-Safe Counter**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Thread_Safe_Counter_Example is
   protected Counter is
      procedure Increment;
      procedure Decrement;
      function Value return Integer;
   private
      Count : Integer := 0;
   end Counter;

   protected body Counter is
      procedure Increment is
      begin
         Count := Count + 1;
      end Increment;

      procedure Decrement is
      begin
         Count := Count - 1;
      end Decrement;

      function Value return Integer is
      begin
         return Count;
      end Value;
   end Counter;

   task type Incrementer;

   task body Incrementer is
   begin
      for I in 1..1000 loop
         Counter.Increment;
      end loop;
   end Incrementer;

   task type Decrementer;

   task body Decrementer is
   begin
      for I in 1..500 loop
         Counter.Decrement;
      end loop;
   end Decrementer;

   Incrementers : array (1..10) of Incrementer;
   Decrementers : array (1..5) of Decrementer;

begin
   delay 1.0;  -- Wait for tasks to finish
   Put_Line("Final count: " & Integer'Image(Counter.Value));
end Thread_Safe_Counter_Example;
```

**Output:**

```
Final count:  7500
```

---

## **14. Example: Producer-Consumer with Protected Buffer**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Producer_Consumer_Protected_Buffer is
   Buffer_Size : constant Integer := 10;

   type Data_Array is array (1..Buffer_Size) of Integer;

   protected Buffer is
      entry Insert(Item : Integer);
      entry Remove(Item : out Integer);
      function Is_Empty return Boolean;
      function Is_Full return Boolean;
   private
      Data : Data_Array;
      In_Index, Out_Index : Integer := 1;
      Count : Integer := 0;
   end Buffer;

   protected body Buffer is
      entry Insert(Item : Integer) when Count < Buffer_Size is
      begin
         Data(In_Index) := Item;
         In_Index := (In_Index mod Buffer_Size) + 1;
         Count := Count + 1;
      end Insert;

      entry Remove(Item : out Integer) when Count > 0 is
      begin
         Item := Data(Out_Index);
         Out_Index := (Out_Index mod Buffer_Size) + 1;
         Count := Count - 1;
      end Remove;

      function Is_Empty return Boolean is
      begin
         return Count = 0;
      end Is_Empty;

      function Is_Full return Boolean is
      begin
         return Count = Buffer_Size;
      end Is_Full;
   end Buffer;

   task type Producer;

   task body Producer is
   begin
      for I in 1..15 loop
         Buffer.Insert(I);
         Put_Line("Produced: " & Integer'Image(I));
         delay 0.1;
      end loop;
   end Producer;

   task type Consumer;

   task body Consumer is
      Item : Integer;
   begin
      for I in 1..15 loop
         Buffer.Remove(Item);
         Put_Line("Consumed: " & Integer'Image(Item));
         delay 0.2;
      end loop;
   end Consumer;

   P : Producer;
   C : Consumer;

begin
   null;  -- Tasks run automatically
end Producer_Consumer_Protected_Buffer;
```

---

## **15. Example: Semaphore Implementation**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Semaphore_Example is
   protected type Semaphore(Initial : Integer) is
      entry Acquire;
      procedure Release;
   private
      Count : Integer := Initial;
   end Semaphore;

   protected body Semaphore is
      entry Acquire when Count > 0 is
      begin
         Count := Count - 1;
      end Acquire;

      procedure Release is
      begin
         Count := Count + 1;
      end Release;
   end Semaphore;

   S : Semaphore(1);  -- Binary semaphore (mutex)

   task type Worker(Id : Integer);

   task body Worker is
   begin
      S.Acquire;
      Put_Line("Worker " & Integer'Image(Id) & " acquired semaphore.");
      delay 0.5;
      Put_Line("Worker " & Integer'Image(Id) & " releasing semaphore.");
      S.Release;
   end Worker;

   W1 : Worker(1);
   W2 : Worker(2);
   W3 : Worker(3);

begin
   null;  -- Workers run automatically
end Semaphore_Example;
```

**Possible Output:**

```
Worker  1 acquired semaphore.
Worker  1 releasing semaphore.
Worker  2 acquired semaphore.
Worker  2 releasing semaphore.
Worker  3 acquired semaphore.
Worker  3 releasing semaphore.
```

---

## **16. Example: Readers-Writers Problem**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Readers_Writers_Example is
   protected Database is
      entry Start_Read;
      procedure End_Read;
      entry Start_Write;
      procedure End_Write;
   private
      Readers : Integer := 0;
      Writing : Boolean := False;
   end Database;

   protected body Database is
      entry Start_Read when not Writing is
      begin
         Readers := Readers + 1;
      end Start_Read;

      procedure End_Read is
      begin
         Readers := Readers - 1;
      end End_Read;

      entry Start_Write when Readers = 0 and not Writing is
      begin
         Writing := True;
      end Start_Write;

      procedure End_Write is
      begin
         Writing := False;
      end End_Write;
   end Database;

   task type Reader(Id : Integer);

   task body Reader is
   begin
      Database.Start_Read;
      Put_Line("Reader " & Integer'Image(Id) & " is reading.");
      delay 0.1;
      Database.End_Read;
   end Reader;

   task type Writer(Id : Integer);

   task body Writer is
   begin
      Database.Start_Write;
      Put_Line("Writer " & Integer'Image(Id) & " is writing.");
      delay 0.2;
      Database.End_Write;
   end Writer;

   R1 : Reader(1);
   R2 : Reader(2);
   R3 : Reader(3);
   W1 : Writer(1);
   W2 : Writer(2);

begin
   null;  -- Tasks run automatically
end Readers_Writers_Example;
```

---

## **17. Performance Considerations**

- **Protected Procedure Overhead**: Protected procedures have **lower overhead** than tasks but **higher overhead** than unrestricted procedures.
- **Protected Function Overhead**: Protected functions have **minimal overhead** (concurrent access allowed).
- **Entry Overhead**: Protected entries have **higher overhead** due to blocking and condition checking.
- **Avoid Long Operations**: Keep protected operations **short** to minimize blocking.
- **Use `when` Clauses**: Reduce blocking by using **conditional entries**.

---

## **18. Comparison with Other Languages**


| Feature                         | Ada (Protected Objects) | C++ (Mutex)                  | Java (`synchronized`) | Go (Mutex)                   | Rust (Mutex)                       |
| ------------------------------- | ----------------------- | ---------------------------- | --------------------- | ---------------------------- | ---------------------------------- |
| **Built-in Synchronization**    | ✅ Yes                   | ❌ No (requires `std::mutex`) | ✅ Yes                 | ❌ No (requires `sync.Mutex`) | ❌ No (requires `std::sync::Mutex`) |
| **Type Safety**                 | ✅ Compile-time          | ❌ Runtime                    | ✅ Compile-time        | ❌ Runtime                    | ✅ Compile-time                     |
| **Mutual Exclusion**            | ✅ Built-in              | ✅ Manual                     | ✅ Built-in            | ✅ Manual                     | ✅ Manual                           |
| **Conditional Synchronization** | ✅ `when` clauses        | ✅ Condition variables        | ✅ `wait/notify`       | ✅ Condition variables        | ✅ Condition variables              |
| **Reentrancy**                  | ❌ No (exclusive access) | ❌ No                         | ❌ No                  | ❌ No                         | ❌ No                               |
| **Overhead**                    | ✅ Low                   | ⚠️ Moderate                  | ⚠️ Moderate           | ✅ Low                        | ✅ Low                              |
| **Deadlock Prevention**         | ✅ Compile-time checks   | ❌ Runtime                    | ❌ Runtime             | ❌ Runtime                    | ❌ Runtime                          |


---

## **19. Further Reading**

- [Ada Reference Manual (ARM) - Protected Objects](https://www.ada-auth.org/standards/22rm/html/RM-9-4.html)
- [AdaCore: Protected Objects Documentation](https://docs.adacore.com/live/wave/docs/html/lrm_ugn/html/lrm_ugn/protected_objects.html)
- [Learn Ada: Protected Objects](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#protected-objects)
- [GNAT User’s Guide: Protected Objects](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#protected-objects)
- [Ada 95 Rationale: Protected Objects](http://www.ada-auth.org/standards/95rat/html/RAT-11-2.html)
- [Concurrency in Ada (Tutorial)](https://www.adacore.com/uploads/documents/AdaCore-Concurrency-Tutorial.pdf)

---

## **20. FAQ**

### **Q: How do I declare a protected object?**

A: Use the `protected` keyword:

```ada
protected My_Protected_Object is
   -- Operations
private
   -- Data
end My_Protected_Object;
```

### **Q: How do I declare a protected type?**

A: Use `protected type`:

```ada
protected type My_Protected_Type is
   -- Operations
private
   -- Data
end My_Protected_Type;
```

### **Q: How do I use a protected object?**

A: Call its operations like a record:

```ada
My_Protected_Object.Operation;
```

### **Q: How do I make a protected operation block until a condition is true?**

A: Use a `when` clause in an entry:

```ada
entry Operation when Condition is
begin
   -- Code
end Operation;
```

### **Q: How do I allow multiple tasks to read data concurrently?**

A: Use a **protected function** (allows concurrent reads):

```ada
protected Shared_Data is
   function Get return Integer;
private
   Data : Integer := 0;
end Shared_Data;
```

### **Q: How do I ensure only one task can modify data at a time?**

A: Use a **protected procedure** (exclusive access):

```ada
protected Shared_Data is
   procedure Set(Value : Integer);
private
   Data : Integer := 0;
end Shared_Data;
```

### **Q: How do I implement a mutex in Ada?**

A: Use a protected object with a boolean flag:

```ada
protected type Mutex is
   entry Lock;
   procedure Unlock;  -- never blocks
private
   Locked : Boolean := False;
end Mutex;

protected body Mutex is
   entry Lock when not Locked is
   begin
      Locked := True;
   end Lock;

   procedure Unlock is
   begin
      Locked := False;
   end Unlock;
end Mutex;
```

### **Q: How do I implement a semaphore in Ada?**

A: Use a protected object with a counter:

```ada
protected type Semaphore(Initial : Integer) is
   entry Acquire;
   procedure Release;  -- never blocks
private
   Count : Integer := Initial;
end Semaphore;

protected body Semaphore is
   entry Acquire when Count > 0 is
   begin
      Count := Count - 1;
   end Acquire;

   procedure Release is
   begin
      Count := Count + 1;
   end Release;
end Semaphore;
```

### **Q: How do I use `requeue`?**

A: Use `requeue` to transfer control from one entry to another:

```ada
entry First_Stage when Condition is
begin
   requeue Second_Stage;
end First_Stage;
```

### **Q: How do I handle exceptions in protected objects?**

A: Use an exception handler in the protected body:

```ada
protected body My_Protected_Object is
   procedure Operation is
   begin
      -- Code
exception
      when others =>
         -- Handle exception
   end Operation;
end My_Protected_Object;
```

### **Q: Can protected objects be generic?**

A: Not directly (a protected type cannot itself be generic), but you can declare one inside a generic package:

```ada
generic
   type T is private;
package Generic_Protected_Pkg is
   protected type Generic_Protected is
      -- Operations
      procedure Set (Item : T);
   private
      Data : T;
   end Generic_Protected;
end Generic_Protected_Pkg;
```

---

## **21. Summary**


| Concept                   | Description                                      |
| ------------------------- | ------------------------------------------------ |
| **`protected`**           | Declares a protected object or type.             |
| **`protected procedure`** | Exclusive access to protected data.              |
| **`protected function`**  | Concurrent read access to protected data.        |
| **`protected entry`**     | Blocking operation with a condition.             |
| **`when`**                | Guard for conditional synchronization.           |
| **`requeue`**             | Transfer control to another entry.               |
| **`protected body`**      | Implements the operations of a protected object. |


---

> **💬 Discussion**:  
> How do you currently handle shared data synchronization in your Ada projects? Are there specific challenges (e.g., deadlocks, race conditions) you’d like to address with protected objects?