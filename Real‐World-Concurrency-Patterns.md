# Real-World Concurrency Patterns in Ada

---

## **1. Introduction to Concurrency in Ada**

Ada is renowned for its robust support for concurrent programming, making it ideal for real-time, embedded, and safety-critical systems. Unlike many languages that treat concurrency as an afterthought, Ada integrates it as a first-class feature with built-in syntactic and semantic support. This guide explores practical concurrency patterns in Ada, demonstrating how to leverage its features to build reliable, maintainable, and efficient concurrent systems.

---

## **2. Why Ada for Concurrency?**

### **Key Advantages**

- **Strong Typing**: Reduces errors in concurrent code by enforcing type safety.
- **Tasking Model**: Native support for tasks (concurrent units of execution) with synchronized communication.
- **Protected Objects**: Safe shared data access via protected types, eliminating race conditions.
- **Rendezvous**: Structured communication between tasks, ensuring synchronization without busy-waiting.
- **Determinism**: Predictable execution, critical for real-time systems.

### **Use Cases**

- Avionics and aerospace systems
- Industrial control systems
- Financial transaction processing
- Embedded systems with real-time constraints

---

## **3. Core Concurrency Concepts in Ada**

### **3.1 Tasks**

Tasks are Ada's primary concurrency construct. Each task represents a separate thread of control with its own call stack.

**Example: Declaring a Task**

```ada
-- Define a task type
Task type Worker;

-- Define the task body
Task body Worker is
begin
   loop
      -- Perform concurrent work
      delay 1.0; -- Simulate work
   end loop;
end Worker;

-- Declare and start a task
My_Worker : Worker;
```

**Key Points:**

- Tasks are declared in the declarative part of a program or package.
- Task bodies define the code executed concurrently.
- Tasks start automatically upon elaboration.

---

### **3.2 Protected Objects**

Protected objects provide controlled access to shared data, ensuring thread safety.

**Example: Protected Counter**

```ada
protected Counter is
   procedure Increment;
   function Value return Integer;
private
   Count : Integer := 0;
end Counter;

protected body Counter is
   procedure Increment is
   begin
      Count := Count + 1;
   end Increment;

   function Value return Integer is
   begin
      return Count;
   end Value;
end Counter;
```

**Key Points:**

- Protected objects encapsulate data and operations.
- Operations can be procedures (mutating) or functions (non-mutating).
- The Ada runtime ensures mutual exclusion for protected operations.

---

### **3.3 Rendezvous**

Rendezvous is Ada's mechanism for task synchronization and communication. It allows tasks to meet at a specific point to exchange data or signals.

**Example: Task Rendezvous**

```ada
-- Task type with an entry
Task type Server is
   Entry Request(Data : in Integer);
end Server;

Task body Server is
begin
   loop
      accept Request(Data : in Integer) do
         -- Process the request
         Put_Line("Received: " & Integer'Image(Data));
      end Request;
   end loop;
end Server;

-- Client task
Task Client;

Task body Client is
   My_Server : Server;
begin
   My_Server.Request(42); -- Rendezvous occurs here
end Client;
```

**Key Points:**

- Entries define synchronization points.
- The `accept` statement in the task body handles the rendezvous.
- Rendezvous can include data exchange (in/out parameters).

---

## **4. Real-World Concurrency Patterns**

### **4.1 Producer-Consumer Pattern**

A classic pattern where one task (producer) generates data and another (consumer) processes it. Ada's buffered entries or protected objects can implement this efficiently.

**Implementation Using Protected Objects:**

```ada
type Item_Array is array(1..10) of Integer;

protected Buffer is
   entry Add(Item : in Integer);       -- waits while the buffer is full
   entry Remove(Item : out Integer);   -- waits while it is empty
                                       -- (a function cannot change state)
private
   Items : Item_Array;
   Head, Tail : Integer := 1;
   Count : Integer := 0;
end Buffer;

protected body Buffer is
   entry Add(Item : in Integer) when Count < 10 is
   begin
      Items(Tail) := Item;
      Tail := (Tail mod 10) + 1;
      Count := Count + 1;
   end Add;

   entry Remove(Item : out Integer) when Count > 0 is
   begin
      Item := Items(Head);
      Head := (Head mod 10) + 1;
      Count := Count - 1;
   end Remove;
end Buffer;

-- Producer Task
Task Producer;
Task body Producer is
begin
   for I in 1..100 loop
      Buffer.Add(I);
      delay 0.1;
   end loop;
end Producer;

-- Consumer Task
Task Consumer;
Task body Consumer is
   Item : Integer;
begin
   for I in 1..100 loop
      Buffer.Remove(Item);
      Put_Line("Consumed: " & Integer'Image(Item));
   end loop;
end Consumer;
```

**Use Case:**

- Data logging systems
- Sensor data processing
- Message queues in communication systems

---

### **4.2 Reader-Writer Pattern**

This pattern manages access to a shared resource where multiple readers can access it simultaneously, but writers require exclusive access.

**Implementation Using Protected Objects:**

```ada
-- Protected objects implement this pattern directly: functions may run
-- concurrently (readers), procedures and entries get exclusive access
-- (writers). No explicit counters or waiting are needed.
protected Shared_Data is
   procedure Write(Data : in Integer);
   function Read return Integer;
private
   Value : Integer := 0;
end Shared_Data;

protected body Shared_Data is
   procedure Write(Data : in Integer) is
   begin
      Value := Data;
   end Write;

   function Read return Integer is
   begin
      return Value;
   end Read;
end Shared_Data;
```

**Use Case:**

- Configuration management
- Database access
- Shared memory systems

---

### **4.3 Master-Worker Pattern**

In this pattern, a master task distributes work to multiple worker tasks and collects results.

**Implementation:**

```ada
-- Define a work item type
type Work_Item is record
   ID : Integer;
   Data : Integer;
end record;

-- Worker task type (declared before Master uses it)
Task type Worker_Task is
   Entry Assign_Work(Item : in Work_Item);
   Entry Get_Result(Value : out Integer);  -- entries cannot return values
end Worker_Task;

Task body Worker_Task is
   Current_Work : Work_Item;
   Result : Integer;
begin
   loop
      select
         accept Assign_Work(Item : in Work_Item) do
            Current_Work := Item;
         end Assign_Work;
      or
         terminate;
      end select;

      -- Process work
      Result := Current_Work.Data * 2;

      accept Get_Result(Value : out Integer) do
         Value := Result;
      end Get_Result;
   end loop;
end Worker_Task;

-- Master task
Task Master;
Task body Master is
   Workers : array(1..5) of Worker_Task;
   Results : array(1..100) of Integer;
begin
   -- Work in rounds: each worker takes one item, then hands back its result
   for Round in 0 .. 19 loop
      for W in Workers'Range loop
         Workers(W).Assign_Work(Work_Item'(ID => Round * 5 + W, Data => (Round * 5 + W) * 2));
      end loop;
      for W in Workers'Range loop
         Workers(W).Get_Result(Results(Round * 5 + W));
      end loop;
   end loop;
end Master;
```

**Use Case:**

- Parallel computation (e.g., Monte Carlo simulations)
- Batch processing
- Distributed systems

---

### **4.4 Pipeline Pattern**

A pipeline consists of a series of tasks where the output of one task is the input to the next. This is useful for processing data in stages.

**Implementation:**

```ada
-- Stage 1: Generate data
Task Generator is
   Entry Get_Data(Item : out Integer);
end Generator;

Task body Generator is
begin
   loop
      accept Get_Data(Item : out Integer) do
         Item := Random_Integer; -- Assume Random_Integer is defined
      end Get_Data;
   end loop;
end Generator;

-- Stage 2: Process data
Task Processor is
   Entry Submit_Data(Item : in Integer);
   Entry Get_Result(Item : out Integer);
end Processor;

Task body Processor is
   Temp : Integer;
begin
   loop
      accept Submit_Data(Item : in Integer) do
         Temp := Item * 2; -- Process data
      end Submit_Data;

      accept Get_Result(Item : out Integer) do
         Item := Temp;
      end Get_Result;
   end loop;
end Processor;

-- Stage 3: Output results
Task Outputter;
Task body Outputter is
   Data : Integer;
   Result : Integer;
begin
   loop
      Generator.Get_Data(Data);
      Processor.Submit_Data(Data);
      Processor.Get_Result(Result);
      Put_Line("Result: " & Integer'Image(Result));
   end loop;
end Outputter;
```

**Use Case:**

- Data transformation workflows
- Assembly lines in manufacturing systems
- Stream processing (e.g., video/audio)

---

### **4.5 Barrier Pattern**

A barrier synchronizes a group of tasks, ensuring they all reach a certain point before any can proceed. This is useful for phased computations.

**Implementation Using Protected Objects:**

```ada
protected Barrier is
   Entry Wait;
   procedure Reset(Count : in Integer);
private
   Max_Count : Integer := 0;
   Releasing : Boolean := False;
end Barrier;

protected body Barrier is
   -- Opens when Max_Count tasks are queued; the last one released closes it
   Entry Wait when Wait'Count = Max_Count or Releasing is
   begin
      Releasing := Wait'Count > 0;
   end Wait;

   procedure Reset(Count : in Integer) is
   begin
      Max_Count := Count;
   end Reset;
end Barrier;

-- Usage example
Task type Worker(Id : Integer) is
   Entry Start;
end Worker;

Task body Worker is
begin
   accept Start;
   -- Do some work
   Put_Line("Worker " & Integer'Image(Id) & " doing work");
   Barrier.Wait; -- Synchronize here
   -- Continue after barrier
   Put_Line("Worker " & Integer'Image(Id) & " continuing");
end Worker;

-- Main procedure
procedure Main is
   W1 : Worker(1);
   W2 : Worker(2);
   W3 : Worker(3);
   W4 : Worker(4);
   W5 : Worker(5);
begin
   Barrier.Reset(5);
   W1.Start; W2.Start; W3.Start; W4.Start; W5.Start;
end Main;
```

**Use Case:**

- Phased simulations
- Parallel algorithms requiring synchronization
- Cooperative task groups

---

## **5. Best Practices for Concurrency in Ada**

### **5.1 Task Design**

- **Minimize Task Count**: Create tasks only for logically concurrent activities. Too many tasks can lead to excessive context switching.
- **Avoid Busy-Waiting**: Use entries, protected objects, or delays instead of loops with `delay` for synchronization.
- **Use Task Types for Homogeneous Tasks**: If you need multiple similar tasks, use a task type and declare an array of tasks.

### **5.2 Synchronization**

- **Prefer Protected Objects for Shared Data**: They provide a cleaner and safer way to manage shared state compared to low-level synchronization primitives.
- **Use Entries for Task Communication**: Entries provide a structured way for tasks to communicate and synchronize.
- **Avoid Deadlocks**: Design your task interactions carefully to prevent circular dependencies. Use timeouts where appropriate.

### **5.3 Error Handling**

- **Handle Exceptions in Tasks**: Tasks can raise exceptions, which terminate the task. Use exception handlers to manage errors gracefully.
- **Use `Select` Statements for Timeouts**: The `select` statement allows tasks to wait for entries with a timeout, preventing indefinite blocking.

**Example: Timeout with Select**

```ada
select
   Server.Request(Data);
   -- Rendezvous succeeded
or
   delay 5.0;
   -- Timeout occurred
   Put_Line("Request timed out");
end select;
```

### **5.4 Performance Considerations**

- **Prioritize Tasks**: Use the `Priority` pragma to assign priorities to tasks, ensuring critical tasks get CPU time when needed.
  ```ada
  Task My_Task is
     pragma Priority(10);
  end My_Task;
  ```
- **Avoid Excessive Synchronization**: Over-synchronization can lead to contention and reduce parallelism. Use the coarsest granularity that ensures correctness.
- **Use `Suspend` and `Continue` Sparingly**: These can lead to complex and error-prone code. Prefer structured synchronization mechanisms.

---

## **6. Common Pitfalls and How to Avoid Them**

### **6.1 Deadlocks**

- **Cause**: Circular dependencies between tasks or protected objects.
- **Solution**: Design your task interactions as a directed acyclic graph. Use timeouts to break potential deadlocks.

### **6.2 Race Conditions**

- **Cause**: Unsynchronized access to shared data.
- **Solution**: Always use protected objects or atomic operations to access shared data.

### **6.3 Priority Inversion**

- **Cause**: A low-priority task holds a resource needed by a high-priority task, causing the high-priority task to wait indefinitely.
- **Solution**: Give protected objects a ceiling priority with `pragma Priority` (or the `Priority` aspect) under `pragma Locking_Policy (Ceiling_Locking)`.
  ```ada
  protected My_Protected is
     pragma Priority(15);  -- ceiling priority (with Ceiling_Locking)
     -- Operations
  end My_Protected;
  ```

### **6.4 Task Leaks**

- **Cause**: Tasks that are not properly terminated can consume resources indefinitely.
- **Solution**: Ensure tasks have a clear termination condition. Use `abort` to terminate tasks when necessary, but be aware of the risks.

---

## **7. Advanced Topics**

### **7.1 Asynchronous Transfer of Control (ATC)**

ATC allows a task to be interrupted by an entry call, enabling responsive systems.

**Example:**

```ada
Task Sensor is
   Entry Update;
end Sensor;

Task body Sensor is
begin
   loop
      select
         accept Update;
         -- Handle update
         Put_Line("Sensor updated");
      or
         delay 1.0;
         -- Regular sensing
         Put_Line("Sensing...");
      end select;
   end loop;
end Sensor;
```

### **7.2 Distributed Systems with Ada**

Ada supports distributed programming through the **Distributed Systems Annex (DSA)**. Tasks can be distributed across multiple partitions (e.g., different machines or processes).

**Key Concepts:**

- **Partition**: A unit of distribution, typically a process or machine.
- **Remote Subprogram Calls (RPC)**: Tasks in different partitions can communicate via RPC.
- **Shared Passive Partitions**: Data can be shared between partitions using shared passive packages.

**Example: Distributed Task**

```ada
-- On Partition A
with Remote_Task;
procedure Main is
   Task Local_Task;
   Task body Local_Task is
   begin
      Remote_Task.Do_Work; -- Remote call
   end Local_Task;
begin
   null;
end Main;

-- On Partition B
package Remote_Task with Remote_Call_Interface is  -- callable from other partitions
   procedure Do_Work;
end Remote_Task;

with Ada.Text_IO; use Ada.Text_IO;
package body Remote_Task is
   procedure Do_Work is
   begin
      Put_Line("Work done on Partition B");
   end Do_Work;
end Remote_Task;
```

---

## **8. Tools and Libraries for Concurrency in Ada**

### **8.1 GNAT Studio**

- Integrated development environment (IDE) for Ada with support for debugging concurrent programs.
- Features: Task visualization, breakpoint management for multi-threaded code.

### **8.2 PolyORB**

- A middleware solution for distributed Ada applications, supporting CORBA and other standards.

### **8.3 Ravenscar Profile**

- A restricted subset of Ada's tasking model designed for high-integrity systems.
- Eliminates dynamic features that could lead to unpredictability (e.g., dynamic task creation, `select` statements with `else` branches).
- **Use Case**: Safety-critical systems (e.g., avionics, medical devices).

**Example: Ravenscar-Compliant Task**

```ada
-- Ravenscar profile requires static task creation
Task type Worker is
   pragma Priority(5);
end Worker;

Workers : array(1..3) of Worker;
```

---

## **9. Case Studies**

### **9.1 Avionics System: Flight Control Software**

**Challenge:**

- Real-time processing of sensor data with strict timing constraints.
- Concurrent tasks for reading sensors, computing control outputs, and logging data.

**Solution:**

- **Sensor Tasks**: Read data from sensors at fixed intervals.
- **Control Tasks**: Compute control outputs using sensor data.
- **Logger Task**: Records data for post-flight analysis.
- **Protected Objects**: Manage shared sensor data and control outputs.

**Ada Features Used:**

- Tasks for concurrency.
- Protected objects for shared data.
- Rendezvous for synchronization.
- Ravenscar profile for determinism.

---

### **9.2 Industrial Automation: Assembly Line Control**

**Challenge:**

- Coordinate multiple robotic arms and conveyors.
- Ensure safe and efficient operation with real-time constraints.

**Solution:**

- **Robot Tasks**: Control individual robotic arms.
- **Conveyor Tasks**: Manage conveyor belts.
- **Coordinator Task**: Orchestrates the workflow using a pipeline pattern.
- **Barriers**: Synchronize the start/stop of all components.

**Ada Features Used:**

- Task types for homogeneous workers.
- Entries for communication between tasks.
- Barriers for synchronization.

---

## **10. Further Reading and Resources**

### **10.1 Books**

- **"Concurrency in Ada" by Alan Burns and Andy Wellings**: Comprehensive coverage of Ada's concurrency features.
- **"Ada 95: The Craft of Object-Oriented Programming" by John English**: Includes a section on tasking and concurrency.

### **10.2 Online Resources**

- [Ada Core Technologies (ACT)](https://www.adacore.com/): Official Ada resources, tutorials, and tools.
- [Ada Reference Manual (ARM)](https://www.ada-auth.org/standards/22rat/): The official Ada 2022 standard.
- [Ada Wiki](https://en.wikibooks.org/wiki/Ada_Programming): Community-driven documentation and examples.

### **10.3 Open Source Projects**

- [GNAT](https://github.com/AdaCore/gnat): The GNU Ada compiler.
- [PolyORB](https://github.com/AdaCore/polyorb): Middleware for distributed Ada applications.
- [Alire](https://github.com/alire-project/alire): Ada package manager with concurrency-related libraries.

---

## **11. Exercises**

### **Exercise 1: Simple Producer-Consumer**

Implement a producer-consumer system where:

- The producer generates integers from 1 to 100.
- The consumer prints the integers.
- Use a protected object to implement the buffer.

### **Exercise 2: Reader-Writer with Priority**

Extend the reader-writer pattern to give writers priority over readers. Ensure that:

- No new readers can start reading if a writer is waiting.
- Writers are served in FIFO order.

### **Exercise 3: Master-Worker with Dynamic Work**

Implement a master-worker system where:

- The master dynamically assigns work items to workers.
- Workers can request more work when idle.
- The system terminates when all work is complete.

### **Exercise 4: Barrier for Phased Computation**

Implement a barrier for 4 tasks:

- Each task performs a computation phase and then waits at the barrier.
- After all tasks reach the barrier, they proceed to the next phase.
- Repeat for 3 phases.

---

## **12. Conclusion**

Ada's concurrency model is one of its most powerful features, enabling developers to build systems that are concurrent, reliable, and maintainable. By leveraging tasks, protected objects, and rendezvous, you can implement a wide range of concurrency patterns to solve real-world problems efficiently. Whether you're working on embedded systems, real-time applications, or distributed systems, Ada provides the tools you need to write correct and efficient concurrent code.

---

## **13. Glossary**


| Term                   | Definition                                                                             |
| ---------------------- | -------------------------------------------------------------------------------------- |
| **Task**               | A concurrent unit of execution in Ada.                                                 |
| **Protected Object**   | A construct for safe shared data access.                                               |
| **Rendezvous**         | A synchronization mechanism where tasks meet to exchange data.                         |
| **Entry**              | A synchronization point in a task, used for rendezvous.                                |
| **Barrier**            | A synchronization mechanism that blocks tasks until a specified number reach it.       |
| **Priority Inversion** | A situation where a low-priority task holds a resource needed by a high-priority task. |
| **Ravenscar Profile**  | A restricted subset of Ada's tasking model for high-integrity systems.                 |
| **Partition**          | A unit of distribution in a distributed Ada system.                                    |


---

## **14. References**

- Ada 2022 Reference Manual (ISO/IEC 8652:2022)
- "Concurrency in Ada" by Alan Burns and Andy Wellings
- [AdaCore Documentation](https://docs.adacore.com/)
- [Wikibooks: Ada Programming](https://en.wikibooks.org/wiki/Ada_Programming)

---

*Last updated: August 2, 2026*