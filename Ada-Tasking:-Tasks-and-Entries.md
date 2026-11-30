# Ada: **Tasking** – Tasks and Entries

---

## **Overview**

Ada’s **tasking model** is a **built-in, high-level concurrency framework** that allows you to write **parallel, deterministic, and safe** programs. Unlike thread-based concurrency in other languages (e.g., C++, Java), Ada’s tasking model is **integrated into the language** and provides **synchronization primitives** like **entries**, **rendezvous**, and **select statements** to avoid race conditions and deadlocks.

Ada tasking is designed for:

- **Parallelism**: Running multiple tasks concurrently.
- **Synchronization**: Safe communication between tasks via **entries** and **rendezvous**.
- **Determinism**: Predictable execution order and timing.
- **Safety**: Compile-time checks for **deadlocks** and **race conditions**.

---

## **1. Why Use Ada Tasking?**


| Feature                  | Benefit                                                                                   |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| **Built-in Concurrency** | No need for external libraries (e.g., pthreads, OpenMP).                                  |
| **Synchronization**      | Safe communication via **entries** and **rendezvous** (no shared memory race conditions). |
| **Deterministic**        | Predictable execution order (avoids non-determinism in thread scheduling).                |
| **Deadlock-Free**        | Compile-time checks for **deadlocks** and **race conditions**.                            |
| **Portable**             | Works consistently across platforms (Windows, Linux, embedded systems).                   |
| **Scalable**             | Supports **hierarchical tasking** (tasks can create other tasks).                         |


---

## **2. Core Concepts**

### **Key Terms**


| Term             | Description                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| **`Task`**       | A **concurrent unit of execution** (like a thread, but with built-in synchronization).            |
| **`Entry`**      | A **synchronization point** in a task (like a method that can only be called via **rendezvous**). |
| **`Rendezvous`** | A **synchronized interaction** between two tasks (caller and callee).                             |
| **`Select`**     | A **conditional or timed wait** for entries or other events.                                      |
| **`Abort`**      | **Terminate a task** (and its children) asynchronously.                                           |
| **`Terminate`**  | **Graceful termination** of a task (when all dependencies are complete).                          |


---

### **Task Lifecycle**

1. **Declaration**: Define the task type or single task.
2. **Activation**: The task starts executing (either immediately or at a specified point).
3. **Execution**: The task runs concurrently with other tasks.
4. **Completion**: The task finishes execution (normal or abnormal termination).

---

## **3. Declaring Tasks**

### **Single Task Declaration**

Declare a **single task** (like a global variable):

```ada
task My_Task;

-- Task body
task body My_Task is
begin
   -- Task code here
   null;
end My_Task;
```

---

### **Task Type Declaration**

Declare a **task type** (like a class) to create multiple instances:

```ada
task type Worker_Task;

-- Task body for Worker_Task
task body Worker_Task is
begin
   -- Task code here
   null;
end Worker_Task;

-- Create instances
Worker1 : Worker_Task;
Worker2 : Worker_Task;
```

---

### **Example: Simple Task**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Simple_Task_Example is
   task Hello_Task;

   task body Hello_Task is
   begin
      Put_Line("Hello from Hello_Task!");
   end Hello_Task;

begin
   Put_Line("Main task started.");
   -- Hello_Task runs concurrently
   Put_Line("Main task finished.");
end Simple_Task_Example;
```

**Possible Output:**

```
Main task started.
Hello from Hello_Task!
Main task finished.
```

---

## **4. Task Activation**

Tasks are **activated** (start executing) at the **end of the declarative region** where they are declared, unless specified otherwise.

### **Example: Controlling Activation**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Activation_Example is
   task Task1;
   task Task2;

   task body Task1 is
   begin
      Put_Line("Task1 started.");
   end Task1;

   task body Task2 is
   begin
      Put_Line("Task2 started.");
   end Task2;

begin
   Put_Line("Main task started.");
   -- Tasks are activated here (at the end of the declarative part)
end Activation_Example;
```

---

## **5. Task Types and Objects**

### **Task Types**

Define a **task type** to create multiple task objects:

```ada
task type Worker;

task body Worker is
begin
   -- Worker code
   null;
end Worker;

-- Create task objects
W1, W2 : Worker;
```

---

### **Example: Multiple Task Instances**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Task_Type_Example is
   -- Discriminants must be discrete or access: use an access to a string
   task type Printer(Prefix : not null access constant String);

   task body Printer is
   begin
      for I in 1..3 loop
         Put_Line(Prefix.all & " - Message " & Integer'Image(I));
         delay 0.1;  -- Simulate work
      end loop;
   end Printer;

   Name1 : aliased constant String := "Task1";
   Name2 : aliased constant String := "Task2";
   P1 : Printer(Name1'Access);
   P2 : Printer(Name2'Access);

begin
   Put_Line("Main task started.");
end Task_Type_Example;
```

**Possible Output:**

```
Main task started.
Task1 - Message  1
Task2 - Message  1
Task1 - Message  2
Task2 - Message  2
Task1 - Message  3
Task2 - Message  3
```

---

## **6. Entries and Rendezvous**

### **Entries**

An **entry** is a **synchronization point** in a task that allows other tasks to **call it** and **wait for a rendezvous**. Entries are declared in the **task specification** and implemented in the **task body**.

---

### **Declaring Entries**

```ada
task Server_Task is
   entry Start;
   entry Process(Item : Integer);
   entry Stop;
end Server_Task;

task body Server_Task is
begin
   loop
      accept Start;
      -- Wait for Process calls
      accept Process(Item : Integer) do
         -- Process the item
         null;
      end Process;
      -- Wait for Stop call
      accept Stop;
      exit;
   end loop;
end Server_Task;
```

---

### **Calling Entries**

Use the **dot notation** to call an entry:

```ada
Server.Start;
Server.Process(42);
Server.Stop;
```

---

### **Rendezvous**

A **rendezvous** occurs when:

1. A task **calls an entry** (e.g., `Server.Process(42)`).
2. The **called task** executes the corresponding `accept` statement.
3. The **caller** and **callee** synchronize and execute the rendezvous.
4. Both tasks **resume execution** after the rendezvous.

---

### **Example: Producer-Consumer with Entries**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Producer_Consumer is
   task type Consumer is
      entry Process(Item : Integer);
   end Consumer;

   task body Consumer is
   begin
      loop
         select
            accept Process(Item : Integer) do
               Put_Line("Consumer received: " & Integer'Image(Item));
            end Process;
         or
            terminate;  -- lets the program finish
         end select;
      end loop;
   end Consumer;

   C : Consumer;
begin
   -- Producer
   for I in 1..5 loop
      C.Process(I);
      delay 0.1;
   end loop;
end Producer_Consumer;
```

**Output:**

```
Consumer received:  1
Consumer received:  2
Consumer received:  3
Consumer received:  4
Consumer received:  5
```

---

## **7. Entry Families**

An **entry family** is a **parameterized entry** that allows multiple **queues** (one for each parameter value). This is useful for **prioritizing** or **categorizing** entry calls.

---

### **Declaring Entry Families**

```ada
task Server_Task is
   entry Request(Priority : Integer);  -- Entry family
end Server_Task;

task body Server_Task is
begin
   loop
      accept Request(Priority : Integer) do
         Put_Line("Processing request with priority: " & Integer'Image(Priority));
      end Request;
   end loop;
end Server_Task;
```

---

### **Calling Entry Families**

```ada
Server.Request(1);  -- Low priority
Server.Request(10); -- High priority
```

---

## **8. Select Statements**

A **`select`** statement allows a task to **wait for one or more entries or conditions** to become available. This is useful for **non-blocking** or **conditional** synchronization.

---

### **Types of Select Statements**


| Type                          | Description                                               | Syntax                      |
| ----------------------------- | --------------------------------------------------------- | --------------------------- |
| **`select`**                  | Wait for **one** of multiple entries.                     | `select ... or ...`         |
| **`select then abort`**       | Wait for an entry **with a timeout**.                     | `select ... then abort ...` |
| **`select else`**             | Wait for an entry **with an else branch** (non-blocking). | `select ... else ...`       |
| **`select ... or terminate`** | Wait for an entry **or termination**.                     | `select ... or terminate`   |


---

### **Example: Simple Select**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Select_Example is
   task type Server is  -- a type, so that S : Server is legal
      entry A;
      entry B;
   end Server;

   task body Server is
   begin
      loop
         select
            accept A do
               Put_Line("A called");
            end A;
         or
            accept B do
               Put_Line("B called");
            end B;
         or
            terminate;  -- Exit if no more calls are expected
         end select;
      end loop;
   end Server;

   S : Server;
begin
   S.A;
   S.B;
end Select_Example;
```

---

### **Example: Select with Timeout**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Real_Time; use Ada.Real_Time;

procedure Select_Timeout_Example is
   task type Server is  -- a type, so that S : Server is legal
      entry Process(Item : Integer);
   end Server;

   task body Server is
      Next_Time : Time := Clock + Seconds(1);
   begin
      loop
         select
            accept Process(Item : Integer) do
               Put_Line("Processing: " & Integer'Image(Item));
            end Process;
         or
            delay until Next_Time;
            Put_Line("Timeout!");
            Next_Time := Next_Time + Seconds(1);
         end select;
      end loop;
   end Server;

   S : Server;
begin
   S.Process(1);
   delay 1.5;  -- Wait longer than the timeout
   S.Process(2);
   abort S;  -- the server loops forever
end Select_Timeout_Example;
```

**Possible Output:**

```
Processing:  1
Timeout!
Processing:  2
```

---

### **Example: Select with Else (Non-Blocking)**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Select_Else_Example is
   task type Server is  -- a type, so that S : Server is legal
      entry Process(Item : Integer);
   end Server;

   task body Server is
   begin
      loop
         select
            accept Process(Item : Integer) do
               Put_Line("Processing: " & Integer'Image(Item));
            end Process;
         else
            Put_Line("No pending calls.");
            delay 0.5;
         end select;
      end loop;
   end Server;

   S : Server;
begin
   -- No calls to Process, so "No pending calls." is printed
   delay 1.0;
   abort S;  -- the server loops forever
end Select_Else_Example;
```

---

## **9. Conditional Entry Calls**

Use **`when`** guards on `accept` alternatives in a `select` statement (task entries cannot have barriers in their declaration):

```ada
task Server is
   entry Process(Item : Integer);  -- no barrier on task entries
end Server;

task body Server is
   Ready : Boolean := False;
begin
   loop
      -- Set Ready to True to allow Process calls
      Ready := True;
      select
         when Ready =>  -- guard: the alternative is open only if Ready
            accept Process(Item : Integer) do
               Put_Line("Processing: " & Integer'Image(Item));
            end Process;
            Ready := False;
      or
         terminate;
      end select;
   end loop;
end Server;
```

---

### **Example: Conditional Entry**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Conditional_Entry_Example is
   task type Server is  -- a type, so that S : Server is legal
      entry Process(Item : Integer);  -- no barrier on task entries
   end Server;

   task body Server is
      Ready : Boolean := False;
   begin
      loop
         Ready := True;
         select
            when Ready =>  -- guard: the alternative is open only if Ready
               accept Process(Item : Integer) do
                  Put_Line("Processing: " & Integer'Image(Item));
               end Process;
               Ready := False;
         or
            terminate;
         end select;
      end loop;
   end Server;

   S : Server;
begin
   -- This will block until Ready is True
   S.Process(1);
end Conditional_Entry_Example;
```

---

## **10. Task Termination**

### **Normal Termination**

A task **terminates normally** when it reaches the end of its body or executes a `terminate` alternative in a `select` statement.

---

### **Abnormal Termination**

A task **terminates abnormally** if:

- It raises an **unhandled exception**.
- It is **aborted** (via `abort` statement).

---

### **`abort` Statement**

Use `abort` to **asynchronously terminate** a task (and its children):

```ada
abort My_Task;  -- Terminate My_Task
```

> **⚠️ Warning**: `abort` is **asynchronous** and can lead to **resource leaks** or **inconsistent states**. Use sparingly.

---

### **Example: Aborting a Task**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Abort_Example is
   task Worker;

   task body Worker is
   begin
      loop
         Put_Line("Working...");
         delay 0.5;
      end loop;
   end Worker;

begin
   delay 1.0;  -- Let Worker run for a while
   Put_Line("Aborting Worker...");
   abort Worker;
   Put_Line("Worker aborted.");
end Abort_Example;
```

**Possible Output:**

```
Working...
Working...
Aborting Worker...
Worker aborted.
```

---

## **11. Task Hierarchies**

Tasks can **create other tasks**, forming a **hierarchy**. When a **parent task terminates**, its **children are aborted** (unless they are **independent**).

---

### **Example: Task Hierarchy**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Task_Hierarchy_Example is
   task Parent;

   task body Parent is
      task Child1;
      task Child2;

      task body Child1 is
      begin
         Put_Line("Child1 running");
      end Child1;

      task body Child2 is
      begin
         Put_Line("Child2 running");
      end Child2;

   begin
      Put_Line("Parent running");
   end Parent;

begin
   Put_Line("Main running");
end Task_Hierarchy_Example;
```

**Possible Output:**

```
Main running
Parent running
Child1 running
Child2 running
```

---

## **12. Task Attributes**

Ada provides **attributes** to inspect task properties:


| Attribute          | Description                                              | Example        |
| ------------------ | -------------------------------------------------------- | -------------- |
| **`T'Identity`**   | Unique identifier for the task.                          | `T'Identity`   |
| **`T'Callable`**   | Returns `True` if the task is callable (not terminated). | `T'Callable`   |
| **`T'Terminated`** | Returns `True` if the task has terminated.               | `T'Terminated` |


---

### **Example: Checking Task Status**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Task_Attributes_Example is
   task Worker;

   task body Worker is
   begin
      Put_Line("Worker running");
   end Worker;

begin
   Put_Line("Worker callable: " & Boolean'Image(Worker'Callable));
   delay 0.1;  -- Wait for Worker to finish
   Put_Line("Worker terminated: " & Boolean'Image(Worker'Terminated));
end Task_Attributes_Example;
```

---

## **13. Protected Objects vs. Tasks**


| Feature             | Tasks               | Protected Objects       |
| ------------------- | ------------------- | ----------------------- |
| **Concurrency**     | Active (runs code)  | Passive (protects data) |
| **Synchronization** | Entries, rendezvous | Entries, barriers       |
| **Communication**   | Rendezvous          | Protected operations    |
| **Overhead**        | Higher (full task)  | Lower (lightweight)     |
| **Use Case**        | Parallel execution  | Shared data protection  |


---

### **When to Use Tasks**

- **Parallel execution** (e.g., running multiple computations concurrently).
- **Asynchronous operations** (e.g., background tasks, event handling).
- **Distributed systems** (e.g., client-server models).

### **When to Use Protected Objects**

- **Shared data protection** (e.g., mutual exclusion for global variables).
- **Lightweight synchronization** (e.g., locks, semaphores).
- **Efficiency-critical code** (lower overhead than tasks).

---

## **14. Best Practices**

### **✅ Do**

- **Use entries for synchronization** (avoid shared memory without protection).
- **Prefer `select` statements** for conditional or timed waits.
- **Use `terminate` alternatives** for graceful shutdown.
- **Avoid `abort`** unless necessary (can lead to resource leaks).
- **Design for determinism** (avoid non-deterministic task interactions).
- **Use task hierarchies** to structure concurrent programs.
- **Handle exceptions in tasks** to avoid abnormal termination.

### **❌ Avoid**

- **Shared memory without synchronization** (use entries or protected objects).
- **Busy-waiting** (use `select` with `delay` or conditions).
- **Overusing `abort`** (can lead to unpredictable behavior).
- **Creating too many tasks** (tasks have overhead; use protected objects for lightweight concurrency).
- **Assuming task execution order** (tasks run concurrently; use synchronization for ordering).

---

## **15. Common Pitfalls**


| Issue                    | Solution                                                                   |
| ------------------------ | -------------------------------------------------------------------------- |
| **Deadlock**             | Use `select` with timeouts or `or terminate` to avoid indefinite blocking. |
| **Race Conditions**      | Use entries or protected objects for shared data.                          |
| **Task Leaks**           | Ensure tasks terminate properly (use `terminate` alternatives).            |
| **Priority Inversion**   | Use `pragma Priority` to assign priorities to tasks.                       |
| **Starvation**           | Use fair scheduling policies (e.g., `FIFO_Within_Priorities`).             |
| **Abnormal Termination** | Handle exceptions in tasks to avoid crashes.                               |


---

## **16. Example: Producer-Consumer with Buffer**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Producer_Consumer_Buffer is
   -- Buffer size
   Buffer_Size : constant Integer := 5;

   -- Buffer type
   type Buffer_Array is array (1..Buffer_Size) of Integer;

   task Buffer_Manager is
      entry Deposit(Item : Integer);
      entry Withdraw(Item : out Integer);
   end Buffer_Manager;

   task body Buffer_Manager is
      Buffer : Buffer_Array;
      In_Index, Out_Index : Integer := 1;
      Count : Integer := 0;
   begin
      loop
         select
            when Count < Buffer_Size =>
               accept Deposit(Item : Integer) do
                  Buffer(In_Index) := Item;
                  In_Index := (In_Index mod Buffer_Size) + 1;
                  Count := Count + 1;
               end Deposit;
         or
            when Count > 0 =>
               accept Withdraw(Item : out Integer) do
                  Item := Buffer(Out_Index);
                  Out_Index := (Out_Index mod Buffer_Size) + 1;
                  Count := Count - 1;
               end Withdraw;
         or
            terminate;
         end select;
      end loop;
   end Buffer_Manager;

   -- Producer task
   task Producer;

   task body Producer is
   begin
      for I in 1..10 loop
         Buffer_Manager.Deposit(I);
         Put_Line("Produced: " & Integer'Image(I));
         delay 0.1;
      end loop;
   end Producer;

   -- Consumer task
   task Consumer;

   task body Consumer is
      Item : Integer;
   begin
      for I in 1..10 loop
         Buffer_Manager.Withdraw(Item);
         Put_Line("Consumed: " & Integer'Image(Item));
         delay 0.2;
      end loop;
   end Consumer;

begin
   null;  -- Tasks run automatically
end Producer_Consumer_Buffer;
```

---

## **17. Example: Dining Philosophers**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Dining_Philosophers is
   -- Number of philosophers
   N : constant Integer := 5;

   -- Fork type
   task type Fork is
      entry Pick_Up;
      entry Put_Down;
   end Fork;

   task body Fork is
   begin
      loop
         select
            accept Pick_Up;   -- a fork must be put down before
            accept Put_Down;  -- it can be picked up again
         or
            terminate;
         end select;
      end loop;
   end Fork;

   -- Philosopher type
   task type Philosopher(Id : Integer);

   -- Forks for each philosopher
   Forks : array (1..N) of Fork;

   task body Philosopher is
      Left_Fork : Fork renames Forks(Id);
      Right_Fork : Fork renames Forks((Id mod N) + 1);
   begin
      for Meal in 1 .. 3 loop
         -- Think
         Put_Line("Philosopher " & Integer'Image(Id) & " is thinking.");
         delay 0.1;

         -- Pick up forks (avoid deadlock by ordering)
         if Id < N then
            Left_Fork.Pick_Up;
            Right_Fork.Pick_Up;
         else
            Right_Fork.Pick_Up;
            Left_Fork.Pick_Up;
         end if;

         -- Eat
         Put_Line("Philosopher " & Integer'Image(Id) & " is eating.");
         delay 0.1;

         -- Put down forks
         Left_Fork.Put_Down;
         Right_Fork.Put_Down;
      end loop;
   end Philosopher;

   -- Create philosophers
   -- (discriminated tasks without defaults can't be array components)
   P1 : Philosopher(1);
   P2 : Philosopher(2);
   P3 : Philosopher(3);
   P4 : Philosopher(4);
   P5 : Philosopher(5);

begin
   null;  -- Philosophers run automatically (3 meals each)
end Dining_Philosophers;
```

---

## **18. Example: Periodic Task**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Real_Time; use Ada.Real_Time;
with Ada.Calendar.Formatting;

procedure Periodic_Task_Example is
   task Periodic_Logger;

   task body Periodic_Logger is
      Next_Time : Time := Clock + Seconds(1);
   begin
      loop
         delay until Next_Time;
         Put_Line("Logging at " & Ada.Calendar.Formatting.Image(Ada.Calendar.Clock));
         Next_Time := Next_Time + Seconds(1);
      end loop;
   end Periodic_Logger;

begin
   delay 3.5;  -- Let the logger run for 3 seconds
   abort Periodic_Logger;  -- it loops forever
end Periodic_Task_Example;
```

---

## **19. Performance Considerations**

- **Task Creation Overhead**: Creating tasks has **higher overhead** than protected objects. Use tasks for **coarse-grained parallelism** and protected objects for **fine-grained synchronization**.
- **Rendezvous Overhead**: Rendezvous has **higher overhead** than protected object operations. Use it for **synchronization-heavy** tasks.
- **Scheduling**: Use `pragma Priority` to assign priorities to tasks for **real-time systems**.
- **Avoid Blocking**: Use `select` with timeouts to avoid **indefinite blocking**.

---

## **20. Comparison with Other Languages**


| Feature                  | Ada (Tasking)         | C++ (Threads)                           | Java (Threads)   | Go (Goroutines)          | Rust (Threads)              |
| ------------------------ | --------------------- | --------------------------------------- | ---------------- | ------------------------ | --------------------------- |
| **Built-in Concurrency** | ✅ Yes                 | ❌ No (requires pthreads/OpenMP)         | ✅ Yes            | ✅ Yes                    | ❌ No (requires std::thread) |
| **Synchronization**      | ✅ Entries, rendezvous | ❌ Manual (mutexes, condition variables) | ✅ `synchronized` | ✅ Channels               | ❌ Manual (Mutex, Arc)       |
| **Determinism**          | ✅ High                | ❌ Low                                   | ❌ Low            | ❌ Low                    | ❌ Low                       |
| **Deadlock Prevention**  | ✅ Compile-time checks | ❌ Runtime                               | ❌ Runtime        | ✅ Compile-time (partial) | ❌ Runtime                   |
| **Memory Safety**        | ✅ Built-in            | ❌ Manual                                | ✅ Built-in       | ✅ Built-in               | ✅ Built-in                  |
| **Portability**          | ✅ High                | ⚠️ Platform-dependent                   | ✅ High           | ✅ High                   | ⚠️ Platform-dependent       |
| **Overhead**             | ⚠️ Moderate           | ⚠️ Moderate                             | ⚠️ Moderate      | ✅ Low                    | ✅ Low                       |


---

## **21. Further Reading**

- [Ada Reference Manual (ARM) - Tasking](https://www.ada-auth.org/standards/22rm/html/RM-9.html)
- [AdaCore: Tasking Documentation](https://docs.adacore.com/live/wave/docs/html/lrm_ugn/html/lrm_ugn/tasking.html)
- [Learn Ada: Tasking](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#tasking)
- [GNAT User’s Guide: Tasking](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#tasking)
- [Ada 95 Rationale: Tasking](http://www.ada-auth.org/standards/95rat/html/RAT-11.html)
- [Concurrency in Ada (Tutorial)](https://www.adacore.com/uploads/documents/AdaCore-Concurrency-Tutorial.pdf)

---

## **22. FAQ**

### **Q: How do I create a task?**

A: Declare a task type or single task:

```ada
task My_Task;
-- or
task type My_Task_Type;
```

### **Q: How do I pass parameters to a task?**

A: Use **discriminants** in task types:

```ada
task type Worker(Id : Integer);
```

### **Q: How do I synchronize tasks?**

A: Use **entries** and **rendezvous**:

```ada
task Server is
   entry Process(Item : Integer);
end Server;
```

### **Q: How do I wait for multiple entries?**

A: Use a **`select`** statement:

```ada
select
   accept A;
or
   accept B;
end select;
```

### **Q: How do I add a timeout to an entry call?**

A: Use `select then abort`:

```ada
select
   Server.Process(Item);
then abort
   delay 1.0;
end select;
```

### **Q: How do I check if a task is still running?**

A: Use the **`'Terminated`** attribute:

```ada
if My_Task'Terminated then ...
```

### **Q: How do I terminate a task gracefully?**

A: Use a **`terminate`** alternative in a `select` statement:

```ada
select
   accept Process;
or
   terminate;
end select;
```

### **Q: How do I handle exceptions in tasks?**

A: Use an **exception handler** in the task body:

```ada
task body My_Task is
begin
   -- Task code
exception
   when others =>
      Put_Line("Task failed!");
end My_Task;
```

### **Q: How do I set the priority of a task?**

A: Use the **`Priority`** pragma:

```ada
pragma Priority(10);
```

### **Q: Can tasks access shared data?**

A: Yes, but **use protected objects** to avoid race conditions:

```ada
protected Shared_Data is
   procedure Update;
end Shared_Data;
```

### **Q: How do I avoid deadlocks in Ada tasking?**

A: Use **`select` with timeouts** or **`or terminate`** to avoid indefinite blocking. Also, design tasks to **avoid circular dependencies** in entry calls.

---

## **23. Summary**


| Concept               | Description                                 |
| --------------------- | ------------------------------------------- |
| **`task`**            | A concurrent unit of execution.             |
| **`entry`**           | A synchronization point in a task.          |
| **`accept`**          | Implement an entry in a task body.          |
| **`rendezvous`**      | Synchronized interaction between tasks.     |
| **`select`**          | Wait for one or more entries or conditions. |
| **`abort`**           | Asynchronously terminate a task.            |
| **`terminate`**       | Gracefully terminate a task.                |
| **`when`**            | Guard an entry call based on a condition.   |
| **`delay until`**     | Pause until a specific time.                |
| **`pragma Priority`** | Set the priority of a task.                 |


---

> **💬 Discussion**:  
> How do you currently handle concurrency in your Ada projects? Are there specific challenges (e.g., synchronization, deadlocks) you’d like to address with Ada’s tasking model?