# Ada: **Ada.Text\_IO** – Input and Output

---

## **Overview**

**`Ada.Text_IO`** is Ada’s **standard package** for **text-based input and output (I/O)** operations. It provides a **type-safe, flexible, and portable** way to read from and write to:

- **Standard input/output** (e.g., keyboard, console).
- **Files** (text files on disk).
- **Strings** (in-memory text buffers).

Unlike lower-level I/O packages (e.g., `Ada.Streams`), `Text_IO` is designed for **human-readable text** and includes built-in support for **formatted I/O** of all standard Ada types (e.g., `Integer`, `Float`, `String`, `Boolean`).

---

## **1. Why Use `Ada.Text_IO`?**


| Feature                | Benefit                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Type Safety**        | Compile-time checks for I/O operations (e.g., cannot read a `Float` as an `Integer` without explicit conversion). |
| **Portability**        | Works consistently across platforms (Windows, Linux, embedded systems).                                           |
| **Flexibility**        | Supports **files, standard I/O, and strings** with the same API.                                                  |
| **Formatted I/O**      | Control **width, precision, and alignment** for numeric and string output.                                        |
| **Exception Handling** | Built-in exceptions (e.g., `Data_Error`, `End_Error`) for robust error handling.                                  |
| **Extensibility**      | Define **custom I/O** for user-defined types.                                                                     |


---

## **2. Basic Concepts**

### **Key Types and Objects**


| Type/Object           | Description                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------------- |
| **`File_Type`**       | Represents a **file** or **standard I/O stream** (e.g., `Standard_Input`, `Standard_Output`). |
| **`Standard_Input`**  | Default input stream (e.g., keyboard).                                                        |
| **`Standard_Output`** | Default output stream (e.g., console).                                                        |
| **`Standard_Error`**  | Default error stream (e.g., console for errors).                                              |
| **`File_Mode`**       | Enumeration: `In_File`, `Out_File`, `Append_File`.                                            |
| **`Count`**           | Type for line/column numbers (e.g., `Line_Number`, `Column_Number`).                          |


---

### **File Handling Workflow**

1. **Open** a file (`Open`, `Create`, `Append`).
2. **Read/Write** data (`Put`, `Get`, `Put_Line`, `Get_Line`).
3. **Close** the file (`Close`).

---

## **3. Standard Input/Output**

`Ada.Text_IO` provides **predefined file objects** for standard I/O:

- `Standard_Input` (keyboard).
- `Standard_Output` (console).
- `Standard_Error` (console for errors).

### **Example: Hello World**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Hello_World is
begin
   Put_Line("Hello, World!");
end Hello_World;
```

---

## **4. Basic Output Operations**

### **`Put` and `Put_Line`**

- **`Put`**: Writes text **without a newline**.
- **`Put_Line`**: Writes text **with a newline** at the end.

#### **Syntax**

```ada
procedure Put (Item : String);
procedure Put_Line (Item : String);
```

#### **Example**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Basic_Output is
begin
   Put("Enter your name: ");
   Put_Line("This is a new line.");
   Put("No newline here... ");
   Put_Line("Now a new line.");
end Basic_Output;
```

**Output:**

```
Enter your name: This is a new line.
No newline here... Now a new line.
```

---

### **`New_Line`**

Writes a **newline character** (equivalent to `Put_Line` with no arguments).

```ada
New_Line;       -- Moves to the next line
New_Line(2);    -- Moves down 2 lines
```

---

## **5. Basic Input Operations**

### **`Get` and `Get_Line`**

- **`Get`**: Reads a **single character** or a **value of a specific type** (e.g., `Integer`, `Float`).
- **`Get_Line`**: Reads an **entire line of text** into a `String`.

#### **Syntax**

```ada
procedure Get (Item : out Character);
procedure Get (Item : out String);
procedure Get_Line (Item : out String);
```

#### **Example: Reading Input**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Basic_Input is
   C : Character;
   S : String(1..10);
   Name : String(1..50);
   Length : Integer;
begin
   -- Read a single character
   Put("Enter a character: ");
   Get(C);
   Put_Line("You entered: " & C);

   -- Read a string (stops at whitespace)
   Put("Enter a word: ");
   Get(S);
   Put_Line("You entered: " & S);

   -- Read a line (including spaces)
   Put("Enter your name: ");
   Get_Line(Name, Length);
   Put_Line("Your name is: " & Name(1..Length));
end Basic_Input;
```

> **⚠️ Note**: 
>
> - `Get` for `String` reads until **whitespace** (space, newline, tab).
> - `Get_Line` reads until **newline** and stores the **actual length** in `Length`.

---

## **6. Formatted Output**

`Ada.Text_IO` supports **formatted output** for numeric types, allowing control over:

- **Width**: Minimum field width.
- **Precision**: Number of decimal places (for `Float`).
- **Alignment**: Left/right alignment.

### **`Put` for Numeric Types**

#### **Syntax**

```ada
procedure Put (Item : Integer; Width : Field := Default_Width);
procedure Put (Item : Float; Fore : Field := Default_Fore; Aft : Field := Default_Aft; Exp : Field := Default_Exp);
```

- **`Width`**: Minimum number of characters for the output.
- **`Fore`**: Minimum number of characters **before the decimal point**.
- **`Aft`**: Minimum number of characters **after the decimal point**.
- **`Exp`**: Minimum number of characters for the **exponent** (for scientific notation).

#### **Example: Formatted Numeric Output**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Ada.Float_Text_IO; use Ada.Float_Text_IO;

procedure Formatted_Output is
   I : Integer := 42;
   F : Float := 3.14159;
begin
   -- Integer with width 5 (right-aligned)
   Put("Integer: ");
   Put(I, Width => 5);
   New_Line;

   -- Float with Fore=3, Aft=2
   Put("Float: ");
   Put(F, Fore => 3, Aft => 2, Exp => 0);  -- Exp => 0: no exponent
   New_Line;

   -- Float with scientific notation
   Put("Scientific: ");
   Put(F, Fore => 1, Aft => 0, Exp => 3);
   New_Line;
end Formatted_Output;
```

**Output:**

```
Integer:    42
Float:   3.14
Scientific: 3.1E+00
```

---

### **`Set_Col` and `Set_Line`**

Move the **cursor** to a specific column or line:

```ada
Set_Col(10);   -- Move to column 10
Set_Line(5);   -- Move to line 5
Put("Text");  -- Writes at the new position
```

---

## **7. File I/O**

### **Opening and Closing Files**

#### **`Open`**

Opens a file for reading or writing.

```ada
procedure Open (
   File : in out File_Type;
   Mode : in File_Mode;
   Name : in String;
   Form : in String := "");
```

- **`Mode`**: `In_File` (read), `Out_File` (write), `Append_File` (append).
- **`Name`**: Filename (e.g., `"data.txt"`).
- **`Form`**: Optional (e.g., `"shared=yes"` for shared access).

#### **`Create`**

Creates a new file for writing (fails if file exists).

```ada
procedure Create (
   File : in out File_Type;
   Mode : in File_Mode;
   Name : in String;
   Form : in String := "");
```

#### **`Close`**

Closes a file and flushes buffers.

```ada
procedure Close (File : in out File_Type);
```

#### **`Delete`**

Deletes a file.

```ada
procedure Delete (File : in out File_Type);
```

---

### **Example: Reading from a File**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Read_File is
   File : File_Type;
   Line : String(1..100);
   Length : Integer;
begin
   -- Open the file for reading
   Open(File, In_File, "input.txt");

   -- Read lines until end of file
   loop
      Get_Line(File, Line, Length);
      Put_Line("Read: " & Line(1..Length));
   end loop;

   -- Close the file
   Close(File);

   -- Handle end-of-file exception
   exception
      when End_Error =>
         Put_Line("Reached end of file.");
         Close(File);
end Read_File;
```

---

### **Example: Writing to a File**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Write_File is
   File : File_Type;
begin
   -- Create a new file for writing
   Create(File, Out_File, "output.txt");

   -- Write to the file
   Put_Line(File, "This is line 1.");
   Put_Line(File, "This is line 2.");

   -- Close the file
   Close(File);
end Write_File;
```

---

## **8. File Modes and Positions**

### **File Modes**


| Mode          | Description                                      |
| ------------- | ------------------------------------------------ |
| `In_File`     | Open for **reading**.                            |
| `Out_File`    | Open for **writing** (overwrites existing file). |
| `Append_File` | Open for **appending** (writes at end of file).  |


---

### **File Positioning**

- **`Set_Index`**: Move to a specific **file index** (byte position). These operations are in `Ada.Streams.Stream_IO` and `Ada.Direct_IO`; `Ada.Text_IO` only offers `Col`/`Line`/`Page` and `Set_Col`/`Set_Line`.
- **`Index`**: Get the current **file index**.
- **`Size`**: Get the **size of the file** in bytes.

#### **Example: File Positioning**

```ada
with Ada.Text_IO;
with Ada.Streams.Stream_IO; use Ada.Streams.Stream_IO;  -- Text_IO has no Index/Size

procedure File_Positioning is
   File : File_Type;
   Position : Positive_Count;
begin
   Open(File, In_File, "data.txt");

   -- Get current position
   Position := Index(File);
   Ada.Text_IO.Put_Line("Current position: " & Positive_Count'Image(Position));

   -- Move to position 10
   Set_Index(File, 10);

   -- Get file size
   Ada.Text_IO.Put_Line("File size: " & Count'Image(Size(File)));

   Close(File);
end File_Positioning;
```

---

## **9. Text I/O for Standard Types**

`Ada.Text_IO` provides **overloaded `Put` and `Get` procedures** for all standard types:


| Type          | `Put`                         | `Get`    |
| ------------- | ----------------------------- | -------- |
| `Character`   | `Put(C)`                      | `Get(C)` |
| `String`      | `Put(S)`                      | `Get(S)` |
| `Integer`     | `Put(I, Width => N)`          | `Get(I)` |
| `Float`       | `Put(F, Fore => M, Aft => N)` | `Get(F)` |
| `Boolean`     | `Put(B)`                      | `Get(B)` |
| `Enumeration` | `Put(E)`                      | `Get(E)` |


---

### **Example: I/O for All Standard Types**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;  -- Put for Integer
with Ada.Float_Text_IO; use Ada.Float_Text_IO;      -- Put for Float

procedure IO_For_All_Types is
   C : Character := 'A';
   S : String := "Hello";
   I : Integer := 123;
   F : Float := 3.14;
   B : Boolean := True;
   type Color is (Red, Green, Blue);
   Col : Color := Green;
begin
   -- Character
   Put("Character: ");
   Put(C);
   New_Line;

   -- String
   Put("String: ");
   Put(S);
   New_Line;

   -- Integer
   Put("Integer: ");
   Put(I);
   New_Line;

   -- Float
   Put("Float: ");
   Put(F);
   New_Line;

   -- Boolean
   Put("Boolean: ");
   Put(B'Image);  -- "TRUE" or "FALSE"
   New_Line;

   -- Enumeration
   Put("Color: ");
   Put(Col'Image);  -- "GREEN"
   New_Line;
end IO_For_All_Types;
```

---

## **10. Custom I/O for User-Defined Types**

You can **extend `Ada.Text_IO`** to support **custom types** (e.g., records, private types) by defining **new `Put` and `Get` procedures**.

### **Example: I/O for a `Person` Type**

#### **Step 1: Define the Type**

```ada
type Person is record
   Name : String(1..50);
   Age : Integer;
end record;
```

#### **Step 2: Define `Put` for `Person`**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Put (P : Person) is
begin
   Put("Name: " & P.Name & ", Age: " & Integer'Image(P.Age));
end Put;
```

#### **Step 3: Define `Get` for `Person`**

```ada
procedure Get (P : out Person) is
   Last : Natural;
begin
   Put("Enter name: ");
   P.Name := (others => ' ');
   Get_Line(P.Name, Last);  -- Last receives the number of characters read
   Put("Enter age: ");
   Get(P.Age);
end Get;
```

#### **Step 4: Use Custom I/O**

```ada
procedure Test_Custom_IO is
   P : Person;
begin
   Put("Enter person details:");
   New_Line;
   Get(P);
   Put("Person: ");
   Put(P);
   New_Line;
end Test_Custom_IO;
```

---

## **11. String I/O**

`Ada.Text_IO` also supports **in-memory string buffers** via `Ada.Strings.Text_Buffers` (Ada 2012+). For simpler cases, you can use `String` with `Put`/`Get_Line`:

### **Example: String as a Buffer**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure String_IO is
   S : String(1..100);
   Length : Integer;
begin
   -- Write to a string
   S(1..5) := "Hello";
   Length := 5;

   -- Read from a string (simulated)
   Put_Line("String content: " & S(1..Length));
end String_IO;
```

---

## **12. Exception Handling**

`Ada.Text_IO` defines **exceptions** for error handling:


| Exception          | Description                                                                            |
| ------------------ | -------------------------------------------------------------------------------------- |
| **`Status_Error`** | File is not open or operation is invalid (e.g., reading from an output file).          |
| **`Mode_Error`**   | File mode is incorrect (e.g., writing to a read-only file).                            |
| **`Name_Error`**   | File name is invalid.                                                                  |
| **`Use_Error`**    | File cannot be opened/created (e.g., permission denied).                               |
| **`Device_Error`** | Hardware error (e.g., disk failure).                                                   |
| **`End_Error`**    | Attempt to read past the end of file.                                                  |
| **`Data_Error`**   | Input data does not match the expected type (e.g., reading a `Float` as an `Integer`). |
| **`Layout_Error`** | Formatting error (e.g., invalid width/precision).                                      |


---

### **Example: Handling Exceptions**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Ada.Exceptions; use Ada.Exceptions;

procedure Safe_File_IO is
   File : File_Type;
   Value : Integer;
begin
   Open(File, In_File, "nonexistent.txt");
   Get(File, Value);
   Put_Line("Value: " & Integer'Image(Value));
   Close(File);

   exception
      when Name_Error =>
         Put_Line("Error: File not found.");
      when Data_Error =>
         Put_Line("Error: Invalid data format.");
      when End_Error =>
         Put_Line("Error: Unexpected end of file.");
      when E : others =>
         Put_Line("Error: " & Exception_Message(E));
end Safe_File_IO;
```

---

## **13. Text I/O Attributes**

`Ada.Text_IO` provides **attributes** for files and standard I/O:


| Attribute               | Description                                                        |
| ----------------------- | ------------------------------------------------------------------ |
| **`Is_Open(File)`**     | Returns `True` if the file is open.                                |
| **`Mode(File)`**        | Returns the file mode (`In_File`, `Out_File`, etc.).               |
| **`Name(File)`**        | Returns the filename as a `String`.                                |
| **`Is_Terminal(File)`** | Returns `True` if the file is a terminal (e.g., `Standard_Input`). |


---

### **Example: Checking File Status**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Check_File_Status is
   File : File_Type;
begin
   Open(File, In_File, "data.txt");

   if Is_Open(File) then
      Put_Line("File is open.");
      Put_Line("Mode: " & File_Mode'Image(Mode(File)));
      Put_Line("Name: " & Name(File));
   end if;

   Close(File);
end Check_File_Status;
```

---

## **14. Buffered I/O**

`Ada.Text_IO` uses **buffering** for efficiency. You can control buffering with:

- **`Flush`**: Flush the buffer to the file/device.
- **`Set_Buffer_Size`**: Set the buffer size (Ada 2012+).

#### **Example: Flushing Output**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Buffered_IO is
begin
   Put("This is buffered... ");
   Flush;  -- Force output to appear immediately
   Put_Line("Now visible!");
end Buffered_IO;
```

---

## **15. Localization and Wide Characters**

For **Unicode or wide characters**, use:

- **`Ada.Wide_Text_IO`**: For `Wide_Character` and `Wide_String`.
- **`Ada.Wide_Wide_Text_IO`**: For `Wide_Wide_Character` and `Wide_Wide_String` (full Unicode support).

### **Example: Wide Character I/O**

```ada
-- Compile with -gnatW8 (UTF-8 source and I/O encoding)
with Ada.Wide_Text_IO; use Ada.Wide_Text_IO;

procedure Wide_IO is
   WC : Wide_Character := 'É';
   WS : Wide_String := "Bonjour le monde!";
begin
   Put(WC);
   New_Line;
   Put_Line(WS);
end Wide_IO;
```

---

## **16. Best Practices**

### **✅ Do**

- **Always close files** after use to free resources.
- **Use `Get_Line` for strings** to avoid truncation issues with `Get`.
- **Handle exceptions** (e.g., `End_Error`, `Data_Error`) for robust I/O.
- **Use formatted I/O** (`Width`, `Fore`, `Aft`) for consistent output alignment.
- **Flush output** when debugging or logging in real-time.
- **Use `Standard_Error`** for error messages (separate from `Standard_Output`).

### **❌ Avoid**

- **Assuming input is valid** (always validate or handle `Data_Error`).
- **Hardcoding filenames** (use constants or command-line arguments).
- **Mixing `Put` and `Put_Line`** without clear intent (can lead to messy output).
- **Ignoring file modes** (e.g., trying to write to a read-only file).
- **Using `Get` for `String` without bounds checking** (can cause `Constraint_Error`).

---

## **17. Common Pitfalls**


| Issue                        | Solution                                           |
| ---------------------------- | -------------------------------------------------- |
| **`Data_Error` on input**    | Validate input or use `Get_Line` + manual parsing. |
| **File not found**           | Check `Is_Open` or handle `Name_Error`.            |
| **Buffering delays output**  | Use `Flush` for real-time output.                  |
| **String truncation**        | Use `Get_Line` and track actual length.            |
| **End-of-file not detected** | Use `End_Of_File` function or handle `End_Error`.  |
| **Permission denied**        | Check file permissions or handle `Use_Error`.      |


---

## **18. Example: Complete File I/O Program**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Exceptions; use Ada.Exceptions;

procedure File_Copy is
   Source, Target : File_Type;
   Line : String(1..1000);
   Length : Integer;
begin
   -- Open source file
   Open(Source, In_File, "source.txt");

   -- Create target file
   Create(Target, Out_File, "target.txt");

   -- Copy line by line
   loop
      Get_Line(Source, Line, Length);
      Put_Line(Target, Line(1..Length));
   end loop;

   -- Close files
   Close(Source);
   Close(Target);

   exception
      when End_Error =>
         Close(Source);
         Close(Target);
         Put_Line("Copy completed.");
      when E : others =>
         Close(Source);
         Close(Target);
         Put_Line("Error: " & Exception_Message(E));
end File_Copy;
```

---

## **19. Example: CSV File Parser**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Strings; use Ada.Strings;
with Ada.Strings.Fixed; use Ada.Strings.Fixed;

procedure CSV_Parser is
   File : File_Type;
   Line : String(1..1000);
   Length : Integer;
   Start, End_Pos : Integer;
begin
   Open(File, In_File, "data.csv");

   while not End_Of_File(File) loop
      Get_Line(File, Line, Length);
      Start := 1;

      -- Split line by commas
      loop
         End_Pos := Index(Line(Start..Length), ",");
         if End_Pos = 0 then
            End_Pos := Length + 1;
         end if;

         -- Extract field
         declare
            Field : String := Line(Start..End_Pos - 1);
         begin
            Put_Line("Field: " & Field);
         end;

         Start := End_Pos + 1;
         exit when End_Pos > Length;
      end loop;
   end loop;

   Close(File);
end CSV_Parser;
```

---

## **20. Example: Logging System**

```ada
with Ada.Text_IO; use Ada.Text_IO;

package Logger is
   procedure Log (Message : String);
   procedure Log_Error (Message : String);
end Logger;

package body Logger is
   Log_File : File_Type;

   procedure Log (Message : String) is
   begin
      Open(Log_File, Append_File, "log.txt");
      Put_Line(Log_File, "[INFO] " & Message);
      Close(Log_File);
   end Log;

   procedure Log_Error (Message : String) is
   begin
      Open(Log_File, Append_File, "log.txt");
      Put_Line(Log_File, "[ERROR] " & Message);
      Close(Log_File);
   end Log_Error;
end Logger;

-- Usage
with Logger; use Logger;

procedure Test_Logger is
begin
   Log("Application started.");
   Log_Error("Failed to open file.");
end Test_Logger;
```

---

## **21. Performance Tips**

- **Minimize file opens/closes**: Open a file once, perform all I/O, then close it.
- **Use buffering**: `Ada.Text_IO` buffers by default; avoid manual flushing unless necessary.
- **Preallocate strings**: Use `String(1..N)` with a known maximum size for `Get_Line`.
- **Avoid repeated `Get_Line` calls**: Read large chunks of data at once if possible.

---

## **22. Comparison with Other Languages**


| Feature                | Ada (`Text_IO`)      | C (`stdio.h`)   | C++ (`iostream`)       | Python (`io`)    |
| ---------------------- | -------------------- | --------------- | ---------------------- | ---------------- |
| **Type Safety**        | ✅ Compile-time       | ❌ Runtime       | ⚠️ Partial             | ❌ Runtime        |
| **Formatted I/O**      | ✅ Built-in           | ✅ (`printf`)    | ✅ (`cout <<`)          | ✅ (`f-strings`)  |
| **Exception Handling** | ✅ Built-in           | ❌ Manual checks | ✅ Exceptions           | ✅ Exceptions     |
| **File Handling**      | ✅ Simple API         | ⚠️ Low-level    | ✅ RAII (fstream)       | ✅ Simple API     |
| **Unicode Support**    | ✅ (`Wide_Text_IO`)   | ❌ Limited       | ⚠️ Partial             | ✅ Built-in       |
| **Extensibility**      | ✅ Custom `Put`/`Get` | ❌ No            | ✅ Operator overloading | ✅ Custom methods |


---

## **23. Further Reading**

- [Ada Reference Manual (ARM) - Text\_IO](https://www.ada-auth.org/standards/22rm/html/RM-A-10.html)
- [AdaCore: Text\_IO Documentation](https://docs.adacore.com/live/wave/docs/html/lrm_ugn/html/lrm_ugn/text_io.html)
- [Learn Ada: Input and Output](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#input-and-output)
- [GNAT User’s Guide: Text I/O](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#text-i-o)
- [Ada 95 Rationale: I/O](http://www.ada-auth.org/standards/95rat/html/RAT-14.html)

---

## **24. FAQ**

### **Q: How do I read a file line by line?**

A: Use `Get_Line` in a loop:

```ada
loop
   Get_Line(File, Line, Length);
   -- Process Line(1..Length)
end loop;
```

### **Q: How do I write to a file without overwriting it?**

A: Use `Append_File` mode:

```ada
Open(File, Append_File, "log.txt");
```

### **Q: How do I check if a file exists?**

A: Use `Is_Open` after attempting to open it, or use `Ada.Directories` (Ada 2005+):

```ada
with Ada.Directories; use Ada.Directories;
if Exists("file.txt") then ...
```

### **Q: How do I read a binary file?**

A: Use `Ada.Streams.Stream_IO` instead of `Text_IO`.

### **Q: How do I change the default width for `Put`?**

A: Use the `Default_Width` parameter (Ada 2012+):

```ada
Put(Item, Width => 10);
```

### **Q: How do I suppress trailing spaces in formatted output?**

A: Use `Ada.Text_IO.Set_Output_Format` (Ada 2022+) or manually trim spaces.

### **Q: Can I use `Text_IO` for sockets or pipes?**

A: No. Use `Ada.Streams` or platform-specific libraries for non-file I/O.

---

## **25. Summary**


| Concept                     | Description                                   |
| --------------------------- | --------------------------------------------- |
| **`Put`/`Put_Line`**        | Write text to a file or standard output.      |
| **`Get`/`Get_Line`**        | Read text from a file or standard input.      |
| **`File_Type`**             | Represents a file or I/O stream.              |
| **`Open`/`Create`/`Close`** | Manage file lifecycle.                        |
| **Formatted I/O**           | Control width, precision, and alignment.      |
| **Exceptions**              | Handle errors like `End_Error`, `Data_Error`. |
| **Custom I/O**              | Extend `Text_IO` for user-defined types.      |
| **Wide I/O**                | Use `Wide_Text_IO` for Unicode support.       |


---

> **💬 Discussion**:  
> How do you currently handle I/O in your Ada projects? Are there specific challenges (e.g., file parsing, logging) you’d like to address with `Ada.Text_IO`?