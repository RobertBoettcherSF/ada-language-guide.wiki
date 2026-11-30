# Examples

> *This page provides **runnable, practical Ada examples** covering core language features, standard library usage, and LLM-friendly patterns. Each example is self-contained and includes expected output and key takeaways.*

---

## 📌 **How to Use These Examples**

1. **Copy the code** into a file with the `.adb` extension (e.g., `hello.adb`).
2. **Compile and run** using GNAT:
  ```bash
   gnatmake example.adb && ./example
  ```
3. **Experiment** by modifying the code and observing the results.
4. **Share compiler output** for debugging or discussion.

---

## 🌟 **Basic Examples**

### **1. Hello, Ada!**

**Description:** The simplest Ada program. Demonstrates basic I/O and procedure structure.

**Code:**

```ada
-- File: hello.adb
with Ada.Text_IO; use Ada.Text_IO;

procedure Hello is
begin
   Put_Line("Hello, Ada!");
end Hello;
```

**Expected Output:**

```
Hello, Ada!
```

**Key Takeaways:**

- Every Ada program starts with a **procedure** or **function**.
- Use `with` to import packages (e.g., `Ada.Text_IO` for I/O).
- `Put_Line` prints a string and adds a newline.

---

### **2. User Input and Output**

**Description:** Reads user input and prints it back. Demonstrates `Get_Line` and string handling.

**Code:**

```ada
-- File: user_input.adb
with Ada.Text_IO; use Ada.Text_IO;

procedure User_Input is
   Name: String(1 .. 50);  -- Fixed-length string
   Length: Integer;
begin
   Put_Line("Enter your name:");
   Get_Line(Name, Length);  -- Read input into Name, store length in Length
   Put_Line("Hello, " & Name(1 .. Length) & "!");
end User_Input;
```

**Expected Output (if user enters "Alice"):**

```
Enter your name:
Alice
Hello, Alice!
```

**Key Takeaways:**

- Use `Get_Line` to read user input into a **fixed-length string**.
- `Name(1 .. Length)` trims the string to the actual input length.
- Always declare the **maximum length** of strings.

---

### **3. Arithmetic Operations**

**Description:** Performs basic arithmetic and prints the results. Demonstrates type conversions and formatted output.

**Code:**

```ada
-- File: arithmetic.adb
with Ada.Text_IO;         use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Ada.Float_Text_IO;   use Ada.Float_Text_IO;

procedure Arithmetic is
   A, B: Integer;
   Sum, Difference, Product: Integer;
   Quotient: Float;
begin
   -- Read integers
   Put("Enter first integer: ");
   Get(A);
   Put("Enter second integer: ");
   Get(B);
   
   -- Perform arithmetic
   Sum := A + B;
   Difference := A - B;
   Product := A * B;
   Quotient := Float(A) / Float(B);  -- Explicit conversion to Float
   
   -- Print results
   Put_Line("Sum: " & Integer'Image(Sum));
   Put_Line("Difference: " & Integer'Image(Difference));
   Put_Line("Product: " & Integer'Image(Product));
   Put_Line("Quotient: " & Float'Image(Quotient));
end Arithmetic;
```

**Expected Output (if user enters `10` and `3`):**

```
Enter first integer: 10
Enter second integer: 3
Sum:  13
Difference:  7
Product:  30
Quotient:  3.33333E+00
```

**Key Takeaways:**

- Use `Integer'Image` and `Float'Image` to convert numbers to strings.
- Explicitly convert types (e.g., `Float(A)`) to avoid type mismatches.
- Ada **does not** implicitly convert between numeric types.

---

### **4. Control Structures**

**Description:** Demonstrates `if`, `case`, and `loop` statements.

**Code:**

```ada
-- File: control_structures.adb
with Ada.Text_IO;         use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure Control_Structures is
   Number: Integer;
   Choice: Character;
begin
   -- if-else statement
   Put("Enter a number: ");
   Get(Number);
   
   if Number > 0 then
      Put_Line("Positive");
   elsif Number < 0 then
      Put_Line("Negative");
   else
      Put_Line("Zero");
   end if;
   
   -- case statement
   Put("Enter a letter (A/B/C): ");
   Get(Choice);
   Skip_Line;  -- Skip the newline after Get
   
   case Choice is
      when 'A' | 'a' =>
         Put_Line("You chose A");
      when 'B' | 'b' =>
         Put_Line("You chose B");
      when 'C' | 'c' =>
         Put_Line("You chose C");
      when others =>
         Put_Line("Invalid choice");
   end case;
   
   -- loop statement
   Put_Line("Counting from 1 to 5:");
   for I in 1 .. 5 loop
      Put_Line(Integer'Image(I));
   end loop;
end Control_Structures;
```

**Expected Output (if user enters `5` and `B`):**

```
Enter a number: 5
Positive
Enter a letter (A/B/C): B
You chose B
Counting from 1 to 5:
 1
 2
 3
 4
 5
```

**Key Takeaways:**

- Use `elsif` for **multi-way branching** (not `else if`).
- `case` statements **must** cover all possibilities (use `when others =>` for defaults).
- Use `Skip_Line` after `Get` to consume the newline character.
- `for` loops iterate over **ranges** (e.g., `1 .. 5`).

---

## 📦 **Subprograms and Packages**

### **1. Procedures and Functions**

**Description:** Demonstrates defining and calling **procedures** (no return value) and **functions** (return a value).

**Code:**

```ada
-- File: subprograms.adb
with Ada.Text_IO;         use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure Subprograms is
   -- Function: Returns a value
   function Square(X: Integer) return Integer is
   begin
      return X * X;
   end Square;
   
   -- Procedure: Performs an action
   procedure Print_Square(X: Integer) is
   begin
      Put_Line(Integer'Image(X) & " squared = " & Integer'Image(Square(X)));
   end Print_Square;
   
   N: Integer;
begin
   Put("Enter a number: ");
   Get(N);
   Print_Square(N);
end Subprograms;
```

**Expected Output (if user enters `4`):**

```
Enter a number: 4
 4 squared =  16
```

**Key Takeaways:**

- **Functions** return a value (use `return`).
- **Procedures** perform actions (no `return`).
- Subprograms can **call other subprograms** (e.g., `Print_Square` calls `Square`).

---

### **2. Packages**

**Description:** Demonstrates **packages** for modular code. Includes a **specification** (`.ads`) and **body** (`.adb`).

#### **File: math\_utils.ads (Specification)**

```ada
-- File: math_utils.ads
package Math_Utils is
   -- Function declaration
   function Add(X, Y: Integer) return Integer;
   function Subtract(X, Y: Integer) return Integer;
end Math_Utils;
```

#### **File: math\_utils.adb (Body)**

```ada
-- File: math_utils.adb
package body Math_Utils is
   function Add(X, Y: Integer) return Integer is
   begin
      return X + Y;
   end Add;
   
   function Subtract(X, Y: Integer) return Integer is
   begin
      return X - Y;
   end Subtract;
end Math_Utils;
```

#### **File: use\_math\_utils.adb (Main Program)**

```ada
-- File: use_math_utils.adb
with Ada.Text_IO;      use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Math_Utils;       use Math_Utils;

procedure Use_Math_Utils is
   A, B: Integer;
begin
   Put("Enter first number: ");
   Get(A);
   Put("Enter second number: ");
   Get(B);
   
   Put_Line("Sum: " & Integer'Image(Add(A, B)));
   Put_Line("Difference: " & Integer'Image(Subtract(A, B)));
end Use_Math_Utils;
```

**Expected Output (if user enters `10` and `3`):**

```
Enter first number: 10
Enter second number: 3
Sum:  13
Difference:  7
```

**Key Takeaways:**

- **Packages** group related declarations (e.g., types, subprograms).
- **Specifications (`.ads`)** declare what the package provides.
- **Bodies (`.adb`)** implement the declarations.
- Use `with` to import packages in other files.

---

### **3. Generic Packages**

**Description:** Demonstrates **generic packages** for reusable, type-agnostic code.

**Code:**

```ada
-- File: generic_swap.adb
with Ada.Text_IO; use Ada.Text_IO;

procedure Generic_Swap is
   -- Generic procedure to swap two values of any type
   generic
      type T is private;  -- T can be any type
   procedure Swap(X, Y: in out T);
   
   -- Implementation of Swap
   procedure Swap(X, Y: in out T) is
      Temp: T := X;
   begin
      X := Y;
      Y := Temp;
   end Swap;
   
   -- Instantiate Swap for Integer
   procedure Swap_Int is new Swap(T => Integer);
   
   -- Declare and initialize variables separately
   A: Integer := 5;
   B: Integer := 10;

begin
   Put_Line("Before swap: A = " & Integer'Image(A) & ", B = " & Integer'Image(B));
   Swap_Int(A, B);
   Put_Line("After swap: A = " & Integer'Image(A) & ", B = " & Integer'Image(B));
end Generic_Swap;
```

**Expected Output:**

```
Before swap: A =  5, B = 10
After swap: A = 10, B =  5
```

**Key Takeaways:**

- **Generics** allow writing **type-agnostic** code.
- Use `generic` to define a template, and `new` to **instantiate** it for specific types.
- `type T is private` allows the generic to work with **any type**.
- **Initialize variables separately** (Ada does not allow comma-separated initial values in a single declaration).

---

## 📜 **Standard Library Examples**

### **1. Working with Strings**

**Description:** Demonstrates **fixed-length strings**, **`Unbounded_String`**, and string manipulation.

**Code:**

```ada
-- File: string_examples.adb
with Ada.Text_IO;            use Ada.Text_IO;
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings.Fixed;     use Ada.Strings.Fixed;
with Ada.Strings;           use Ada.Strings;

procedure String_Examples is
   -- Fixed-length string
   S1: String(1 .. 10) := "Hello     ";
   
   -- Unbounded string
   S2: Unbounded_String := To_Unbounded_String("World");
   
   -- Trimmed string
   S3: String(1 .. 5) := Trim(S1, Both);

begin
   -- Print fixed-length string
   Put_Line("Fixed-length string: '" & S1 & "'");
   
   -- Append to unbounded string
   S2 := S2 & "! Ada";
   Put_Line("Unbounded string: '" & To_String(S2) & "'");
   
   -- Print trimmed string
   Put_Line("Trimmed string: '" & S3 & "'");
end String_Examples;
```

**Expected Output:**

```
Fixed-length string: 'Hello     '
Unbounded string: 'World! Ada'
Trimmed string: 'Hello'
```

**Key Takeaways:**

- Use **`String(1..N)`** for fixed-length strings.
- Use **`Unbounded_String`** for dynamic strings.
- **`Trim`** removes leading/trailing whitespace (requires `use Ada.Strings` for `Both`).

---

### **2. Using Containers (Vectors)**

**Description:** Demonstrates **`Ada.Containers.Vectors`** for dynamic arrays.

**Code:**

```ada
-- File: vector_example.adb
with Ada.Text_IO;                 use Ada.Text_IO;
with Ada.Containers.Vectors;

procedure Vector_Example is
   -- Define a vector of integers
   package Integer_Vectors is new Ada.Containers.Vectors(
      Index_Type => Positive,  -- first index 1, matching the loops below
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
   
   -- Print all elements (Convert Count_Type to Integer for loop index)
   Put_Line("Vector elements:");
   for I in 1 .. Integer(Length(V)) loop
      Put_Line(Integer'Image(Element(V, I)));
   end loop;
   
   -- Delete an element
   V.Delete(3);  -- Delete the third element (20)
   
   -- Print after deletion
   Put_Line("After deleting element 3:");
   for I in 1 .. Integer(Length(V)) loop
      Put_Line(Integer'Image(Element(V, I)));
   end loop;
end Vector_Example;
```

**Expected Output:**

```
Vector elements:
 5
 10
 20
 30
After deleting element 3:
 5
 10
 30
```

**Key Takeaways:**

- **Vectors** are **dynamic arrays** (can grow/shrink).
- Use **`Append`**, **`Prepend`**, and **`Delete`** to modify vectors.
- **`Element(V, I)`** accesses the element at index `I`.
- **Convert `Length(V)` to `Integer`** for loop indices (e.g., `Integer(Length(V))`).

---

### **3. Calendar and Time**

**Description:** Demonstrates **`Ada.Calendar`** for working with dates and times. Uses `Image` for simple, reliable formatting.

**Code:**

```ada
-- File: calendar_example.adb
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Calendar; use Ada.Calendar;
with Ada.Calendar.Formatting; use Ada.Calendar.Formatting;
with Ada.Calendar.Time_Zones; use Ada.Calendar.Time_Zones;

procedure Calendar_Example is
   Now: Time := Clock;  -- Current time
begin
   -- Use Image to format the entire time as a string
   Put_Line("Current date and time: " & Image(Now, Time_Zone => UTC_Time_Offset));  -- local time (default is UTC)
end Calendar_Example;
```

**Expected Output (example):**

```
Current date and time: 2026-08-02 11:03:28
```

**Key Takeaways:**

- **`Clock`** returns the current time (UTC by default).
- **`Image`** (from `Ada.Calendar.Formatting`) formats the time as a string.
- For local time, add the timezone offset (e.g., `Now + To_Duration(2.0 * 3600.0)` for UTC+2).

---

## 🧵 **Tasking and Concurrency Examples**

### **1. Simple Task**

**Description:** Demonstrates **basic tasking** with a single task running concurrently.

**Code:**

```ada
-- File: simple_task.adb
with Ada.Text_IO; use Ada.Text_IO;

procedure Simple_Task is
   -- Declare a task
   task Hello_Task;
   
   -- Task body
   task body Hello_Task is
   begin
      for I in 1 .. 3 loop
         Put_Line("Hello from Hello_Task! (" & Integer'Image(I) & ")");
         delay 0.5;  -- Simulate work
      end loop;
   end Hello_Task;

begin
   Put_Line("Main program running...");
   delay 2.0;  -- Wait for Hello_Task to finish
end Simple_Task;
```

**Expected Output (order may vary):**

```
Main program running...
Hello from Hello_Task! ( 1)
Hello from Hello_Task! ( 2)
Hello from Hello_Task! ( 3)
```

**Key Takeaways:**

- **Tasks** run **concurrently** with the main program.
- Use **`delay`** to simulate work or wait for tasks.
- Task output order is **non-deterministic** (depends on the scheduler).

---

### **2. Task Communication with Entries**

**Description:** Demonstrates **task communication** using **entries** and **accept statements**.

**Code:**

```ada
-- File: task_communication.adb
with Ada.Text_IO; use Ada.Text_IO;

procedure Task_Communication is
   -- Task type with an entry
   task type Printer is
      entry Print(Message: String);
   end Printer;
   
   -- Task body
   task body Printer is
   begin
      loop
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
end Task_Communication;
```

**Expected Output:**

```
Printing: Hello, Ada!
Printing: Tasking is powerful!
```

**Key Takeaways:**

- **Entries** are **synchronization points** for task communication.
- **`accept`** statements **receive** entry calls and execute code.
- Tasks **block** on `accept` until the entry is called.

---

### **3. Protected Objects**

**Description:** Demonstrates **protected objects** for **thread-safe** shared data.

**Code:**

```ada
-- File: protected_object.adb
with Ada.Text_IO; use Ada.Text_IO;

procedure Protected_Object_Example is
   -- Protected counter
   protected type Counter is
      procedure Increment;
      function Get return Integer;
   private
      Value: Integer := 0;  -- data must be in the private part
   end Counter;
   
   protected body Counter is
      procedure Increment is
      begin
         Value := Value + 1;
      end Increment;
      
      function Get return Integer is
      begin
         return Value;
      end Get;
   end Counter;
   
   -- Declare a counter
   C: Counter;
   
   -- Task type to increment the counter
   task type Incrementer;
   task body Incrementer is
   begin
      for I in 1 .. 1000 loop
         C.Increment;
      end loop;
   end Incrementer;
   
   -- Declare 10 incrementer tasks
   I: array(1 .. 10) of Incrementer;

begin
   -- Wait for tasks to finish
   delay 1.0;
   Put_Line("Final counter value: " & Integer'Image(C.Get));
end Protected_Object_Example;
```

**Expected Output:**

```
Final counter value: 10000
```

**Key Takeaways:**

- **Protected objects** ensure **thread-safe** access to shared data.
- **Procedures** inside protected objects **automatically synchronize** access.
- Use protected objects to **avoid race conditions** in concurrent programs.

---

### **4. Producer-Consumer Pattern**

**Description:** Demonstrates the **producer-consumer pattern** using **protected objects** and **tasks**.

**Code:**

```ada
-- File: producer_consumer.adb
with Ada.Text_IO; use Ada.Text_IO;

procedure Producer_Consumer is
   -- Protected buffer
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
   null;  -- the main program waits for both tasks to finish
end Producer_Consumer;
```

**Expected Output (example):**

```
Consumed: A
Consumed: B
Consumed: C
...
Consumed: Z
```

**Key Takeaways:**

- **Producer-consumer pattern** is a classic concurrency example.
- **Protected objects** synchronize access to shared buffers.
- **Tasks** run concurrently to produce and consume data.

---

## 🤖 **LLM-Friendly Examples**

### **1. LLM-Optimized Hello World**

**Description:** A **commented, explicit** version of "Hello, World!" optimized for LLMs.

**Code:**

```ada
-- File: llm_hello.adb
-- This is a well-commented, LLM-friendly Ada program
-- that demonstrates basic I/O and procedure structure.

with Ada.Text_IO; use Ada.Text_IO;  -- Import Text_IO for Put_Line

-- Main procedure: Entry point of the program
procedure LLM_Hello is
begin
   -- Print a greeting to the console
   Put_Line("Hello, LLM-friendly Ada!");
end LLM_Hello;
```

**Expected Output:**

```
Hello, LLM-friendly Ada!
```

**Key Takeaways for LLMs:**

- **Always include `with` clauses** for imported packages.
- **Comment non-obvious logic** to help LLMs understand the code.
- Use **descriptive names** (e.g., `LLM_Hello` instead of `Main`).

---

### **2. LLM-Optimized Arithmetic**

**Description:** A **commented, explicit** arithmetic example for LLMs.

**Code:**

```ada
-- File: llm_arithmetic.adb
-- This program demonstrates arithmetic operations in Ada
-- with explicit type conversions and comments for LLMs.

with Ada.Text_IO;         use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;

procedure LLM_Arithmetic is
   -- Declare variables with explicit types and initial values
   A: Integer := 10;
   B: Integer := 3;
   Sum: Integer;
   Difference: Integer;
   Product: Integer;
   Quotient: Float;  -- Use Float for division to avoid integer truncation
begin
   -- Perform arithmetic operations
   Sum := A + B;
   Difference := A - B;
   Product := A * B;
   Quotient := Float(A) / Float(B);  -- Explicit conversion to Float
   
   -- Print results with descriptive labels
   Put_Line("Sum: " & Integer'Image(Sum));
   Put_Line("Difference: " & Integer'Image(Difference));
   Put_Line("Product: " & Integer'Image(Product));
   Put_Line("Quotient: " & Float'Image(Quotient));
end LLM_Arithmetic;
```

**Expected Output:**

```
Sum: 13
Difference: 7
Product: 30
Quotient: 3.33333E+00
```

**Key Takeaways for LLMs:**

- **Explicitly declare types** and **initialize variables**.
- **Convert types explicitly** (e.g., `Float(A)`).
- **Comment each step** to clarify the logic.

---

### **3. LLM-Optimized Tasking**

**Description:** A **commented, explicit** tasking example for LLMs.

**Code:**

```ada
-- File: llm_tasking.adb
-- This program demonstrates basic tasking in Ada with clear comments
-- and explicit synchronization for LLMs.

with Ada.Text_IO; use Ada.Text_IO;

procedure LLM_Tasking is
   -- Declare a task type with a clear name
   task type Greeter is
      entry Greet(Name: String);
   end Greeter;
   
   -- Task body with explicit accept statement
   task body Greeter is
   begin
      -- This task will print a greeting when its entry is called
      loop
         -- Accept a call to the Greet entry
         select
            accept Greet(Name: String) do
               Put_Line("Hello, " & Name & "!");
            end Greet;
         or
            terminate;  -- lets the program finish
         end select;
      end loop;
   end Greeter;
   
   -- Declare a Greeter task
   G: Greeter;

begin
   -- Call the Greet entry with a clear string
   G.Greet("LLM");
   G.Greet("Ada");
end LLM_Tasking;
```

**Expected Output:**

```
Hello, LLM!
Hello, Ada!
```

**Key Takeaways for LLMs:**

- **Always define task bodies** (`task body`).
- **Use `accept` statements** to handle entry calls.
- **Comment synchronization points** to clarify task interactions.

---

## 📁 **Folder Structure for Testing**

To test these examples, create a folder structure like this:

```
ada-examples/
├── hello.adb
├── user_input.adb
├── arithmetic.adb
├── control_structures.adb
├── subprograms.adb
├── math_utils.ads
├── math_utils.adb
├── use_math_utils.adb
├── string_examples.adb
├── vector_example.adb
├── calendar_example.adb
├── simple_task.adb
├── task_communication.adb
├── protected_object.adb
├── producer_consumer.adb
├── llm_hello.adb
├── llm_arithmetic.adb
└── llm_tasking.adb
```

---

## 🔍 **Debugging Tips**

1. **Compile with Warnings:**  
 Use `-gnatw` to enable all warnings:
  ```bash
   gnatmake -gnatw example.adb
  ```
2. **Check for Missing `with` Clauses:**  
 If you get an error like `"undefined identifier"`, ensure you’ve imported the correct package.
3. **Verify Array Bounds:**  
 Use `A'Length`, `A'First`, and `A'Last` to avoid bounds errors:
  ```ada
   for I in A'Range loop  -- Safe iteration
      Put_Line(Integer'Image(A(I)));
   end loop;
  ```
4. **Handle Exceptions:**  
 Wrap risky operations in `exception` blocks to catch runtime errors.
5. **Use `Put_Line` for Debugging:**  
 Add `Put_Line` statements to print variable values and trace execution.

---

## 🤝 **Contributing**

Found a mistake or have additional examples? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls) to share your examples!