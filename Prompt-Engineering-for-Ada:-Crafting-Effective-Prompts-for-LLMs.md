# Prompt Engineering for Ada: Crafting Effective Prompts for LLMs

---

## **1. Introduction**

Prompt engineering is the **art and science of designing inputs** for Large Language Models (LLMs) to generate **high-quality, accurate, and useful outputs**. For a language like Ada—known for its **strict syntax, strong typing, and unique concurrency features**—crafting effective prompts is **especially critical**. Poorly designed prompts can lead to **syntactically incorrect code, logical errors, or non-idiomatic solutions** that fail to leverage Ada’s strengths.

This guide provides **best practices, techniques, and examples** for writing prompts that generate **correct, efficient, and maintainable Ada code**. Whether you’re using LLMs to write new code, debug existing code, or explain concepts, these strategies will help you **maximize the quality of the output**.

---

## **2. Why Prompt Engineering Matters for Ada**

### **2.1 Ada’s Unique Challenges for LLMs**

Ada presents several challenges that make prompt engineering particularly important:


| Challenge                    | Description                                                                                                                  | Impact                                                                                           |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Strict Syntax**            | Ada requires **explicit terminators** (e.g., `end if`, `end loop`) and **precise keyword usage** (e.g., `then`, `is`, `of`). | LLMs may generate **syntactically invalid code** if prompts are vague.                           |
| **Strong Typing**            | Ada enforces **static type checking** and **constraints** (e.g., `Natural`, `Positive`, custom ranges).                      | LLMs may ignore **type constraints** or **misuse conversions**, leading to runtime errors.       |
| **Concurrency**              | Ada’s **tasking model** (tasks, protected objects, rendezvous) is unique and complex.                                        | LLMs may generate **deadlocks, race conditions, or priority inversion** without proper guidance. |
| **Niche Language**           | Ada is **less represented** in LLM training data compared to Python or Java.                                                 | LLMs may **hallucinate syntax** or **misunderstand idioms** without clear prompts.               |
| **Safety-Critical Contexts** | Ada is often used in **real-time, embedded, or safety-critical systems**.                                                    | LLMs may generate code that **violates domain constraints** (e.g., timing, determinism).         |


### **2.2 Benefits of Effective Prompt Engineering**

- **Higher Accuracy**: Generate **compilable, correct Ada code** on the first try.
- **Better Performance**: Produce **efficient, idiomatic Ada code** that leverages the language’s strengths.
- **Fewer Iterations**: Reduce the need for **manual fixes** or **prompt refinements**.
- **Domain-Specific Solutions**: Tailor outputs to **real-time, embedded, or safety-critical** requirements.
- **Consistency**: Ensure **uniform style and structure** across generated code.

---

## **3. Key Principles of Effective Prompt Engineering for Ada**

### **3.1 Be Specific and Detailed**

- **Why?** LLMs perform best with **clear, unambiguous instructions**. Vague prompts lead to vague or incorrect outputs.
- **How?** Include:
  - **Task description** (what the code should do).
  - **Input/output specifications** (types, constraints, examples).
  - **Ada version** (e.g., Ada 2012, Ada 2022).
  - **Domain constraints** (e.g., real-time, safety-critical).

**❌ Bad Prompt:**

> "Write an Ada program."

**✅ Good Prompt:**

> "Write an **Ada 2022** program that implements a **thread-safe counter** using a **protected object**. The counter should support `Increment` and `Get_Value` operations. Include a `main` procedure that creates **5 tasks**, each incrementing the counter **1000 times**, and then prints the final value (which should be **5000**). Use **`pragma Priority_Ceiling(10)`** for the protected object to avoid priority inversion."

---

### **3.2 Provide Context and Examples**

- **Why?** LLMs **learn from examples**. Providing context or sample code helps guide the output.
- **How?** Include:
  - **Relevant code snippets** (e.g., a similar function or package).
  - **Explanations of Ada-specific constructs** (e.g., how protected objects work).
  - **Constraints or requirements** (e.g., "The function must handle empty arrays").

**✅ Example Prompt:**

> "Here’s an example of a **protected object** in Ada:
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
> Now, write a **similar protected object** for a **stack** with `Push` and `Pop` operations. Include **bounds checking** to prevent overflow/underflow and raise `Constraint_Error` if violated."

---

### **3.3 Use Step-by-Step Instructions**

- **Why?** Breaking a complex task into **smaller steps** helps LLMs generate **more accurate and structured** code.
- **How?** Use **numbered steps** or **bullet points** to outline the task.

**✅ Example Prompt:**

> "Write an Ada program to **read a file, process its contents, and write the results to another file**. Follow these steps:
>
> 1. Define a **protected object** for thread-safe file access.
> 2. Create a **task** to read the input file line by line.
> 3. Create a **second task** to process each line (e.g., convert to uppercase).
> 4. Create a **third task** to write the processed lines to the output file.
> 5. Use **rendezvous** to synchronize the tasks.
> 6. Include **error handling** for file I/O (e.g., `File_Not_Found`, `End_Error`).  
> Provide the full code, including a `main` procedure to test it."

---

### **3.4 Specify Ada Version and Features**

- **Why?** Ada has evolved over time (Ada 83, Ada 95, Ada 2005, Ada 2012, Ada 2022), and **features vary by version**. LLMs may default to older or unsupported syntax if not specified.
- **How?** Explicitly state:
  - The **Ada version** (e.g., "Ada 2022").
  - **Specific features** to use (e.g., `Pre`/`Post` conditions, `Delta_Aggregates`, `Static_Functions`).

**✅ Example Prompt:**

> "Write an **Ada 2022** function to calculate the **factorial** of a number. Use **`Pre` and `Post` conditions** to enforce that the input is non-negative and the output is correct. Also, include a **`Test` attribute** to verify the function at compile time."

---

### **3.5 Request Explanations and Comments**

- **Why?** LLM-generated Ada code may be **hard to understand** without comments or explanations, especially for complex logic.
- **How?** Ask the LLM to:
  - **Explain the code** (e.g., "Explain how the protected object ensures thread safety").
  - **Add comments** (e.g., "Include comments for each subprogram").
  - **Document assumptions** (e.g., "Document any assumptions about input validity").

**✅ Example Prompt:**

> "Write an Ada program that implements a **priority queue** using a **protected object**. Include:
>
> 1. A `Insert` procedure to add items with priorities.
> 2. A `Remove` function to extract the highest-priority item.
> 3. **Detailed comments** explaining how the priority queue works.
> 4. **Explanations** of any synchronization mechanisms used."

---

### **3.6 Iterate and Refine**

- **Why?** LLM-generated code is **rarely perfect on the first try**. Iterative refinement helps improve accuracy.
- **How?** Use a **multi-step process**:
  1. Generate **initial code** with a broad prompt.
  2. **Review and test** the output.
  3. **Refine the prompt** based on issues found.
  4. **Repeat** until the code meets your requirements.

**✅ Example Workflow:**

1. **First Prompt:**
  > "Write an Ada function to sort an array of integers."
2. **First Output:**
  ```ada
   procedure Sort(Array : in out Integer_Array) is
   begin
      -- Incorrect: Uses bubble sort (O(n²))
      for I in Array'Range loop
         for J in I..Array'Last loop
            if Array(I) > Array(J) then
               Swap(Array(I), Array(J));
            end if;
         end loop;
      end loop;
   end Sort;
  ```
3. **Refined Prompt:**
  > "Rewrite the Ada sorting function to use **quicksort** instead of bubble sort. Ensure it is **correct and efficient** (O(n log n)). Include **Pre/Post conditions** for correctness."

---

### **3.7 Use Constraints and Edge Cases**

- **Why?** LLMs may **overlook edge cases** (e.g., empty inputs, boundary values). Explicitly mentioning them ensures **robust code**.
- **How?** Specify:
  - **Input constraints** (e.g., "The array will never be empty").
  - **Edge cases to handle** (e.g., "Handle division by zero").
  - **Error conditions** (e.g., "Raise `Constraint_Error` for invalid inputs").

**✅ Example Prompt:**

> "Write an Ada function to **divide two integers** and return the result. Include:
>
> 1. **Input validation**: Raise `Constraint_Error` if the divisor is zero.
> 2. **Edge case handling**: Return zero if the dividend is zero.
> 3. **Documentation**: Add comments explaining the error handling."

---

### **3.8 Leverage Ada-Specific Terminology**

- **Why?** LLMs may **misinterpret generic terms** (e.g., "thread" vs. "task"). Using **Ada-specific terminology** improves accuracy.
- **How?** Use:
  - **Task** (not "thread").
  - **Protected object** (not "mutex" or "lock").
  - **Rendezvous** (not "synchronization" or "meeting").
  - **Entry** (not "method" or "function" for task communication).

**❌ Bad Prompt:**

> "Write a program with **threads** that use a **mutex** to protect shared data."

**✅ Good Prompt:**

> "Write a program with **tasks** that use a **protected object** to protect shared data."

---

## **4. Structuring Prompts for Ada**

Use the following **template** to structure your prompts for maximum effectiveness:

```
[Context/Background]
- Briefly describe the **purpose** of the code.
- Mention any **domain-specific requirements** (e.g., real-time, safety-critical).

[Task Description]
- Clearly state **what the code should do**.
- Specify **inputs, outputs, and constraints**.

[Ada-Specific Details]
- **Ada version** (e.g., Ada 2022).
- **Features to use** (e.g., protected objects, generics, Pre/Post conditions).
- **Features to avoid** (e.g., `goto`, dynamic task creation).

[Examples/References]
- Provide **similar code snippets** or **examples** to guide the LLM.
- Reference **Ada standards or best practices** (e.g., "Follow the Ravenscar profile").

[Requirements]
- **Functionality**: What the code must achieve.
- **Performance**: Time/space complexity requirements.
- **Safety**: Constraints for safety-critical systems.
- **Style**: Naming conventions, formatting, comments.

[Validation]
- Ask the LLM to **explain its reasoning** or **provide test cases**.
```

---

## **5. Common Prompt Patterns for Ada**

### **5.1 Code Generation Prompts**

Use these patterns to generate **new Ada code** (e.g., functions, packages, tasks).

#### **Pattern 1: Basic Function**

**Template:**

> "Write an **Ada \[version\]** function named `[Function_Name]` that `[description]`. The function should:
>
> - Take `[parameters]` as input.
> - Return `[return_type]`.
> - Handle `[edge_cases]`.
> - Include `[features]` (e.g., Pre/Post conditions, comments).  
> Provide the full implementation and a **test case** to verify it."

**Example:**

> "Write an **Ada 2022** function named `Find_Max` that finds the maximum value in an array of integers. The function should:
>
> - Take an array of integers as input.
> - Return the maximum value as an `Integer`.
> - Raise `Constraint_Error` if the array is empty.
> - Include **Pre/Post conditions** for correctness.  
> Provide the full implementation and a **test case** using AUnit."

---

#### **Pattern 2: Protected Object**

**Template:**

> "Write an **Ada protected object** named `[Object_Name]` that `[description]`. The protected object should:
>
> - Encapsulate `[data]`.
> - Provide `[operations]` (e.g., `Add`, `Remove`, `Get_Value`).
> - Use `[synchronization]` (e.g., `Priority_Ceiling`).
> - Include **comments** explaining the synchronization logic.  
> Provide the full implementation and a **main procedure** to test it."

**Example:**

> "Write an **Ada protected object** named `Thread_Safe_Counter` that implements a thread-safe counter. The protected object should:
>
> - Encapsulate an `Integer` counter.
> - Provide `Increment` and `Get_Value` procedures.
> - Use `pragma Priority_Ceiling(10)` to avoid priority inversion.
> - Include **comments** explaining how thread safety is achieved.  
> Provide the full implementation and a **main procedure** that creates 5 tasks, each incrementing the counter 1000 times, and prints the final value."

---

#### **Pattern 3: Tasking System**

**Template:**

> "Write an **Ada program** that implements a `[description]` (e.g., producer-consumer, master-worker) using **tasks and protected objects**. The program should:
>
> - Include `[number]` tasks of type `[Task_Type]`.
> - Use `[synchronization]` (e.g., rendezvous, protected objects).
> - Handle `[edge_cases]` (e.g., task termination, timeouts).
> - Include **error handling** for `[errors]`.  
> Provide the full implementation and a **main procedure** to test it."

**Example:**

> "Write an **Ada program** that implements a **producer-consumer system** using tasks and protected objects. The program should:
>
> - Include **1 producer task** and **2 consumer tasks**.
> - Use a **protected buffer** to pass data between tasks.
> - Handle **buffer full/empty** conditions using entries.
> - Include **timeouts** to avoid deadlocks.
> - Provide the full implementation and a **main procedure** to test it."

---

#### **Pattern 4: Generic Package**

**Template:**

> "Write an **Ada generic package** named `[Package_Name]` that `[description]`. The package should:
>
> - Be generic over `[type_parameters]` (e.g., `type T is private`).
> - Provide `[operations]` (e.g., `Push`, `Pop`, `Sort`).
> - Include `[constraints]` (e.g., bounds checking).
> - Provide an **example instantiation** for `[Type]` (e.g., `Integer`).  
> Include **comments** explaining the generic parameters and constraints."

**Example:**

> "Write an **Ada generic package** named `Generic_Stack` that implements a stack data structure. The package should:
>
> - Be generic over `type T is private`.
> - Provide `Push`, `Pop`, and `Is_Empty` operations.
> - Include **bounds checking** to prevent overflow/underflow.
> - Raise `Constraint_Error` if bounds are violated.
> - Provide an **example instantiation** for `Integer` and a **test case**."

---

#### **Pattern 5: File I/O**

**Template:**

> "Write an **Ada program** that `[reads/writes/processes]` a file named `[Filename]`. The program should:
>
> - Use `[File_Type]` (e.g., `Text_IO`, `Sequential_IO`).
> - Handle `[file_operations]` (e.g., read line by line, write formatted output).
> - Include **error handling** for `[errors]` (e.g., `File_Not_Found`, `End_Error`).
> - Provide the full implementation and a **test case** to verify it."

**Example:**

> "Write an **Ada program** that reads a text file named `input.txt`, converts all text to uppercase, and writes the result to `output.txt`. The program should:
>
> - Use `Ada.Text_IO` for file operations.
> - Handle **file not found** and **end-of-file** errors.
> - Include **comments** explaining the file I/O logic.
> - Provide the full implementation and a **test case**."

---

### **5.2 Code Explanation Prompts**

Use these patterns to **explain or document** existing Ada code.

#### **Pattern 1: Explain a Code Snippet**

**Template:**

> "Explain the following **Ada code** in detail:
>
> ```ada
> [Code Snippet]
> ```
>
> Include:
>
> - A **line-by-line breakdown** of what the code does.
> - The **purpose** of each construct (e.g., `protected`, `task`, `entry`).
> - Any **potential issues** (e.g., race conditions, deadlocks).
> - **Suggestions for improvement** (if applicable)."

**Example:**

> "Explain the following Ada code in detail:
>
> ```ada
> protected Buffer is
>    procedure Add(Item : Integer);
>    function Remove return Integer;
> private
>    Items : array(1..10) of Integer;
>    Head, Tail : Integer := 1;
>    Count : Integer := 0;
> end Buffer;
> ```
>
> Include:
>
> - A **line-by-line breakdown** of the protected object.
> - How **thread safety** is achieved.
> - Any **potential issues** (e.g., buffer overflow/underflow).
> - **Suggestions for improvement** (e.g., add bounds checking)."

---

#### **Pattern 2: Compare Two Implementations**

**Template:**

> "Compare the following two **Ada implementations** of `[Function/Task/Package]`:
>
> ```ada
> [Implementation 1]
> ```
>
> ```ada
> [Implementation 2]
> ```
>
> Include:
>
> - **Pros and cons** of each implementation.
> - **Performance differences** (e.g., time/space complexity).
> - **Use cases** where one might be preferred over the other."

**Example:**

> "Compare the following two Ada implementations of a sorting algorithm:
>
> ```ada
> -- Implementation 1: Bubble Sort
> procedure Bubble_Sort(Array : in out Integer_Array) is
> begin
>    for I in Array'Range loop
>       for J in I..Array'Last loop
>          if Array(I) > Array(J) then
>             Swap(Array(I), Array(J));
>          end if;
>       end loop;
>    end loop;
> end Bubble_Sort;
> ```
>
> ```ada
> -- Implementation 2: Quicksort
> procedure Quicksort(Array : in out Integer_Array) is
>    -- Quicksort implementation
> begin
>    -- ...
> end Quicksort;
> ```
>
> Include:
>
> - **Pros and cons** of each implementation.
> - **Performance differences** (e.g., O(n²) vs. O(n log n)).
> - **Use cases** where one might be preferred."

---

### **5.3 Debugging Prompts**

Use these patterns to **debug or fix** Ada code.

#### **Pattern 1: Fix a Bug**

**Template:**

> "The following **Ada code** has a bug: `[describe bug]`. Fix it and explain the changes:
>
> ```ada
> [Buggy Code]
> ```
>
> Include:
>
> - The **fixed code**.
> - A **detailed explanation** of the bug and the fix.
> - **Test cases** to verify the fix."

**Example:**

> "The following Ada code has a **race condition** in the shared counter. Fix it and explain the changes:
>
> ```ada
> Shared_Counter : Integer := 0;
>
> Task Incrementer1;
> Task body Incrementer1 is
> begin
>    Shared_Counter := Shared_Counter + 1;
> end Incrementer1;
>
> Task Incrementer2;
> Task body Incrementer2 is
> begin
>    Shared_Counter := Shared_Counter + 1;
> end Incrementer2;
> ```
>
> Include:
>
> - The **fixed code** (using a protected object).
> - A **detailed explanation** of the race condition and the fix.
> - **Test cases** to verify the fix."

---

#### **Pattern 2: Optimize Code**

**Template:**

> "Optimize the following **Ada code** for `[performance/memory/readability]`:
>
> ```ada
> [Original Code]
> ```
>
> Include:
>
> - The **optimized code**.
> - An **explanation** of the optimizations made.
> - **Benchmark results** (if applicable)."

**Example:**

> "Optimize the following Ada code for **performance** (reduce time complexity):
>
> ```ada
> -- Original: O(n²) bubble sort
> procedure Sort(Array : in out Integer_Array) is
> begin
>    for I in Array'Range loop
>       for J in I..Array'Last loop
>          if Array(I) > Array(J) then
>             Swap(Array(I), Array(J));
>          end if;
>       end loop;
>    end loop;
> end Sort;
> ```
>
> Include:
>
> - The **optimized code** (e.g., quicksort or mergesort).
> - An **explanation** of the optimizations (e.g., O(n log n) complexity).
> - **Benchmark results** comparing the original and optimized versions."

---

### **5.4 Learning and Teaching Prompts**

Use these patterns to **learn Ada concepts** or **teach others**.

#### **Pattern 1: Explain a Concept**

**Template:**

> "Explain the **Ada concept** of `[Concept]` (e.g., tasks, protected objects, generics). Include:
>
> - A **definition** of the concept.
> - **Syntax and examples** of how to use it.
> - **Use cases** where the concept is applicable.
> - **Common pitfalls** and how to avoid them.
> - **Best practices** for using the concept effectively."

**Example:**

> "Explain the **Ada concept** of **protected objects**. Include:
>
> - A **definition** of protected objects.
> - **Syntax and examples** of how to declare and use them.
> - **Use cases** (e.g., thread-safe data structures).
> - **Common pitfalls** (e.g., deadlocks, priority inversion).
> - **Best practices** (e.g., use `Priority_Ceiling` for real-time systems)."

---

#### **Pattern 2: Tutorial**

**Template:**

> "Write a **step-by-step tutorial** on `[Topic]` in Ada. The tutorial should:
>
> - Start with **basic concepts** and gradually introduce **advanced topics**.
> - Include **code examples** for each step.
> - Provide **exercises** for the reader to practice.
> - Include **common mistakes** and how to avoid them."

**Example:**

> "Write a **step-by-step tutorial** on **concurrency in Ada**. The tutorial should:
>
> - Start with **basic tasks and protected objects**.
> - Introduce **rendezvous and entries**.
> - Cover **common concurrency patterns** (e.g., producer-consumer, master-worker).
> - Include **code examples** for each concept.
> - Provide **exercises** for the reader to practice.
> - Include **common mistakes** (e.g., deadlocks, race conditions) and how to avoid them."

---

## **6. Advanced Prompt Engineering Techniques**

### **6.1 Few-Shot Prompting**

- **What it is**: Provide **multiple examples** ("shots") to guide the LLM’s output.
- **Why?** Helps the LLM **learn the pattern** or **style** you want.
- **How?** Include **2-3 examples** of similar code before asking for a new one.

**✅ Example Prompt:**

> "Here are examples of **protected objects** in Ada:
>
> **Example 1: Counter**
>
> ```ada
> protected Counter is
>    procedure Increment;
>    function Value return Integer;
> private
>    Count : Integer := 0;
> end Counter;
> ```
>
> **Example 2: Buffer**
>
> ```ada
> protected Buffer is
>    procedure Add(Item : Integer);
>    function Remove return Integer;
> private
>    Items : array(1..10) of Integer;
>    Head, Tail : Integer := 1;
> end Buffer;
> ```
>
> Now, write a **protected object** for a **stack** with `Push` and `Pop` operations. Include **bounds checking** and **comments**."

---

### **6.2 Chain-of-Thought Prompting**

- **What it is**: Ask the LLM to **explain its reasoning** step-by-step before generating the final output.
- **Why?** Helps you **understand the LLM’s logic** and **catch mistakes early**.
- **How?** Ask the LLM to:
  - **Explain its approach** before writing code.
  - **Justify its choices** (e.g., "Why did you use a protected object here?").

**✅ Example Prompt:**

> "Write an Ada program to implement a **thread-safe queue**. Before writing the code, explain:
>
> 1. What **data structures** you will use (e.g., array, linked list).
> 2. How you will **ensure thread safety** (e.g., protected object, entries).
> 3. How you will **handle edge cases** (e.g., queue full/empty).  
> Then, provide the **full implementation** with comments."

---

### **6.3 Role Prompting**

- **What it is**: Assign the LLM a **specific role** (e.g., "expert Ada developer", "code reviewer") to tailor its responses.
- **Why?** Encourages the LLM to **adopt a specific perspective** or **style**.
- **How?** Start the prompt with a role assignment.

**✅ Example Prompt:**

> "Act as an **expert Ada developer** with 10+ years of experience in safety-critical systems. Write an Ada program that implements a **priority queue** for a real-time system. The program should:
>
> - Use **protected objects** for thread safety.
> - Follow the **Ravenscar profile** for determinism.
> - Include **detailed comments** explaining the design choices.
> - Provide **test cases** to verify correctness."

---

### **6.4 Temperature Control**

- **What it is**: Adjust the **creativity vs. determinism** of the LLM’s output. In practice, this is often controlled by the LLM's settings or the way you phrase the prompt.
- **Why?** For Ada, you often want **deterministic, precise outputs** rather than creative ones.
- **How?** Use **specific, constrained prompts** to reduce variability.

**✅ Example (Deterministic Prompt):**

> "Write an **Ada function** that calculates the **factorial** of a number. Use the following **exact structure**:
>
> ```ada
> function Factorial(N : Integer) return Integer is
> begin
>    -- Your implementation here
> end Factorial;
> ```
>
> Include **Pre/Post conditions** and **comments**."

---

### **6.5 Self-Consistency Checks**

- **What it is**: Ask the LLM to **verify its own output** for correctness or consistency.
- **Why?** Helps catch **logical errors** or **inconsistencies** in the generated code.
- **How?** Ask the LLM to:
  - **Review its code** for errors.
  - **Explain potential issues**.
  - **Provide test cases** to validate the code.

**✅ Example Prompt:**

> "Write an Ada function to **reverse a string**. After writing the code:
>
> 1. **Review it** for potential errors (e.g., off-by-one, bounds checking).
> 2. **Explain** any edge cases you handled (e.g., empty string).
> 3. **Provide test cases** to verify the function works correctly."

---

## **7. Ada-Specific Prompting Tips**

### **7.1 Handling Concurrency**

- **Problem**: LLMs often **struggle with Ada’s concurrency model** (tasks, protected objects, rendezvous).
- **Solution**: **Explicitly guide the LLM** on synchronization and task interactions.

**✅ Example Prompt:**

> "Write an Ada program that uses **tasks and protected objects** to implement a **producer-consumer system**. Ensure:
>
> - The **producer task** adds items to a **thread-safe buffer**.
> - The **consumer task** removes items from the buffer.
> - The **buffer** uses a **protected object** with `Add` and `Remove` operations.
> - Include **entries** to handle buffer full/empty conditions.
> - Add **timeouts** to avoid deadlocks.
> - Provide a **main procedure** to test the system."

---

### **7.2 Enforcing Strong Typing**

- **Problem**: LLMs may **ignore Ada’s strong typing**, leading to **runtime errors**.
- **Solution**: **Explicitly specify types and constraints** in the prompt.

**✅ Example Prompt:**

> "Write an Ada function to **calculate the area of a rectangle**. The function should:
>
> - Take **`Length : Positive`** and **`Width : Positive`** as inputs.
> - Return **`Area : Positive`** as the result.
> - Raise **`Constraint_Error`** if either input is zero or negative.
> - Include **Pre/Post conditions** to enforce correctness."

---

### **7.3 Using Generics**

- **Problem**: LLMs may **misuse or overcomplicate generics**.
- **Solution**: **Provide clear examples** of generic usage and **specify constraints**.

**✅ Example Prompt:**

> "Write an **Ada generic package** for a **doubly linked list**. The package should:
>
> - Be generic over **`type T is private`**.
> - Provide **`Insert`, `Delete`, and `Traverse`** operations.
> - Include **comments** explaining the generic parameters.
> - Provide an **example instantiation** for `Integer` and a **test case**."

---

### **7.4 Error Handling**

- **Problem**: LLMs may **forget to handle errors** (e.g., file I/O, constraint violations).
- **Solution**: **Explicitly ask for error handling** in the prompt.

**✅ Example Prompt:**

> "Write an Ada program to **read a file and count the number of lines**. The program should:
>
> - Use **`Ada.Text_IO`** for file operations.
> - Handle **`File_Not_Found`** and **`End_Error`** exceptions.
> - Include **comments** explaining the error handling logic.
> - Provide a **test case** with a sample file."

---

### **7.5 Performance Considerations**

- **Problem**: LLMs may generate **inefficient code** (e.g., O(n²) algorithms).
- **Solution**: **Specify performance requirements** in the prompt.

**✅ Example Prompt:**

> "Write an Ada function to **search for an element in a sorted array**. The function should:
>
> - Use **binary search** for O(log n) performance.
> - Take **`Array : Integer_Array`** and **`Target : Integer`** as inputs.
> - Return the **index** of the target or **-1** if not found.
> - Include **Pre/Post conditions** to enforce that the array is sorted."

---

## **8. Tools and Resources for Prompt Engineering**

### **8.1 Ada-Specific Resources**


| Resource                       | Description                     | Link                                                           |
| ------------------------------ | ------------------------------- | -------------------------------------------------------------- |
| **Ada Reference Manual (ARM)** | Official Ada 2022 standard      | [ISO/IEC 8652:2022](https://www.ada-auth.org/standards/22rat/) |
| **AdaCore Documentation**      | Guides, tutorials, and API docs | [Docs](https://docs.adacore.com/)                              |
| **Learn Ada Now**              | Interactive Ada tutorial        | [Website](https://learn.adacore.com/)                          |
| **Ada Wiki**                   | Community-driven resources      | [Wiki](https://en.wikibooks.org/wiki/Ada_Programming)          |
| **Rosetta Code (Ada)**         | Ada examples for common tasks   | [Rosetta Code](https://rosettacode.org/wiki/Category:Ada)      |


### **8.2 Prompt Engineering Resources**


| Resource                     | Description                               | Link                                                                               |
| ---------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------- |
| **Prompt Engineering Guide** | Comprehensive guide to prompt engineering | [GitHub](https://github.com/dair-ai/Prompt-Engineering-Guide)                      |
| **Prompting Techniques**     | Advanced techniques for LLMs              | [Lil'Log](https://lilianweng.github.io/lil-log/2023/03/15/prompt-engineering.html) |
| **Ada + LLMs (Community)**   | Discussions on using LLMs with Ada        | [Reddit: r/ada](https://www.reddit.com/r/ada/)                                     |


### **8.3 Ada Development Tools**


| Tool                        | Purpose                                           | Link                                             |
| --------------------------- | ------------------------------------------------- | ------------------------------------------------ |
| **GNAT Studio**             | IDE for Ada with debugging and project management | [Download](https://www.adacore.com/gnatstudio)   |
| **GNAT (GNU Ada Compiler)** | Open-source Ada compiler                          | [GitHub](https://github.com/AdaCore/gnat)        |
| **Alire**                   | Ada package manager                               | [GitHub](https://github.com/alire-project/alire) |
| **AUnit**                   | Unit testing framework for Ada                    | [GitHub](https://github.com/AdaCore/aunit)       |


---

## **9. Case Studies: Effective Prompts for Ada**

### **9.1 Generating a Thread-Safe Counter**

**Goal:** Generate a **thread-safe counter** using a protected object.

**❌ Bad Prompt:**

> "Write an Ada program with a counter."

**✅ Good Prompt:**

> "Write an **Ada 2022** program that implements a **thread-safe counter** using a **protected object**. The counter should:
>
> - Support `Increment` and `Get_Value` operations.
> - Use `pragma Priority_Ceiling(10)` to avoid priority inversion.
> - Include a `main` procedure that creates **5 tasks**, each incrementing the counter **1000 times**, and prints the final value (should be **5000**).
> - Add **comments** explaining the thread-safety mechanism."

**LLM Output:**

```ada
protected Counter is
   pragma Priority_Ceiling(10); -- Avoid priority inversion
   procedure Increment;
   function Get_Value return Integer;
private
   Count : Integer := 0;
end Counter;

protected body Counter is
   procedure Increment is
   begin
      Count := Count + 1;
   end Increment;

   function Get_Value return Integer is
   begin
      return Count;
   end Get_Value;
end Counter;

-- Main procedure
procedure Main is
   task type Incrementer;
   task body Incrementer is
   begin
      for I in 1..1000 loop
         Counter.Increment;
      end loop;
   end Incrementer;

   Workers : array(1..5) of Incrementer;
begin
   delay 1.0; -- Wait for tasks to finish
   Put_Line("Final counter value: " & Integer'Image(Counter.Get_Value));
end Main;
```

**Why It Works:**

- **Specific**: Clearly states the goal (thread-safe counter).
- **Detailed**: Specifies the Ada version, synchronization mechanism, and test case.
- **Contextual**: Includes domain-specific requirements (priority ceiling).

---

### **9.2 Generating a Producer-Consumer System**

**Goal:** Generate a **producer-consumer system** using tasks and protected objects.

**❌ Bad Prompt:**

> "Write an Ada program with tasks."

**✅ Good Prompt:**

> "Write an **Ada program** that implements a **producer-consumer system** using **tasks and protected objects**. The system should:
>
> - Include **1 producer task** and **2 consumer tasks**.
> - Use a **protected buffer** with a fixed size of **10 items** to pass data between tasks.
> - Use **entries** (`Add` and `Remove`) to handle buffer full/empty conditions.
> - Include **timeouts** (1 second) to avoid deadlocks.
> - Add **comments** explaining the synchronization logic.
> - Provide a **main procedure** to test the system."

**LLM Output:**

```ada
protected Buffer is
   entry Add(Item : Integer);
   entry Remove(Item : out Integer);
private
   Items : array(1..10) of Integer;
   Head, Tail : Integer := 1;
   Count : Integer := 0;
end Buffer;

protected body Buffer is
   entry Add(Item : Integer) when Count < 10 is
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

-- Producer task
Task Producer;
Task body Producer is
begin
   for I in 1..20 loop
      select
         Buffer.Add(I);
      or
         delay 1.0;
         Put_Line("Buffer full, waiting...");
      end select;
   end loop;
end Producer;

-- Consumer task
Task type Consumer;
Task body Consumer is
   Item : Integer;
begin
   loop
      select
         Buffer.Remove(Item);
         Put_Line("Consumed: " & Integer'Image(Item));
      or
         delay 1.0;
         Put_Line("Buffer empty, waiting...");
      end select;
   end loop;
end Consumer;

-- Main procedure
procedure Main is
   Consumers : array(1..2) of Consumer;
begin
   null; -- Tasks start automatically
end Main;
```

**Why It Works:**

- **Structured**: Breaks down the problem into clear components (producer, consumer, buffer).
- **Synchronization**: Explicitly specifies how to handle buffer conditions (entries, timeouts).
- **Testing**: Includes a main procedure to test the system.

---

### **9.3 Generating a Generic Sorting Algorithm**

**Goal:** Generate a **generic sorting algorithm** (quicksort) for any discrete type.

**❌ Bad Prompt:**

> "Write an Ada sorting function."

**✅ Good Prompt:**

> "Write an **Ada 2022 generic package** for **quicksort** that works for any **discrete type**. The package should:
>
> - Be generic over **`type T is (<>)`** (discrete types).
> - Provide a **`Sort` procedure** that sorts an array of type `T`.
> - Include **Pre/Post conditions** to ensure correctness.
> - Provide an **example instantiation** for `Integer` and a **test case**.
> - Add **comments** explaining the quicksort algorithm."

**LLM Output:**

```ada
with Ada.Containers.Generic_Array_Sort; -- For generic sorting (Ada 2022)

generic
   type T is (<>); -- Discrete type
   type Arr is array(Positive range <>) of T;
package Generic_Quicksort is
   procedure Sort(Array : in out Arr);
end Generic_Quicksort;

package body Generic_Quicksort is
   procedure Swap(I, J : Positive; Array : in out Arr) is
      Temp : T := Array(I);
   begin
      Array(I) := Array(J);
      Array(J) := Temp;
   end Swap;

   function Partition(Lo, Hi : Positive; Array : in out Arr) return Positive is
      Pivot : T := Array(Hi);
      I : Positive := Lo - 1;
   begin
      for J in Lo..Hi - 1 loop
         if Array(J) <= Pivot then
            I := I + 1;
            Swap(I, J, Array);
         end if;
      end loop;
      Swap(I + 1, Hi, Array);
      return I + 1;
   end Partition;

   procedure Quicksort(Lo, Hi : Positive; Array : in out Arr) is
      P : Positive;
   begin
      if Lo < Hi then
         P := Partition(Lo, Hi, Array);
         Quicksort(Lo, P - 1, Array);
         Quicksort(P + 1, Hi, Array);
      end if;
   end Quicksort;

   procedure Sort(Array : in out Arr) is
   begin
      if Array'Length > 0 then
         Quicksort(Array'First, Array'Last, Array);
      end if;
   end Sort;
end Generic_Quicksort;

-- Example instantiation for Integer
package Integer_Quicksort is new Generic_Quicksort(T => Integer, Arr => Integer_Array);

type Integer_Array is array(Positive range <>) of Integer;
```

**Why It Works:**

- **Generic**: Explicitly specifies the generic parameters (`type T is (<>)`).
- **Algorithm**: Specifies the sorting algorithm (quicksort) and its requirements.
- **Testing**: Includes an example instantiation and test case.

---

### **9.4 Debugging a Race Condition**

**Goal:** Identify and fix a **race condition** in LLM-generated Ada code.

**❌ Bad Prompt:**

> "Fix this Ada code."

**✅ Good Prompt:**

> "The following **Ada code** has a **race condition** in the shared counter. Identify the issue, fix it, and explain the changes:
>
> ```ada
> Shared_Counter : Integer := 0;
>
> Task Incrementer1;
> Task body Incrementer1 is
> begin
>    for I in 1..1000 loop
>       Shared_Counter := Shared_Counter + 1;
>    end loop;
> end Incrementer1;
>
> Task Incrementer2;
> Task body Incrementer2 is
> begin
>    for I in 1..1000 loop
>       Shared_Counter := Shared_Counter + 1;
>    end loop;
> end Incrementer2;
> ```
>
> Include:
>
> - The **fixed code** (using a protected object).
> - A **detailed explanation** of the race condition and the fix.
> - **Test cases** to verify the fix."

**LLM Output:**  
**Issue:** The `Shared_Counter` is accessed concurrently by both tasks without synchronization, leading to a **race condition** (corrupted counter value).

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

-- Test case
procedure Test_Counter is
begin
   delay 1.0; -- Wait for tasks to finish
   Put_Line("Final counter value: " & Integer'Image(Counter.Value));
   -- Expected: 2000 (1000 increments per task)
end Test_Counter;
```

**Explanation:**

- **Race Condition**: Both tasks modify `Shared_Counter` without synchronization, leading to **lost updates**.
- **Fix**: Encapsulate the counter in a **protected object** to ensure **mutual exclusion**.
- **Test Case**: Verify the final counter value is **2000** (1000 increments per task).

**Why It Works:**

- **Specific**: Clearly identifies the issue (race condition).
- **Guided**: Asks for a specific fix (protected object) and explanation.
- **Verifiable**: Includes a test case to validate the fix.

---

### **9.5 Explaining a Complex Concept**

**Goal:** Explain the **Ada rendezvous** concept to a beginner.

**❌ Bad Prompt:**

> "Explain rendezvous in Ada."

**✅ Good Prompt:**

> "Explain the **Ada rendezvous** concept to a **beginner**. Include:
>
> - A **definition** of rendezvous.
> - **Syntax and examples** of how to declare and use entries.
> - A **step-by-step breakdown** of how rendezvous works (e.g., caller task, accept statement, synchronization).
> - **Use cases** where rendezvous is applicable (e.g., task synchronization).
> - **Common pitfalls** (e.g., deadlocks, timeouts) and how to avoid them.
> - **Comparison** with other synchronization mechanisms (e.g., protected objects)."

**LLM Output:**

### **Ada Rendezvous: A Beginner's Guide**

**Definition:**  
Rendezvous is a **synchronization mechanism** in Ada where two tasks meet at a specific point to **exchange data or signals**. It ensures that the **caller task** (the one calling an entry) and the **accepting task** (the one with the `accept` statement) **synchronize** their execution.

**Syntax:**

- **Entry Declaration**: Defined in a task specification.
  ```ada
  Task Server is
     Entry Request(Data : Integer); -- Entry declaration
  end Server;
  ```
- **Accept Statement**: Defined in the task body.
  ```ada
  Task body Server is
  begin
     loop
        accept Request(Data : Integer) do -- Accept statement
           -- Process the request
           Put_Line("Received: " & Integer'Image(Data));
        end Request;
     end loop;
  end Server;
  ```
- **Entry Call**: Made by another task.
  ```ada
  Task Client;
  Task body Client is
     My_Server : Server;
  begin
     My_Server.Request(42); -- Entry call (rendezvous occurs here)
  end Client;
  ```

**How It Works:**

1. The **client task** calls an entry (e.g., `My_Server.Request(42)`).
2. The **server task** executes until it reaches the `accept` statement for that entry.
3. The **rendezvous** occurs: the client and server tasks **synchronize** and **execute the accept block** together.
4. After the rendezvous, both tasks **continue execution independently**.

**Use Cases:**

- **Task Synchronization**: Ensure tasks meet at specific points (e.g., a server task processing requests from multiple clients).
- **Data Exchange**: Pass data between tasks in a controlled manner.
- **Event Signaling**: Notify a task when an event occurs (e.g., a sensor reading is ready).

**Common Pitfalls:**

- **Deadlocks**: Circular dependencies between tasks (e.g., Task A waits for Task B, which waits for Task A).
  - **Fix**: Use timeouts (`select` with `delay`) or reorder task interactions.
- **Indefinite Blocking**: A task waits forever for an entry that is never accepted.
  - **Fix**: Use `select` with `delay` or `else` to avoid indefinite blocking.

**Comparison with Protected Objects:**


| Feature             | Rendezvous           | Protected Objects    |
| ------------------- | -------------------- | -------------------- |
| **Synchronization** | Task-to-task         | Data-centric         |
| **Data Exchange**   | Yes (via parameters) | Yes (via operations) |
| **Flexibility**     | High (custom logic)  | High (encapsulation) |
| **Use Case**        | Task coordination    | Shared data access   |


**Why It Works:**

- **Structured**: Breaks down the concept into clear sections (definition, syntax, examples, use cases).
- **Beginner-Friendly**: Uses simple language and step-by-step explanations.
- **Practical**: Includes code examples and common pitfalls.

---

## **10. Best Practices for Prompt Engineering in Ada**

### **10.1 Start with Clear Goals**

- **Do**: Define the **purpose** of the code (e.g., "Implement a thread-safe queue").
- **Don’t**: Use vague prompts like "Write an Ada program."

### **10.2 Provide Context and Constraints**

- **Do**: Specify **Ada version**, **domain requirements**, and **constraints** (e.g., "Use the Ravenscar profile").
- **Don’t**: Assume the LLM knows your project’s context.

### **10.3 Use Examples and Templates**

- **Do**: Include **similar code snippets** or **templates** to guide the LLM.
- **Don’t**: Expect the LLM to infer the structure from scratch.

### **10.4 Specify Ada-Specific Terminology**

- **Do**: Use **Ada terms** (e.g., "task," "protected object," "rendezvous").
- **Don’t**: Use generic terms (e.g., "thread," "mutex") that may confuse the LLM.

### **10.5 Request Explanations and Comments**

- **Do**: Ask the LLM to **explain its reasoning** or **add comments** to the code.
- **Don’t**: Accept uncommented or unexplained code.

### **10.6 Iterate and Refine**

- **Do**: **Test and refine** the LLM’s output iteratively.
- **Don’t**: Assume the first output is perfect.

### **10.7 Validate the Output**

- **Do**: **Compile, test, and review** the generated code.
- **Don’t**: Use unvalidated LLM-generated code in production.

### **10.8 Use Step-by-Step Instructions**

- **Do**: Break complex tasks into **smaller, manageable steps**.
- **Don’t**: Overwhelm the LLM with a single, overly complex prompt.

### **10.9 Leverage Advanced Techniques**

- **Do**: Use **few-shot prompting, chain-of-thought, or role prompting** for complex tasks.
- **Don’t**: Rely solely on basic prompts for intricate problems.

### **10.10 Document Assumptions**

- **Do**: **Explicitly state** assumptions (e.g., "Assume the input array is sorted").
- **Don’t**: Let the LLM make implicit assumptions.

---

## **11. Common Mistakes and How to Avoid Them**

### **11.1 Vague Prompts**

- **Mistake**: Using **overly broad or ambiguous** prompts.
- **Example**: "Write an Ada program."
- **Impact**: LLM generates **generic, low-quality code** that may not meet your needs.
- **Fix**: Be **specific** about the task, requirements, and constraints.

### **11.2 Ignoring Ada’s Syntax**

- **Mistake**: Not accounting for **Ada’s strict syntax** (e.g., missing terminators, incorrect keywords).
- **Example**: "Write a function to sort an array." (LLM may omit `end if` or use `is` instead of `then`.)
- **Impact**: Code **fails to compile** or behaves unpredictably.
- **Fix**: **Explicitly mention syntax requirements** (e.g., "Use `end if` for all `if` statements").

### **11.3 Overlooking Concurrency Issues**

- **Mistake**: Not specifying **synchronization requirements** for concurrent code.
- **Example**: "Write a program with tasks." (LLM may generate code with race conditions.)
- **Impact**: Code **hangs, crashes, or produces incorrect results**.
- **Fix**: **Explicitly guide the LLM** on synchronization (e.g., "Use a protected object for shared data").

### **11.4 Not Specifying Types or Constraints**

- **Mistake**: Omitting **type constraints** or **input validation**.
- **Example**: "Write a function to divide two numbers." (LLM may not handle division by zero.)
- **Impact**: Code **raises runtime errors** (e.g., `Constraint_Error`).
- **Fix**: **Specify constraints** (e.g., "Raise `Constraint_Error` if the divisor is zero").

### **11.5 Using Non-Ada Terminology**

- **Mistake**: Using **generic programming terms** (e.g., "thread," "lock") instead of Ada-specific terms.
- **Example**: "Write a program with threads and locks."
- **Impact**: LLM generates **non-idiomatic Ada code** (e.g., uses `mutex` instead of `protected object`).
- **Fix**: Use **Ada-specific terminology** (e.g., "tasks," "protected objects").

### **11.6 Not Testing the Output**

- **Mistake**: Assuming LLM-generated code **works correctly** without testing.
- **Example**: Using generated code in production without validation.
- **Impact**: **Bugs in production** due to untested code.
- **Fix**: **Always compile, test, and review** LLM-generated code.

### **11.7 Overcomplicating Prompts**

- **Mistake**: Writing **overly complex or verbose** prompts.
- **Example**: A 10-paragraph prompt for a simple function.
- **Impact**: LLM **loses focus** or generates **off-topic** code.
- **Fix**: **Keep prompts concise and focused** on the core task.

### **11.8 Not Iterating**

- **Mistake**: Accepting the **first LLM output** without refinement.
- **Example**: Using the first generated code without reviewing or testing it.
- **Impact**: **Lower-quality code** due to missed optimizations or errors.
- **Fix**: **Iterate and refine** the prompt based on the LLM’s output.

---

## **12. Exercises**

### **Exercise 1: Write a Prompt for a Binary Search Function**

**Task:**  
Write a **prompt** for an LLM to generate an **Ada function** that performs **binary search** on a sorted array of integers. The function should:

- Return the **index** of the target or **-1** if not found.
- Include **Pre/Post conditions** to enforce that the array is sorted.
- Handle **edge cases** (e.g., empty array, target not found).

**Solution Prompt:**

> "Write an **Ada 2022 function** named `Binary_Search` that performs **binary search** on a **sorted array of integers**. The function should:
>
> - Take **`Array : Integer_Array`** and **`Target : Integer`** as inputs.
> - Return the **index** of the target or **-1** if not found.
> - Include **Pre/Post conditions** to enforce that the array is sorted in ascending order.
> - Handle **edge cases** (e.g., empty array, target not found).
> - Add **comments** explaining the binary search algorithm.
> - Provide a **test case** to verify the function."

---

### **Exercise 2: Write a Prompt for a Producer-Consumer System**

**Task:**  
Write a **prompt** for an LLM to generate an **Ada program** that implements a **producer-consumer system** using **tasks and protected objects**. The system should:

- Use a **buffer of size 10** to pass data between tasks.
- Include **1 producer** and **2 consumer tasks**.
- Handle **buffer full/empty** conditions using entries.

**Solution Prompt:**

> "Write an **Ada program** that implements a **producer-consumer system** using **tasks and protected objects**. The system should:
>
> - Use a **protected buffer** of size **10** to pass data between tasks.
> - Include **1 producer task** that adds integers **1..100** to the buffer.
> - Include **2 consumer tasks** that remove and print items from the buffer.
> - Use **entries** (`Add` and `Remove`) to handle **buffer full/empty** conditions.
> - Add **timeouts** (1 second) to avoid deadlocks.
> - Include **comments** explaining the synchronization logic.
> - Provide a **main procedure** to start the tasks and wait for completion."

---

### **Exercise 3: Write a Prompt for a Generic Stack**

**Task:**  
Write a **prompt** for an LLM to generate an **Ada generic package** for a **stack data structure**. The package should:

- Be generic over **`type T is private`**.
- Provide **`Push`, `Pop`, and `Is_Empty`** operations.
- Include **bounds checking** to prevent overflow/underflow.

**Solution Prompt:**

> "Write an **Ada generic package** named `Generic_Stack` that implements a **stack data structure**. The package should:
>
> - Be generic over **`type T is private`**.
> - Provide **`Push`, `Pop`, and `Is_Empty`** operations.
> - Include **bounds checking** to prevent **overflow/underflow**.
> - Raise **`Constraint_Error`** if bounds are violated.
> - Provide an **example instantiation** for `Integer` and a **test case**.
> - Add **comments** explaining the generic parameters and stack operations."

---

### **Exercise 4: Write a Prompt to Debug a Deadlock**

**Task:**  
Write a **prompt** for an LLM to **identify and fix a deadlock** in the following Ada code:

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

**Solution Prompt:**

> "The following **Ada code** has a **deadlock** due to circular dependencies between tasks. Identify the issue, fix it, and explain the changes:
>
> ```ada
> Task Task_A is
>    Entry Wait_For_B;
> end Task_A;
>
> Task Task_B is
>    Entry Wait_For_A;
> end Task_B;
>
> Task body Task_A is
> begin
>    Task_B.Wait_For_A; -- Task_A waits for Task_B
>    accept Wait_For_B; -- Task_B waits for Task_A (deadlock!)
> end Task_A;
>
> Task body Task_B is
> begin
>    Task_A.Wait_For_B; -- Task_B waits for Task_A
>    accept Wait_For_A; -- Task_A waits for Task_B (deadlock!)
> end Task_B;
> ```
>
> Include:
>
> - The **fixed code** (e.g., using timeouts or reordering resource acquisition).
> - A **detailed explanation** of the deadlock and the fix.
> - **Test cases** to verify the fix."

---

### **Exercise 5: Write a Prompt to Explain Protected Objects**

**Task:**  
Write a **prompt** for an LLM to **explain the concept of protected objects** in Ada to a beginner. The explanation should include:

- Definition and purpose.
- Syntax and examples.
- Use cases and common pitfalls.

**Solution Prompt:**

> "Explain the **concept of protected objects** in Ada to a **beginner**. Include:
>
> - A **definition** of protected objects and their purpose (e.g., thread-safe data access).
> - **Syntax and examples** of how to declare and use them (e.g., `protected Buffer is ...`).
> - **Use cases** where protected objects are applicable (e.g., shared data in concurrent programs).
> - **Common pitfalls** (e.g., priority inversion, deadlocks) and how to avoid them.
> - **Comparison** with other synchronization mechanisms (e.g., rendezvous, semaphores).
> - **Best practices** for using protected objects effectively (e.g., keep critical sections short)."

---

## **13. Glossary**


| Term                           | Definition                                                                                                 |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| **Prompt Engineering**         | The process of designing inputs for LLMs to generate high-quality outputs.                                 |
| **LLM (Large Language Model)** | A machine learning model trained on vast text data, capable of generating human-like text, including code. |
| **Ada**                        | A high-level, statically typed programming language designed for safety-critical and real-time systems.    |
| **Task**                       | A concurrent unit of execution in Ada.                                                                     |
| **Protected Object**           | An Ada construct for safe concurrent access to shared data.                                                |
| **Rendezvous**                 | A synchronization mechanism in Ada where tasks meet to exchange data or signals.                           |
| **Entry**                      | A synchronization point in a task, used for rendezvous.                                                    |
| **Generic**                    | A template for creating reusable code that works with different types.                                     |
| **Pre/Post Conditions**        | Contracts that specify the expected state before (`Pre`) and after (`Post`) a subprogram executes.         |
| **Ravenscar Profile**          | A restricted subset of Ada’s tasking model for high-integrity systems (e.g., no dynamic task creation).    |
| **Few-Shot Prompting**         | Providing multiple examples to guide the LLM’s output.                                                     |
| **Chain-of-Thought Prompting** | Asking the LLM to explain its reasoning step-by-step.                                                      |
| **Role Prompting**             | Assigning the LLM a specific role (e.g., "expert Ada developer") to tailor its responses.                  |


---

## **14. References**

- Ada 2022 Reference Manual (ISO/IEC 8652:2022)
- [AdaCore Documentation](https://docs.adacore.com/)
- [Learn Ada Now](https://learn.adacore.com/)
- [Ada Wiki](https://en.wikibooks.org/wiki/Ada_Programming)
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)
- [Lil'Log: Prompt Engineering](https://lilianweng.github.io/lil-log/2023/03/15/prompt-engineering.html)

---

*Last updated: August 2, 2026*