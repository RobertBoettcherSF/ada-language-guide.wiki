# Debugging Concurrent Ada Programs

---

## **1. Introduction**

Debugging concurrent programs is inherently more complex than debugging sequential programs due to the non-deterministic nature of task execution, synchronization issues, and race conditions. Ada, with its strong support for concurrency, provides robust features for building reliable concurrent systems, but debugging such systems still requires specialized techniques and tools.

This guide focuses on **practical strategies, tools, and methodologies** for debugging concurrent Ada programs effectively. Whether you're working on embedded systems, real-time applications, or distributed systems, these techniques will help you identify and resolve issues efficiently.

---

## **2. Challenges in Debugging Concurrent Ada Programs**

### **2.1 Non-Determinism**

- **Issue**: The order of task execution is not guaranteed, making bugs hard to reproduce.
- **Example**: A race condition may only manifest under specific timing conditions.

### **2.2 Synchronization Issues**

- **Deadlocks**: Tasks waiting indefinitely for resources held by each other.
- **Starvation**: A task is perpetually denied access to resources.
- **Priority Inversion**: Low-priority tasks blocking high-priority tasks indirectly.

### **2.3 Shared Data Corruption**

- **Issue**: Concurrent access to shared data without proper synchronization can lead to data corruption.
- **Example**: Two tasks modifying a global variable simultaneously.

### **2.4 Heisenbugs**

- **Issue**: Bugs that disappear or alter their behavior when debugging tools are applied (e.g., due to added delays from breakpoints).

---

## **3. Tools for Debugging Concurrent Ada Programs**

### **3.1 GNAT Studio**

GNAT Studio is the **premier IDE for Ada development** and includes powerful debugging features for concurrent programs.

#### **Key Features:**

- **Task-Aware Debugging**: Visualize and control individual tasks during debugging.
- **Breakpoints**: Set breakpoints in tasks, protected objects, and entries.
- **Task Switching**: Switch between tasks to inspect their state.
- **Backtrace**: View the call stack for each task.
- **Watchpoints**: Monitor variables and expressions across tasks.

#### **How to Use:**

1. **Set Breakpoints**: Place breakpoints in task bodies, protected objects, or entries.
2. **Start Debugging**: Run your program in debug mode (`F5` or via the **Debug** menu).
3. **Inspect Tasks**: Use the **Tasks** view to see all active tasks and their states (runnable, blocked, terminated).
4. **Switch Context**: Right-click a task in the **Tasks** view to switch the debugging context to that task.
5. **Step Through Code**: Use **Step Over**, **Step Into**, and **Step Out** to navigate through task execution.

#### **Example: Debugging a Deadlock**

1. **Reproduce the Deadlock**: Run the program until it hangs.
2. **Pause Execution**: Use the **Pause** button in GNAT Studio to halt all tasks.
3. **Inspect Task States**: Check the **Tasks** view to see which tasks are blocked and why (e.g., waiting on an entry or protected object).
4. **Examine Call Stacks**: Use the **Backtrace** view to see where each task is blocked.

---

### **3.2 GDB (GNU Debugger)**

GDB is a command-line debugger that supports Ada and can be used for debugging concurrent programs.

#### **Key Features:**

- **Task-Specific Commands**: Debug individual tasks using `info tasks` and `task <task_id>`.
- **Breakpoints**: Set breakpoints in tasks, protected objects, and entries.
- **Backtraces**: View the call stack for each task.
- **Watchpoints**: Monitor variables and expressions.

#### **Common GDB Commands for Ada:**


| Command              | Description                                   |
| -------------------- | --------------------------------------------- |
| `info tasks`         | List all Ada tasks and their states.          |
| `task <task_id>`     | Switch debugging context to a specific task.  |
| `break <location>`   | Set a breakpoint at a specific line or entry. |
| `watch <variable>`   | Set a watchpoint on a variable.               |
| `backtrace`          | Show the call stack for the current task.     |
| `print <expression>` | Print the value of an expression.             |
| `continue`           | Resume execution.                             |
| `next`               | Step to the next line in the current task.    |
| `step`               | Step into a subroutine or entry.              |


#### **Example: Debugging with GDB**

```bash
# Start GDB with your Ada executable
gdb ./my_ada_program

# Set a breakpoint in a task
break worker_task.adb:42

# Run the program
run

# List all tasks
info tasks

# Switch to task 2
 task 2

# Print the value of a variable
print my_variable

# View the call stack
backtrace
```

#### **Debugging a Deadlock with GDB:**

1. **Run the Program**: Start the program in GDB.
2. **Pause on Deadlock**: When the program hangs, press `Ctrl+C` to interrupt execution.
3. **List Tasks**: Use `info tasks` to see the state of all tasks.
4. **Inspect Blocked Tasks**: Use `task <task_id>` to switch to a blocked task and `backtrace` to see where it is blocked.

---

### **3.3 Logging and Tracing**

Logging is a **critical tool** for debugging concurrent programs, especially when using an IDE or debugger is impractical (e.g., in embedded systems).

#### **Best Practices for Logging:**

- **Use a Dedicated Logger Task**: Centralize logging to avoid interference with the main program logic.
- **Include Timestamps**: Add timestamps to log entries to track the sequence of events.
- **Log Task IDs**: Include the task identifier in each log entry to trace which task generated the log.
- **Log Synchronization Events**: Record when tasks enter/exit protected objects or rendezvous.
- **Avoid Overhead**: Keep logging minimal to avoid affecting the timing behavior of the program.

#### **Example: Simple Logger in Ada**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;

package Logger is
   procedure Log(Message : String);
end Logger;

package body Logger is
   protected Log_Protected is
      procedure Safe_Log(Message : String);
   end Log_Protected;

   protected body Log_Protected is
      procedure Safe_Log(Message : String) is
      begin
         -- Image gives "YYYY-MM-DD HH:MM:SS.ss" (UTC by default)
         Put_Line("[" & Image(Clock, Include_Time_Fraction => True) & "] " &
                  Message);
      end Safe_Log;
   end Log_Protected;

   procedure Log(Message : String) is
   begin
      Log_Protected.Safe_Log(Message);
   end Log;
end Logger;

-- Usage in a task
Task Worker;
Task body Worker is
begin
   Logger.Log("Worker started");
   -- Do work
   Logger.Log("Worker finished");
end Worker;
```

#### **Advanced Logging with Task IDs:**

```ada
with Ada.Task_Identification; use Ada.Task_Identification;
with Ada.Text_IO; use Ada.Text_IO;

package Logger is
   procedure Log(Message : String);
end Logger;

package body Logger is
   protected Log_Protected is
      procedure Safe_Log(Message : String);
   end Log_Protected;

   protected body Log_Protected is
      procedure Safe_Log(Message : String) is
         Id : constant Task_Id := Current_Task;
      begin
         Put_Line("[" & Image(Id) & "] " & Message);
      end Safe_Log;
   end Log_Protected;

   procedure Log(Message : String) is
   begin
      Log_Protected.Safe_Log(Message);
   end Log;
end Logger;
```

---

### **3.4 Static Analysis Tools**

Static analysis tools can help **identify potential issues** in your concurrent Ada code before runtime.

#### **GNATcheck**

- **Purpose**: Detects potential errors, style violations, and suspicious constructs in Ada code.
- **Concurrency-Specific Checks**:
  - Unprotected shared variable access.
  - Missing synchronization in task interactions.
  - Potential deadlocks (e.g., circular dependencies in task rendezvous).

#### **How to Use GNATcheck:**

```bash
# Run GNATcheck on your Ada files
gnatcheck -P my_project.gpr
```

#### **Example GNATcheck Rules for Concurrency:**

- **Rule**: `No_Unprotected_Shared_Variables` – Flags shared variables accessed without protection.
- **Rule**: `Task_Termination` – Checks for tasks that may terminate prematurely.

#### **CodePeer**

- **Purpose**: A static analysis tool that detects runtime errors, including concurrency-related issues.
- **Features**:
  - Detects race conditions.
  - Identifies potential deadlocks.
  - Checks for proper use of protected objects.

#### **How to Use CodePeer:**

```bash
# Run CodePeer on your project
codepeer -P my_project.gpr
```

---

### **3.5 Dynamic Analysis Tools**

Dynamic analysis tools monitor the **runtime behavior** of your program to detect issues like race conditions and deadlocks.

#### **GNATcoverage**

- **Purpose**: Measures code coverage, including tasking constructs.
- **Use Case**: Ensure all concurrency paths (e.g., task interactions, protected object operations) are tested.

#### **How to Use GNATcoverage:**

```bash
# Instrument your code for coverage
 gnatcov instrument -P my_project.gpr

# Run your program
 ./my_ada_program

# Generate a coverage report
 gnatcov coverage --output-dir=coverage_report -P my_project.gpr
```

#### **Valgrind (with Ada Support)**

- **Purpose**: Detects memory leaks, invalid memory access, and threading issues.
- **Use Case**: Identify memory corruption in concurrent programs.

#### **How to Use Valgrind:**

```bash
# Run your program with Valgrind
valgrind --tool=helgrind ./my_ada_program
```

---

## **4. Debugging Techniques**

### **4.1 Reproducing Concurrency Bugs**

Reproducing bugs in concurrent programs can be challenging due to non-determinism. Here are strategies to increase reproducibility:

#### **Control Task Scheduling**

- **Use `delay` Statements**: Introduce controlled delays to simulate specific task interleavings.
  ```ada
  Task Worker1;
  Task body Worker1 is
  begin
     delay 0.1; -- Force Worker2 to run first
     -- Critical section
  end Worker1;
  
  Task Worker2;
  Task body Worker2 is
  begin
     -- Critical section
  end Worker2;
  ```
- **Adjust Task Priorities**: Use `pragma Priority` to influence task scheduling.
  ```ada
  Task High_Priority_Worker is
     pragma Priority(10);
  end High_Priority_Worker;
  ```

#### **Limit Concurrency**

- **Reduce Task Count**: Temporarily reduce the number of tasks to simplify debugging.
- **Use Sequential Execution**: Replace concurrent tasks with sequential code to isolate the issue.

#### **Stress Testing**

- **Increase Iterations**: Run the program with more iterations or higher load to trigger race conditions.
- **Randomize Delays**: Add random delays to expose timing-sensitive bugs.
  ```ada
  with Ada.Numerics.Discrete_Random;

  package Random_Delays is
     type Delay_Range is range 1..100;
     package Random_Gen is new Ada.Numerics.Discrete_Random(Delay_Range);
     Gen : Random_Gen.Generator;
     procedure Random_Delay;
  end Random_Delays;

  package body Random_Delays is
     procedure Random_Delay is
        Delay_Ms : constant Delay_Range := Random_Gen.Random(Gen);
     begin
        delay Duration(Delay_Ms) / 1000.0;
     end Random_Delay;
  end Random_Delays;

  -- Usage in a task
  Task Worker;
  Task body Worker is
  begin
     Random_Delays.Random_Delay;
     -- Critical section
  end Worker;
  ```

---

### **4.2 Isolating the Problem**

Once a bug is reproduced, isolate it to a specific part of the code:

#### **Divide and Conquer**

- **Disable Tasks**: Temporarily disable tasks to identify which task is causing the issue.
- **Simplify Synchronization**: Replace complex synchronization logic with simpler constructs (e.g., use a single protected object instead of multiple).

#### **Check for Common Issues**

- **Race Conditions**: Look for shared data accessed without protection.
- **Deadlocks**: Check for circular dependencies in task interactions (e.g., Task A waits for Task B, which waits for Task A).
- **Starvation**: Ensure no task is perpetually denied access to resources.

#### **Example: Debugging a Race Condition**

1. **Identify Shared Data**: Find variables accessed by multiple tasks.
2. **Check for Protection**: Verify if the shared data is accessed via protected objects or atomic operations.
3. **Add Logging**: Log accesses to the shared data to see if concurrent modifications occur.
  ```ada
   protected Shared_Data is
      procedure Set(Value : Integer);
      function Get return Integer;
   private
      Data : Integer;
   end Shared_Data;
  
   protected body Shared_Data is
      procedure Set(Value : Integer) is
      begin
         Logger.Log("Setting data to " & Integer'Image(Value));
         Data := Value;
      end Set;
  
      function Get return Integer is
         Result : Integer := Data;
      begin
         Logger.Log("Reading data: " & Integer'Image(Result));
         return Result;
      end Get;
   end Shared_Data;
  ```

---

### **4.3 Debugging Deadlocks**

Deadlocks occur when two or more tasks are blocked forever, each waiting for the other to release a resource.

#### **Symptoms of Deadlocks:**

- The program hangs indefinitely.
- CPU usage drops to zero.
- Tasks are stuck in a blocked state.

#### **Debugging Steps:**

1. **Reproduce the Deadlock**: Run the program until it hangs.
2. **Pause Execution**: Use GNAT Studio or GDB to pause the program.
3. **Inspect Task States**: Check which tasks are blocked and what they are waiting for.
  - In **GNAT Studio**: Use the **Tasks** view.
  - In **GDB**: Use `info tasks` and `task <task_id>`.
4. **Examine Call Stacks**: Use `backtrace` to see where each task is blocked (e.g., waiting on an entry or protected object).
5. **Identify Circular Dependencies**: Look for cycles in task dependencies (e.g., Task A waits for Task B, which waits for Task A).

#### **Example: Debugging a Deadlock with GDB**

```bash
# Run the program in GDB
gdb ./my_ada_program

# Run until the program hangs
run

# Press Ctrl+C to interrupt
^C

# List all tasks
info tasks

# Switch to a blocked task (e.g., task 2)
task 2

# View the call stack
backtrace

# Repeat for other blocked tasks
```

#### **Preventing Deadlocks:**

- **Avoid Nested Rendezvous**: Tasks should not call entries on other tasks while inside an `accept` block.
- **Use Timeouts**: Add timeouts to entries to prevent indefinite blocking.
  ```ada
  select
     Other_Task.Request;
  or
     delay 5.0; -- Timeout after 5 seconds
     Put_Line("Request timed out");
  end select;
  ```
- **Order Resources**: Always acquire resources (e.g., protected objects) in a consistent order to avoid circular waits.
- **Use GNAT's `Lock_Free` aspect**: For protected objects with very simple operations, `with Lock_Free` makes GNAT implement them with atomic instructions instead of locks (GNAT-specific; rejected if the operations are too complex).

---

### **4.4 Debugging Race Conditions**

Race conditions occur when the outcome of a program depends on the **timing or interleaving of tasks**, leading to unpredictable behavior.

#### **Symptoms of Race Conditions:**

- Inconsistent or corrupted data.
- Program crashes or unexpected behavior.
- Results vary between runs.

#### **Debugging Steps:**

1. **Identify Shared Data**: Find variables or objects accessed by multiple tasks.
2. **Check for Protection**: Verify if the shared data is accessed via protected objects or atomic operations.
3. **Add Logging**: Log accesses to the shared data to detect concurrent modifications.
4. **Use Watchpoints**: In GNAT Studio or GDB, set watchpoints on shared variables to monitor changes.

#### **Example: Debugging a Race Condition with GDB**

```bash
# Run the program in GDB
gdb ./my_ada_program

# Set a watchpoint on a shared variable
watch shared_variable

# Run the program
run

# GDB will stop when the variable is modified
```

#### **Preventing Race Conditions:**

- **Use Protected Objects**: Encapsulate shared data in protected objects.
  ```ada
  protected Shared_Counter is
     procedure Increment;
     function Value return Integer;
  private
     Count : Integer := 0;
  end Shared_Counter;
  ```
- **Avoid Global Variables**: Minimize the use of global variables in concurrent code.
- **Atomic Operations**: Use `Atomic` types for simple shared variables (e.g., flags).
  ```ada
  with Ada.Synchronous_Task_Control; use Ada.Synchronous_Task_Control;
  
  Flag : Boolean := False;
  pragma Atomic(Flag);
  ```

---

### **4.5 Debugging Priority Inversion**

Priority inversion occurs when a **low-priority task** holds a resource needed by a **high-priority task**, causing the high-priority task to wait indefinitely.

#### **Symptoms of Priority Inversion:**

- High-priority tasks are delayed unexpectedly.
- System responsiveness degrades.

#### **Debugging Steps:**

1. **Reproduce the Issue**: Run the program and observe unexpected delays in high-priority tasks.
2. **Inspect Task Priorities**: Use GNAT Studio or GDB to check task priorities and states.
3. **Identify Blocking Resources**: Determine which resource the high-priority task is waiting for.
4. **Check for Low-Priority Holders**: Find if a low-priority task is holding the resource.

#### **Example: Debugging Priority Inversion with GNAT Studio**

1. **Set Breakpoints**: Place breakpoints in the high-priority task where it waits for a resource.
2. **Run the Program**: Start debugging and wait for the breakpoint to hit.
3. **Inspect Tasks**: Use the **Tasks** view to see which task holds the resource.
4. **Check Priorities**: Verify the priorities of the tasks involved.

#### **Preventing Priority Inversion:**

- **Use Priority Ceiling Protocol**: Assign a **ceiling priority** to protected objects to prevent priority inversion.
  ```ada
  protected Shared_Data is
     pragma Priority(10); -- Ceiling priority (with Locking_Policy (Ceiling_Locking))
     procedure Update;
  end Shared_Data;
  ```
- **Avoid Long Critical Sections**: Keep critical sections (code inside protected objects or entries) as short as possible.
- **Use `pragma Lock_Free`**: For protected objects, use `pragma Lock_Free` to ensure they do not block high-priority tasks (requires Ravenscar profile).

---

### **4.6 Debugging Task Leaks**

Task leaks occur when tasks are **not properly terminated**, leading to resource exhaustion.

#### **Symptoms of Task Leaks:**

- Increasing memory usage over time.
- System slowdowns or crashes due to resource exhaustion.

#### **Debugging Steps:**

1. **Monitor Task Count**: Use GNAT Studio or GDB to track the number of active tasks over time.
2. **Identify Leaking Tasks**: Look for tasks that are created but never terminated.
3. **Check for Missing Termination Logic**: Ensure all tasks have a clear termination condition.

#### **Example: Debugging Task Leaks with GNAT Studio**

1. **Set a Breakpoint**: Place a breakpoint in the task creation code.
2. **Run the Program**: Start debugging and observe task creation.
3. **Inspect Tasks**: Use the **Tasks** view to see if tasks are accumulating.

#### **Preventing Task Leaks:**

- **Explicit Termination**: Ensure tasks terminate when their work is done.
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
  ```
- **Use `abort` Sparingly**: Avoid using `abort` unless necessary, as it can lead to resource leaks. If used, ensure cleanup code runs via `finalize` or similar mechanisms.
- **Limit Dynamic Task Creation**: Prefer static task creation (declaring tasks at compile time) to avoid leaks from dynamic allocation.

---

## **5. Best Practices for Debugging Concurrent Ada Programs**

### **5.1 Design for Debuggability**

- **Modularize Code**: Break down complex concurrent logic into smaller, testable components.
- **Use Clear Naming Conventions**: Name tasks, protected objects, and entries descriptively (e.g., `Sensor_Task`, `Data_Buffer`).
- **Document Synchronization Logic**: Comment your code to explain how tasks interact and synchronize.

### **5.2 Testing Strategies**

- **Unit Testing**: Test individual tasks and protected objects in isolation.
- **Integration Testing**: Test interactions between tasks and synchronization constructs.
- **Stress Testing**: Run the program under high load or with randomized delays to expose race conditions and deadlocks.
- **Static Analysis**: Use tools like GNATcheck and CodePeer to catch potential issues early.

### **5.3 Logging Strategies**

- **Centralized Logging**: Use a dedicated logger task to avoid interference with the main program logic.
- **Structured Logs**: Include timestamps, task IDs, and synchronization events in logs.
- **Log Levels**: Use different log levels (e.g., DEBUG, INFO, ERROR) to control verbosity.

### **5.4 Debugging Workflow**

1. **Reproduce the Bug**: Identify steps or conditions that consistently trigger the issue.
2. **Isolate the Problem**: Narrow down the bug to a specific task, protected object, or interaction.
3. **Analyze the Issue**: Use tools (GNAT Studio, GDB, logging) to understand the root cause.
4. **Fix and Verify**: Apply a fix and verify it resolves the issue under the same conditions.

---

## **6. Case Studies**

### **6.1 Debugging a Deadlock in a Producer-Consumer System**

**Scenario:**  
A producer-consumer system hangs indefinitely. The producer adds items to a buffer, and the consumer removes them. Both tasks use a protected object to access the buffer.

**Debugging Steps:**

1. **Reproduce the Deadlock**: Run the program and observe it hangs after a few iterations.
2. **Pause Execution**: Use GNAT Studio to pause the program.
3. **Inspect Tasks**: Check the **Tasks** view and see that both the producer and consumer are blocked.
4. **Examine Call Stacks**: Use `backtrace` to see that the producer is blocked on `Buffer.Add` and the consumer on `Buffer.Remove`.
5. **Check Buffer Implementation**: Review the buffer code and find that the `Add` and `Remove` procedures do not handle full/empty conditions properly.

**Root Cause:**  
The buffer is full, and the producer is blocked waiting to add an item. The consumer is blocked waiting to remove an item because the buffer appears empty (due to a logic error in the `Remove` procedure).

**Fix:**  
Correct the buffer logic to handle full/empty conditions properly:

```ada
Buffer_Full, Buffer_Empty : exception;
type Item_Array is array(1..10) of Integer;

protected Buffer is
   procedure Add(Item : in Integer);
   procedure Remove(Item : out Integer);  -- a function cannot modify state
private
   Items : Item_Array;
   Head, Tail : Integer := 1;
   Count : Integer := 0;
end Buffer;

protected body Buffer is
   procedure Add(Item : in Integer) is
   begin
      if Count = 10 then
         raise Buffer_Full; -- Or wait until space is available
      end if;
      Items(Tail) := Item;
      Tail := (Tail mod 10) + 1;
      Count := Count + 1;
   end Add;

   procedure Remove(Item : out Integer) is
   begin
      if Count = 0 then
         raise Buffer_Empty; -- Or wait until an item is available
      end if;
      Item := Items(Head);
      Head := (Head mod 10) + 1;
      Count := Count - 1;
   end Remove;
end Buffer;
```

---

### **6.2 Debugging a Race Condition in a Shared Counter**

**Scenario:**  
A shared counter is incremented by multiple tasks, but the final value is inconsistent.

**Debugging Steps:**

1. **Reproduce the Issue**: Run the program multiple times and observe inconsistent counter values.
2. **Add Logging**: Log the counter value after each increment.
3. **Inspect Logs**: Notice that increments are not atomic, leading to lost updates.

**Root Cause:**  
The counter is accessed concurrently without protection, causing race conditions.

**Fix:**  
Use a protected object to encapsulate the counter:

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

---

### **6.3 Debugging Priority Inversion in a Real-Time System**

**Scenario:**  
A high-priority task is delayed unexpectedly, causing missed deadlines.

**Debugging Steps:**

1. **Reproduce the Issue**: Run the program and observe the high-priority task missing deadlines.
2. **Inspect Task States**: Use GNAT Studio to see that the high-priority task is blocked waiting for a protected object.
3. **Check Protected Object Usage**: Find that a low-priority task is holding the protected object for an extended period.

**Root Cause:**  
Priority inversion occurs because the low-priority task holds the protected object, blocking the high-priority task.

**Fix:**  
Assign a ceiling priority to the protected object:

```ada
protected Shared_Data is
   pragma Priority(10); -- Ceiling priority higher than the high-priority task
   procedure Update;
end Shared_Data;
```

---

## **7. Common Mistakes and How to Avoid Them**

### **7.1 Overusing `delay` for Synchronization**

- **Mistake**: Using `delay` to synchronize tasks (e.g., `delay 0.1;` to wait for a condition).
- **Problem**: `delay` is non-deterministic and can lead to inefficient or incorrect synchronization.
- **Solution**: Use **entries**, **protected objects**, or **condition variables** instead.

### **7.2 Ignoring Task Termination**

- **Mistake**: Not handling task termination properly, leading to task leaks.
- **Problem**: Tasks continue running after their work is done, consuming resources.
- **Solution**: Ensure tasks have a clear termination condition (e.g., using `exit` or `abort`).

### **7.3 Not Using Protected Objects for Shared Data**

- **Mistake**: Accessing shared data directly without protection.
- **Problem**: Race conditions and data corruption.
- **Solution**: Always use **protected objects** or **atomic operations** for shared data.

### **7.4 Complex Synchronization Logic**

- **Mistake**: Overcomplicating synchronization with nested rendezvous or excessive protected objects.
- **Problem**: Increased risk of deadlocks and difficult-to-debug code.
- **Solution**: Keep synchronization logic simple and modular. Use **timeouts** to avoid indefinite blocking.

### **7.5 Not Testing Concurrent Code**

- **Mistake**: Assuming concurrent code works correctly without testing.
- **Problem**: Concurrency bugs are often non-deterministic and hard to reproduce.
- **Solution**: **Stress test** your code with randomized delays and high load. Use **static analysis tools** to catch potential issues.

---

## **8. Resources**

### **8.1 Books**

- **"Concurrency in Ada" by Alan Burns and Andy Wellings**: Comprehensive coverage of Ada's concurrency features, including debugging techniques.
- **"Ada 95: The Craft of Object-Oriented Programming" by John English**: Includes a section on tasking and debugging.

### **8.2 Online Resources**

- [AdaCore Debugging Guide](https://docs.adacore.com/gprbuild-docs/html/gprbuild_ug/debugging.html): Official documentation on debugging Ada programs with GNAT Studio and GDB.
- [GDB Manual for Ada](https://sourceware.org/gdb/current/onlinedocs/gdb/Ada.html): GDB-specific documentation for debugging Ada programs.
- [Ada Wiki: Debugging](https://en.wikibooks.org/wiki/Ada_Programming/Debugging): Community-driven guide to debugging Ada programs.

### **8.3 Tools**

- [GNAT Studio](https://www.adacore.com/gnatstudio): IDE for Ada with advanced debugging features.
- [GDB](https://www.gnu.org/software/gdb/): GNU Debugger with Ada support.
- [GNATcheck](https://docs.adacore.com/gnatcheck-docs/html/gnatcheck_ug/gnatcheck_ug.html): Static analysis tool for Ada.
- [CodePeer](https://www.adacore.com/codepeer): Static analysis tool for detecting runtime errors in Ada.
- [GNATcoverage](https://docs.adacore.com/gnatcov-docs/html/gnatcov_ug/gnatcov_ug.html): Code coverage tool for Ada.

---

## **9. Exercises**

### **Exercise 1: Debugging a Deadlock**

**Task:**  
Write a program with two tasks that deadlock due to circular dependencies. Use GNAT Studio or GDB to:

1. Reproduce the deadlock.
2. Identify the tasks involved and their call stacks.
3. Fix the deadlock by reordering resource acquisition or using timeouts.

**Starter Code:**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Deadlock_Example is
   protected Resource1 is
      entry Lock;  -- blocks while the resource is locked
      procedure Unlock;
   private
      Locked : Boolean := False;
   end Resource1;

   protected body Resource1 is
      entry Lock when not Locked is
      begin
         Locked := True;
      end Lock;

      procedure Unlock is
      begin
         Locked := False;
      end Unlock;
   end Resource1;

   protected Resource2 is
      entry Lock;  -- blocks while the resource is locked
      procedure Unlock;
   private
      Locked : Boolean := False;
   end Resource2;

   protected body Resource2 is
      entry Lock when not Locked is
      begin
         Locked := True;
      end Lock;

      procedure Unlock is
      begin
         Locked := False;
      end Unlock;
   end Resource2;

   Task Task1;
   Task body Task1 is
   begin
      Resource1.Lock;
      delay 0.1; -- Force Task2 to lock Resource2
      Resource2.Lock;
      -- Critical section
      Resource2.Unlock;
      Resource1.Unlock;
   end Task1;

   Task Task2;
   Task body Task2 is
   begin
      Resource2.Lock;
      delay 0.1; -- Force Task1 to lock Resource1
      Resource1.Lock;
      -- Critical section
      Resource1.Unlock;
      Resource2.Unlock;
   end Task2;

begin
   null; -- Tasks start automatically
end Deadlock_Example;
```

---

### **Exercise 2: Debugging a Race Condition**

**Task:**  
Write a program where multiple tasks increment a shared counter. Observe inconsistent results due to race conditions. Use logging and GNAT Studio to:

1. Identify the race condition.
2. Fix it using a protected object.

**Starter Code:**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Race_Condition_Example is
   Counter : Integer := 0;

   Task type Worker(Id : Integer);
   Task body Worker is
   begin
      for I in 1..1000 loop
         Counter := Counter + 1; -- Race condition here
      end loop;
      Put_Line("Worker " & Integer'Image(Id) & " finished");
   end Worker;

   W1 : Worker(1);
   W2 : Worker(2);
   W3 : Worker(3);
   W4 : Worker(4);
   W5 : Worker(5);

begin
   delay 5.0; -- Wait for workers to finish
   Put_Line("Final counter value: " & Integer'Image(Counter));
end Race_Condition_Example;
```

---

### **Exercise 3: Debugging Priority Inversion**

**Task:**  
Write a program with a high-priority task and a low-priority task that accesses a shared protected object. Observe priority inversion and fix it using `pragma Priority_Ceiling`.

**Starter Code:**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Real_Time; use Ada.Real_Time;

procedure Priority_Inversion_Example is
   protected Shared_Data is
      procedure Update(Value : Integer);
   private
      Data : Integer := 0;
   end Shared_Data;

   protected body Shared_Data is
      procedure Update(Value : Integer) is
      begin
         Data := Value;
         -- Simulate long critical section (busy wait: "delay" is not
         -- allowed inside a protected operation)
         declare
            Stop : constant Time := Clock + Milliseconds (1000);
         begin
            while Clock < Stop loop
               null;
            end loop;
         end;
      end Update;
   end Shared_Data;

   Task High_Priority_Task is
      pragma Priority(10);
   end High_Priority_Task;

   Task body High_Priority_Task is
   begin
      loop
         Shared_Data.Update(1);
         Put_Line("High-priority task updated data");
         delay 0.5;
      end loop;
   end High_Priority_Task;

   Task Low_Priority_Task is
      pragma Priority(1);
   end Low_Priority_Task;

   Task body Low_Priority_Task is
   begin
      loop
         Shared_Data.Update(2);
         Put_Line("Low-priority task updated data");
         delay 0.5;
      end loop;
   end Low_Priority_Task;

begin
   null; -- Tasks start automatically
end Priority_Inversion_Example;
```

---

## **10. Glossary**


| Term                   | Definition                                                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Deadlock**           | A state where two or more tasks are blocked forever, each waiting for the other to release a resource.                        |
| **Race Condition**     | A situation where the outcome of a program depends on the timing or interleaving of tasks.                                    |
| **Priority Inversion** | A scenario where a low-priority task holds a resource needed by a high-priority task, causing the high-priority task to wait. |
| **Task Leak**          | A task that continues running after its intended lifetime, consuming resources.                                               |
| **Protected Object**   | A construct for safe shared data access in Ada.                                                                               |
| **Rendezvous**         | A synchronization mechanism where tasks meet to exchange data or signals.                                                     |
| **Heisenbug**          | A bug that disappears or alters its behavior when debugging tools are applied.                                                |
| **Static Analysis**    | Analysis of code without executing it, to detect potential errors or violations.                                              |
| **Dynamic Analysis**   | Analysis of code during execution, to detect runtime issues like race conditions.                                             |


---

## **11. References**

- Ada 2022 Reference Manual (ISO/IEC 8652:2022)
- "Concurrency in Ada" by Alan Burns and Andy Wellings
- [GNAT Studio Documentation](https://docs.adacore.com/gnatstudio-docs/html/gnatstudio_ug/index.html)
- [GDB Manual for Ada](https://sourceware.org/gdb/current/onlinedocs/gdb/Ada.html)
- [AdaCore Debugging Guide](https://docs.adacore.com/gprbuild-docs/html/gprbuild_ug/debugging.html)

---

*Last updated: August 2, 2026*