# Debugging Ada with GDB

This guide will walk you through **debugging Ada programs using GDB (GNU Debugger)**. GDB is a powerful tool for debugging Ada applications, allowing you to inspect variables, set breakpoints, and step through your code.

---

## **Prerequisites**

Before you start, ensure you have:

- [**GNAT**](Setting-Up-Ada-with-GNAT) installed (the Ada compiler).
- **GDB** installed on your system.
- An **Ada program** compiled with debug symbols.

---

## **1. Installing GDB**

### **Linux (Debian/Ubuntu)**

```bash
sudo apt install gdb
```

### **Linux (Fedora/RHEL/CentOS)**

```bash
sudo dnf install gdb
```

### **macOS (Using Homebrew)**

```bash
brew install gdb
```

### **Windows**

- If you installed **GNAT Community**, GDB is included. Ensure it is in your `PATH`.
- Alternatively, download GDB from [MinGW](http://www.mingw.org/) or [Cygwin](https://www.cygwin.com/).

---

## **2. Compiling Ada for Debugging**

To debug an Ada program with GDB, you **must compile it with debug symbols**. Use the `-g` flag with `gnatmake`:

```bash
gnatmake -g my_program.adb
```

This generates an executable with debug information (e.g., `my_program` or `my_program.exe` on Windows).

---

## **3. Starting a Debugging Session**

1. **Open a terminal** and navigate to the directory containing your Ada executable.
2. **Launch GDB** with your executable:
  ```bash
   gdb ./my_program
  ```

   On Windows, use the full path if GDB is not in your `PATH`:
3. **GDB will start** and display its prompt:
  ```
   (gdb)
  ```

---

## **4. Basic GDB Commands for Ada**

Here are the most commonly used GDB commands for debugging Ada programs:


| **Command**                              | **Description**                                      |
| ---------------------------------------- | ---------------------------------------------------- |
| `run` or `r`                             | Start the program.                                   |
| `break <location>` or `b <location>`     | Set a breakpoint at a line, function, or file.       |
| `delete <breakpoint_number>`             | Delete a breakpoint.                                 |
| `info breakpoints`                       | List all breakpoints.                                |
| `next` or `n`                            | Execute the next line (step over).                   |
| `step` or `s`                            | Step into a function or block.                       |
| `continue` or `c`                        | Continue execution until the next breakpoint.        |
| `finish`                                 | Run until the current function returns.              |
| `print <expression>` or `p <expression>` | Print the value of an expression.                    |
| `display <expression>`                   | Automatically display an expression after each step. |
| `backtrace` or `bt`                      | Show the call stack.                                 |
| `list` or `l`                            | Display the current source code.                     |
| `quit` or `q`                            | Exit GDB.                                            |
| `help <command>`                         | Get help for a specific command.                     |


---

## **5. Setting Breakpoints**

### **A. Break at a Line Number**

```
(gdb) break my_program.adb:10
```

This sets a breakpoint at line 10 in `my_program.adb`.

### **B. Break at a Function/Procedure**

```
(gdb) break my_procedure
```

This sets a breakpoint at the start of `my_procedure`.

### **C. Break at a File**

```
(gdb) break my_package.ads:42
```

This sets a breakpoint at line 42 in `my_package.ads`.

### **D. Conditional Breakpoints**

```
(gdb) break my_program.adb:15 if X = 42
```

This sets a breakpoint at line 15 in `my_program.adb` only if the variable `X` equals 42.

---

## **6. Inspecting Variables and Expressions**

### **A. Print a Variable**

```
(gdb) print my_variable
```

### **B. Print a Complex Expression**

```
(gdb) print my_array(1).field
```

### **C. Display a Variable Automatically**

```
(gdb) display my_variable
```

This will print `my_variable` after every step.

### **D. Undisplay a Variable**

```
(gdb) undisplay <display_number>
```

---

## **7. Stepping Through Code**

### **A. Step Over**

```
(gdb) next
```

Executes the current line and moves to the next one, **without stepping into functions**.

### **B. Step Into**

```
(gdb) step
```

Steps into the next function or block.

### **C. Continue Execution**

```
(gdb) continue
```

Continues execution until the next breakpoint.

### **D. Finish Current Function**

```
(gdb) finish
```

Runs until the current function returns.

---

## **8. Debugging Ada-Specific Features**

### **A. Debugging Tasks (Concurrency)**

Ada’s tasking model can be debugged using GDB’s thread commands:


| **Command**                 | **Description**                         |
| --------------------------- | --------------------------------------- |
| `info threads`              | List all threads (including Ada tasks). |
| `thread <thread_id>`        | Switch to a specific thread.            |
| `break <task_name>.<entry>` | Set a breakpoint at a task entry.       |


Example:

```
(gdb) info threads
  Id   Target Id         Frame
  1    Thread 0x7ffff7da6740 (LWP 1234) 0x00007ffff7f5a410 in __libc_start_main ()
* 2    Thread 0x7ffff6ffd700 (LWP 1235) my_task () at my_tasks.adb:20
```

### **B. Debugging Exceptions**

Set a breakpoint for Ada exceptions:

```
(gdb) catch exception
```

This stops execution when an exception is raised.

---

## **9. Debugging Multi-File Projects**

If your project spans multiple files:

1. **Compile all files with debug symbols:**
  ```bash
   gnatmake -g my_main.adb my_package.adb
  ```
2. **Start GDB with the main executable:**
  ```bash
   gdb ./my_main
  ```
3. **Set breakpoints in any file:**
  ```
   (gdb) break my_package.adb:25
  ```
4. **Use `list` to view source code from any file:**
  ```
   (gdb) list my_package.adb:20,30
  ```

---

## **10. Using GDB with VSCode**

If you’re using [**VSCode with the CodeLLDB extension**](Ada-in-VSCode:-Extensions-and-Setup), you can debug Ada programs visually:

1. **Create a `launch.json` file** for GDB:
  ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "name": "Debug Ada with GDB",
         "type": "cppdbg",
         "request": "launch",
         "program": "${workspaceFolder}/my_program",
         "args": [],
         "stopAtEntry": false,
         "cwd": "${workspaceFolder}",
         "environment": [],
         "externalConsole": false,
         "MIMode": "gdb",
         "setupCommands": [
           {
             "description": "Enable pretty-printing for gdb",
             "text": "-enable-pretty-printing",
             "ignoreFailures": true
           }
         ]
       }
     ]
   }
  ```
2. **Set breakpoints** in the VSCode editor by clicking to the left of line numbers.
3. **Start debugging** by pressing `F5`.

---

## **11. Troubleshooting**


| **Issue**                         | **Solution**                                                                                  |
| --------------------------------- | --------------------------------------------------------------------------------------------- |
| `No symbol table loaded`          | Ensure your program is compiled with `-g`.                                                    |
| `Breakpoint not found`            | Check that the file and line number exist and are compiled with debug symbols.                |
| `GDB not recognizing Ada symbols` | Use `gnatmake -g` and ensure you’re using a recent version of GDB.                            |
| `Cannot find source file`         | Ensure the source file is in the same directory as the executable or use `dir <path>` in GDB. |
| `Debugging tasks not working`     | Use `info threads` to list tasks and `thread <id>` to switch between them.                    |


---

## **12. Useful Resources**

- [**GDB Documentation**](https://www.gnu.org/software/gdb/documentation/): Official GDB manual.
- [**GNAT User’s Guide: Debugging**](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/debugging.html): Ada-specific debugging tips.
- [**Debugging with GDB and Ada (Adacore)**](https://www.adacore.com/uploads/presentations/debugging%20with%20gdb%20and%20ada.pdf): Presentation on debugging Ada.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!