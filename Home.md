# Ada Language Guide

> *A comprehensive guide to the Ada programming language, designed for both beginners and experienced developers. This guide covers syntax, standard libraries, concurrency, and best practices—with a focus on writing LLM-friendly Ada code.*

---

## 🌟 **Welcome to the Ada Language Guide**

Ada is a **high-level, statically typed, and structured programming language** designed for **safety, reliability, and maintainability**. It is widely used in systems where correctness is critical, such as aviation, defense, healthcare, and transportation.

This guide aims to:

- Introduce Ada’s **core features** and **unique strengths**.
- Provide **practical examples** for common tasks.
- Highlight **LLM-friendly patterns** to help Large Language Models generate better Ada code.
- Share **best practices** for writing robust, maintainable Ada programs.

---

## 📚 **Guide Overview**


| **Section**                                          | **Description**                                                                              | **Target Audience**                |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------- |
| [Introduction to Ada](#-introduction-to-ada)         | Learn what Ada is, its history, and why it’s used in critical systems.                       | Beginners, General Audience        |
| [Syntax Overview](#-syntax-overview)                 | Core syntax rules, structures, and conventions.                                              | Beginners, Intermediate Developers |
| [LLM-Friendly Ada](#-llm-friendly-ada)               | Tips and best practices for writing Ada code that LLMs can generate and understand reliably. | LLM Users, Developers              |
| [Standard Library](#-standard-library)               | Overview of Ada’s built-in packages for I/O, strings, containers, and more.                  | Intermediate Developers            |
| [Tasking and Concurrency](#-tasking-and-concurrency) | Explore Ada’s powerful concurrency model with tasks, protected objects, and synchronization. | Advanced Developers                |
| [Common Pitfalls](#-common-pitfalls)                 | Avoid common mistakes and debug effectively.                                                 | All Developers                     |
| [Examples](#-examples)                               | Runnable, practical examples covering core features and use cases.                           | All Levels                         |


---

## 🎯 **Introduction to Ada**

Ada was designed in the late 1970s by a team led by Jean Ichbiah at CII Honeywell Bull (France). It was named after **Ada Lovelace**, the 19th-century mathematician and early computer programmer.

### **Why Learn Ada?**

- **Safety:** Built-in features prevent common errors (e.g., type mismatches, array bounds violations).
- **Reliability:** Designed for mission-critical systems where failures are unacceptable.
- **Maintainability:** Readable syntax and modular design make it easy to maintain and extend.
- **Concurrency:** Native support for parallel and real-time programming.

### **Key Features**

- **Strong Typing:** Catches errors at compile-time.
- **Contracts:** Preconditions, postconditions, and invariants ensure code behaves as expected.
- **Exception Handling:** Robust mechanisms to manage runtime errors gracefully.
- **Tasking:** Built-in support for concurrent programming.

### **Industry Adoption**

Ada is used in:

- **Aviation:** Airbus A380, Boeing 777, and avionics systems.
- **Defense:** U.S. Department of Defense (DoD) systems, radar, and military applications.
- **Space:** European Space Agency (ESA), NASA, and satellite systems.
- **Healthcare:** Medical devices and systems where reliability is critical.
- **Transportation:** Railway signaling and automotive systems.

**📖 [Read More →](Introduction-to-Ada)**

---

## 📜 **Syntax Overview**

Ada’s syntax is designed for **clarity, safety, and readability**. This section covers:

- **Basic Structure:** Declarations, statements, and blocks.
- **Identifiers and Reserved Words:** Naming rules and keywords.
- **Declarations:** Variables, types, and subprograms.
- **Control Structures:** `if`, `case`, `loop`, and `while`.
- **Subprograms:** Procedures, functions, and parameter modes.
- **Packages:** Modularization and encapsulation.

### **Key Syntax Rules**

- **Semicolons:** Every statement must end with `;`.
- **`end` Labels:** Every `begin`, `loop`, `if`, or `case` must have a matching `end` label.
- **`with` Clauses:** Explicitly import packages (e.g., `with Ada.Text_IO;`).
- **Case Insensitivity:** Ada is case-insensitive (e.g., `Put_Line` = `put_line`).

**📖 [Read More →](Syntax-Overview)**

---

## 🤖 **LLM-Friendly Ada**

Large Language Models (LLMs) often struggle with Ada’s **strict syntax** and **unique features**. This section provides:

- **Common Challenges:** Missing `with` clauses, incorrect `end` labels, type mismatches.
- **Best Practices:** Explicit declarations, descriptive naming, and comments.
- **Checklists:** Validate LLM-generated Ada code.
- **Prompting Tips:** How to get better Ada code from LLMs.

### **Key Tips for LLMs**

- **Always Include `with` Clauses:** LLMs often forget to import packages.
- **Initialize All Variables:** Ada does not automatically initialize variables.
- **Use Named Parameters:** Improves clarity in function calls.
- **Handle Exceptions:** Use `exception` blocks to manage errors.
- **Avoid Overloading:** LLMs struggle with overloaded subprograms.

**📖 [Read More →](LLM-Friendly-Ada)**

---

## 📚 **Standard Library**

Ada’s **Standard Library** provides a rich set of built-in packages for:

- **Input/Output (I/O):** `Ada.Text_IO`, `Ada.Integer_Text_IO`, `Ada.Float_Text_IO`.
- **String Manipulation:** `Ada.Strings.Fixed`, `Ada.Strings.Unbounded`.
- **Numeric Operations:** `Ada.Numerics`, `Ada.Numerics.Discrete_Random`.
- **Containers:** `Ada.Containers.Vectors`, `Ada.Containers.Hashed_Maps`.
- **Calendar and Time:** `Ada.Calendar`, `Ada.Calendar.Formatting`.

### **Key Packages**


| **Package**              | **Purpose**                  | **Example Usage**    |
| ------------------------ | ---------------------------- | -------------------- |
| `Ada.Text_IO`            | Text I/O (e.g., `Put_Line`)  | `Put_Line("Hello");` |
| `Ada.Containers.Vectors` | Dynamic arrays               | `V.Append(42);`      |
| `Ada.Calendar`           | Calendar and time operations | `Now := Clock;`      |


**📖 [Read More →](Standard-Library)**

---

## ⚡ **Tasking and Concurrency**

Ada’s **tasking model** is one of its most powerful features, enabling **safe, concurrent, and parallel** programming. This section covers:

- **Tasks:** Concurrent units of execution.
- **Entries and Accept Statements:** Synchronization points for task communication.
- **Protected Objects:** Thread-safe shared data.
- **Real-World Examples:** Producer-consumer pattern, parallel computation.

### **Key Concepts**

- **Task:** A concurrent unit (similar to a thread).
- **Entry:** A synchronization point for communication between tasks.
- **Rendezvous:** A synchronized interaction between two tasks.
- **Protected Object:** A shared data structure with synchronized access.

**📖 [Read More →](Tasking-and-Concurrency)**

---

## ⚠️ **Common Pitfalls**

Ada’s strict rules can lead to subtle mistakes. This section highlights:

- **Syntax Pitfalls:** Missing semicolons, `end` labels, or `with` clauses.
- **Type-Related Pitfalls:** Type mismatches, uninitialized variables, range violations.
- **Tasking Pitfalls:** Missing task bodies, deadlocks, race conditions.
- **I/O Pitfalls:** Missing `with` clauses, unhandled exceptions.
- **LLM-Specific Pitfalls:** Default initialization, omitting `end` labels.

### **Debugging Tips**

- **Compile Frequently:** Ada’s strong typing catches many errors at compile-time.
- **Use `-gnatw`:** Enable extra warnings with GNAT.
- **Check Array Bounds:** Use `A'Length`, `A'First`, and `A'Last`.
- **Handle Exceptions:** Wrap risky operations in `exception` blocks.

**📖 [Read More →](Common-Pitfalls)**

---

## 💡 **Examples**

This section provides **runnable, practical examples** covering:

- **Basic Examples:** Hello World, user input, arithmetic, control structures.
- **Subprograms and Packages:** Procedures, functions, generics.
- **Standard Library:** Strings, vectors, calendar, random numbers.
- **Tasking and Concurrency:** Simple tasks, task communication, protected objects.
- **LLM-Friendly Examples:** Commented, explicit versions of key examples.

### **How to Use the Examples**

1. Copy the code into a file with the `.adb` extension.
2. Compile and run using GNAT:
  ```bash
   gnatmake example.adb && ./example
  ```
3. Experiment by modifying the code.

**📖 [Read More →](Examples)**

---

## 🚀 **Quick Start**

### **1. Install Ada**

- **GNAT (Recommended):**
  ```bash
  # Ubuntu/Debian
  sudo apt-get install gnat
  
  # macOS (using Homebrew)
  brew install gnat
  ```
- **Verify Installation:**
  ```bash
  gnat --version
  ```

### **2. Write Your First Ada Program**

Save this as `hello.adb`:

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Hello is
begin
   Put_Line("Hello, Ada!");
end Hello;
```

- **Compile and Run:**
  ```bash
  gnatmake hello.adb
  ./hello
  ```

### **3. Learn the Basics**

- **Syntax:** Ada uses `;` to end statements and `end` to close blocks.
- **Case Insensitivity:** Ada is case-insensitive (e.g., `Put_Line` = `put_line`).
- **Comments:** Use `--` for single-line comments.

---

## 🤝 **Contributing**

This guide is a **community effort**. You can contribute by:

- **Editing Pages:** Improve existing content or add new examples.
- **Opening Pull Requests:** Submit changes to the [GitHub repository](https://github.com/RobertBoettcher/ada-language-guide).
- **Reporting Issues:** Open an issue for bugs or suggestions.

**📖 [Contribute on GitHub](https://github.com/RobertBoettcher/ada-language-guide)**

---

## 📢 **Feedback and Support**

Found a mistake or have questions?

- **Edit this page** directly (if you have access).
- **Open a Pull Request** on [GitHub](https://github.com/RobertBoettcher/ada-language-guide/pulls).
- **Ask for help** in the Ada community (e.g., [comp.lang.ada](https://groups.google.com/g/comp.lang.ada), [AdaCore forums](https://forums.adacore.com/)).

---

> *"Ada: Where correctness is not an afterthought—it’s the foundation."*