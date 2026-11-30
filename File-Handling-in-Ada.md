# File Handling in Ada

File handling in Ada is **type-safe, robust, and explicit**, making it ideal for applications where **reliability and correctness** are critical. Ada provides several packages for working with files, including **text files, binary files, and direct-access files**. This guide covers the **key concepts, packages, and best practices** for file handling in Ada.

---

## **1. Overview of File Handling in Ada**

Ada treats files as **sequential or direct-access** collections of data, with strong typing to ensure **type safety** and **error handling**. The primary packages for file handling are:


| **Package**                 | **Purpose**          | **Description**                                                          |
| --------------------------- | -------------------- | ------------------------------------------------------------------------ |
| **`Ada.Text_IO`**           | Text file I/O        | Reading and writing **text files** (human-readable).                     |
| **`Ada.Sequential_IO`**     | Sequential file I/O  | Reading and writing **binary files** sequentially.                       |
| **`Ada.Direct_IO`**         | Direct file I/O      | Reading and writing **binary files** with direct access (random access). |
| **`Ada.Streams.Stream_IO`** | Stream I/O           | Low-level **stream-based I/O** for custom file handling.                 |
| **`Ada.Directories`**       | Directory operations | Managing **directories and files** (e.g., create, delete, rename).       |


---

## **2. Text File I/O with `Ada.Text_IO`**

`Ada.Text_IO` is the most commonly used package for **reading and writing text files**. It provides procedures for **opening, closing, reading, and writing** files in a **human-readable format**.

### **A. Key Types and Procedures**


| **Type/Procedure**     | **Description**                                 |
| ---------------------- | ----------------------------------------------- |
| **`File_Type`**        | Represents a **file object**.                   |
| **`Open`**             | Opens a file for reading or writing.            |
| **`Close`**            | Closes a file.                                  |
| **`Create`**           | Creates a new file for writing.                 |
| **`Put` / `Put_Line`** | Writes a string to a file.                      |
| **`Get` / `Get_Line`** | Reads a string from a file.                     |
| **`New_Line`**         | Writes a newline to a file.                     |
| **`End_Of_File`**      | Checks if the end of the file has been reached. |


---

### **B. Reading from a Text File**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Read_File is
   File   : File_Type;
   Line   : String(1..256);
   Length : Integer;
begin
   -- Open the file for reading
   Open (File => File, Mode => In_File, Name => "example.txt");

   -- Read the file line by line
   loop
      Get_Line (File => File, Item => Line, Last => Length);
      exit when End_Of_File (File);
      Put_Line ("Read line: " & Line(1..Length));
   end loop;

   -- Close the file
   Close (File);
end Read_File;
```

---

### **C. Writing to a Text File**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Write_File is
   File : File_Type;
begin
   -- Create or overwrite the file
   Create (File => File, Mode => Out_File, Name => "output.txt");

   -- Write lines to the file
   Put_Line (File, "Hello, Ada!");
   Put_Line (File, "This is a text file.");

   -- Close the file
   Close (File);
end Write_File;
```

---

### **D. Appending to a Text File**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Append_File is
   File : File_Type;
begin
   -- Open the file in append mode
   Open (File => File, Mode => Append_File, Name => "output.txt");

   -- Append a line to the file
   Put_Line (File, "This line is appended.");

   -- Close the file
   Close (File);
end Append_File;
```

---

## **3. Sequential File I/O with `Ada.Sequential_IO`**

`Ada.Sequential_IO` is used for **reading and writing binary files sequentially**. Unlike text files, binary files store data in its **raw format** (e.g., integers, records).

### **A. Key Types and Procedures**


| **Type/Procedure** | **Description**                                   |
| ------------------ | ------------------------------------------------- |
| **`File_Type`**    | Represents a **file object** for a specific type. |
| **`Open`**         | Opens a file for reading or writing.              |
| **`Close`**        | Closes a file.                                    |
| **`Create`**       | Creates a new file for writing.                   |
| **`Read`**         | Reads a value from a file.                        |
| **`Write`**        | Writes a value to a file.                         |
| **`End_Of_File`**  | Checks if the end of the file has been reached.   |


---

### **B. Reading from a Sequential File**

```ada
with Ada.Sequential_IO;
with Ada.Text_IO;

procedure Read_Sequential_File is
   -- Define a file type for integers
   package Int_IO is new Ada.Sequential_IO (Integer);
   use Int_IO;

   File   : File_Type;
   Value  : Integer;
begin
   -- Open the file for reading
   Open (File => File, Mode => In_File, Name => "integers.bin");

   -- Read integers from the file
   while not End_Of_File (File) loop  -- test before reading
      Read (File => File, Item => Value);
      Ada.Text_IO.Put_Line ("Read integer: " & Integer'Image (Value));
   end loop;

   -- Close the file
   Close (File);
end Read_Sequential_File;
```

---

### **C. Writing to a Sequential File**

```ada
with Ada.Sequential_IO;

procedure Write_Sequential_File is
   -- Define a file type for integers
   package Int_IO is new Ada.Sequential_IO (Integer);
   use Int_IO;

   File : File_Type;
begin
   -- Create a new file for writing
   Create (File => File, Name => "integers.bin");

   -- Write integers to the file
   Write (File => File, Item => 42);
   Write (File => File, Item => 100);
   Write (File => File, Item => -5);

   -- Close the file
   Close (File);
end Write_Sequential_File;
```

---

## **4. Direct File I/O with `Ada.Direct_IO`**

`Ada.Direct_IO` allows **random access** to binary files. This is useful for **updating specific records** in a file without reading or writing the entire file.

### **A. Key Types and Procedures**


| **Type/Procedure** | **Description**                                     |
| ------------------ | --------------------------------------------------- |
| **`File_Type`**    | Represents a **file object** for a specific type.   |
| **`Open`**         | Opens a file for reading or writing.                |
| **`Close`**        | Closes a file.                                      |
| **`Create`**       | Creates a new file for writing.                     |
| **`Read`**         | Reads a value from a specific position in the file. |
| **`Write`**        | Writes a value to a specific position in the file.  |
| **`Set_Index`**    | Sets the current position in the file.              |
| **`Index`**        | Returns the current position in the file.           |
| **`Size`**         | Returns the size of the file in elements.           |


---

### **B. Reading from a Direct-Access File**

```ada
with Ada.Direct_IO;
with Ada.Text_IO;

procedure Read_Direct_File is
   -- Define a file type for integers
   package Int_IO is new Ada.Direct_IO (Integer);
   use Int_IO;

   File   : File_Type;
   Value  : Integer;
begin
   -- Open the file for reading
   Open (File => File, Mode => In_File, Name => "integers_direct.bin");

   -- Read the 3rd integer from the file
   Set_Index (File => File, To => 3);
   Read (File => File, Item => Value);
   Ada.Text_IO.Put_Line ("Read integer at position 3: " & Integer'Image (Value));

   -- Close the file
   Close (File);
end Read_Direct_File;
```

---

### **C. Writing to a Direct-Access File**

```ada
with Ada.Direct_IO;

procedure Write_Direct_File is
   -- Define a file type for integers
   package Int_IO is new Ada.Direct_IO (Integer);
   use Int_IO;

   File : File_Type;
begin
   -- Create a new file for writing
   Create (File => File, Name => "integers_direct.bin");

   -- Write integers to specific positions
   Write (File => File, Item => 42, To => 1);
   Write (File => File, Item => 100, To => 2);
   Write (File => File, Item => -5, To => 3);

   -- Close the file
   Close (File);
end Write_Direct_File;
```

---

## **5. Stream I/O with `Ada.Streams.Stream_IO`**

`Ada.Streams.Stream_IO` provides **low-level stream-based I/O** for reading and writing raw bytes. This is useful for **custom file formats, network protocols, or binary data manipulation**.

### **A. Key Types and Procedures**


| **Type/Procedure**  | **Description**                             |
| ------------------- | ------------------------------------------- |
| **`Stream_Access`** | A pointer to a stream.                      |
| **`Stream`**        | A type representing a stream.               |
| **`Open`**          | Opens a file for reading or writing.        |
| **`Close`**         | Closes a file.                              |
| **`Create`**        | Creates a new file for writing.             |
| **`Read`**          | Reads raw bytes from a stream.              |
| **`Write`**         | Writes raw bytes to a stream.               |
| **`Set_Index`**     | Sets the current position in the stream.    |
| **`Index`**         | Returns the current position in the stream. |


---

### **B. Reading from a Stream**

```ada
with Ada.Streams.Stream_IO; use Ada.Streams;
with Ada.Text_IO; use Ada.Text_IO;

procedure Read_Stream is
   File   : Stream_IO.File_Type;
   Stream : Stream_IO.Stream_Access;
   Buffer : Stream_Element_Array (1..10);
   Last   : Stream_Element_Offset;
begin
   -- Open the file for reading
   Stream_IO.Open (File => File, Mode => Stream_IO.In_File, Name => "data.bin");
   Stream := Stream_IO.Stream (File);  -- only after the file is open

   -- Read up to 10 bytes from the file
   Read (Stream.all, Buffer, Last);
   Put_Line ("Read " & Stream_Element_Offset'Image (Last) & " bytes.");

   -- Close the file
   Stream_IO.Close (File);
end Read_Stream;
```

---

### **C. Writing to a Stream**

```ada
with Ada.Streams.Stream_IO; use Ada.Streams;

procedure Write_Stream is
   File   : Stream_IO.File_Type;
   Stream : Stream_IO.Stream_Access;
   Buffer : constant Stream_Element_Array := (65, 66); -- "AB" in ASCII
begin
   -- Create a new file for writing
   Stream_IO.Create (File => File, Name => "data.bin");
   Stream := Stream_IO.Stream (File);  -- only after the file is open

   -- Write the buffer to the file
   Stream_Element_Array'Write (Stream, Buffer);

   -- Close the file
   Stream_IO.Close (File);
end Write_Stream;
```

---

## **6. Directory Operations with `Ada.Directories`**

`Ada.Directories` provides procedures for **managing directories and files**, such as **creating, deleting, and renaming** files and directories.

### **A. Key Procedures**


| **Procedure**                         | **Description**                               |
| ------------------------------------- | --------------------------------------------- |
| **`Create_Directory`**                | Creates a new directory.                      |
| **`Delete_Directory`**                | Deletes an empty directory.                   |
| **`Delete_File`**                     | Deletes a file.                               |
| **`Rename`**                          | Renames a file or directory.                  |
| **`Exists`**                          | Checks if a file or directory exists.         |
| **`Size`**                            | Returns the size of a file in bytes.          |
| **`Modification_Time`**               | Returns the last modification time of a file. |
| **`Start_Search` / `Get_Next_Entry`** | Searches for files in a directory.            |


---

### **B. Example: Directory Operations**

```ada
with Ada.Directories; use Ada.Directories;
with Ada.Text_IO; use Ada.Text_IO;

procedure Directory_Operations is
   Dir_Name : constant String := "my_directory";
   File_Name : constant String := "my_directory/file.txt";
begin
   -- Create a directory
   Create_Directory (Dir_Name);

   -- Check if the directory exists
   if Exists (Dir_Name) then
      Put_Line ("Directory created successfully.");
   end if;

   -- Create a file in the directory
   declare
      File : Ada.Text_IO.File_Type;
   begin
      Ada.Text_IO.Create (File => File, Name => File_Name);
      Ada.Text_IO.Put_Line (File, "Hello from Ada!");
      Ada.Text_IO.Close (File);
   end;

   -- Rename the file
   Rename (Old_Name => File_Name, New_Name => "my_directory/renamed_file.txt");

   -- Delete the file
   Delete_File ("my_directory/renamed_file.txt");

   -- Delete the directory
   Delete_Directory (Dir_Name);
end Directory_Operations;
```

---

### **C. Example: Listing Files in a Directory**

```ada
with Ada.Directories; use Ada.Directories;
with Ada.Text_IO; use Ada.Text_IO;

procedure List_Files is
   Search : Search_Type;
   Dir_Entry : Directory_Entry_Type;
begin
   -- Start searching in the current directory
   Start_Search (Search => Search, Directory => ".", Pattern => "*.txt");

   -- Iterate through the files
   while More_Entries (Search) loop
      Get_Next_Entry (Search => Search, Directory_Entry => Dir_Entry);
      Put_Line (Full_Name (Dir_Entry));
   end loop;

   -- End the search
   End_Search (Search);
end List_Files;
```

---

## **7. Error Handling in File Operations**

Ada provides **exceptions** for handling file-related errors. The most common exceptions are defined in the `Ada.IO_Exceptions` package.

### **A. Common File Exceptions**


| **Exception**      | **Description**                                                                      |
| ------------------ | ------------------------------------------------------------------------------------ |
| **`Name_Error`**   | Raised when a file **does not exist** or the name is invalid.                        |
| **`Use_Error`**    | Raised when a file **cannot be opened** (e.g., permission denied).                   |
| **`Device_Error`** | Raised for **hardware-related errors** (e.g., disk full).                            |
| **`End_Error`**    | Raised when attempting to **read past the end of a file**.                           |
| **`Data_Error`**   | Raised when the **data format is invalid** (e.g., reading a string into an integer). |
| **`Mode_Error`**   | Raised when the **file mode is incorrect** (e.g., writing to a read-only file).      |


---

### **B. Handling File Exceptions**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.IO_Exceptions;  -- (Ada.Text_IO already renames its exceptions)

procedure Safe_File_Operations is
   File : File_Type;
begin
   -- Try to open the file
   begin
      Open (File => File, Mode => In_File, Name => "nonexistent.txt");
   exception
      when Name_Error =>
         Put_Line ("Error: File does not exist.");
      when Use_Error =>
         Put_Line ("Error: Permission denied.");
      when others =>
         Put_Line ("Error: Unknown file error.");
   end;

   -- Close the file if it was opened
   if Is_Open (File) then
      Close (File);
   end if;
end Safe_File_Operations;
```

---

## **8. Working with Custom File Types**

Ada allows you to define **custom file types** for your own data structures. This is useful for **storing and retrieving complex data** (e.g., records, arrays).

### **A. Example: Custom File Type for a Record**

```ada
with Ada.Direct_IO;
with Ada.Text_IO;

procedure Custom_File_Type is
   -- Define a custom type
   type Person is record
      ID      : Integer;
      Name    : String(1..50);
      Age     : Integer;
   end record;

   -- Define a file type for the custom type
   package Person_IO is new Ada.Direct_IO (Person);
   use Person_IO;

   File   : File_Type;
   Person1 : Person := (ID => 1, Name => "Alice" & [6 .. 50 => ' '], Age => 30);  -- pad to 50
   Person2 : Person;
begin
   -- Create a file for the custom type
   Create (File => File, Name => "people.bin");

   -- Write a person to the file
   Write (File => File, Item => Person1, To => 1);

   -- Read the person back from the file
   Set_Index (File => File, To => 1);
   Read (File => File, Item => Person2);

   Ada.Text_IO.Put_Line ("Read person: ID=" & Integer'Image (Person2.ID) & 
            ", Name=" & Person2.Name & 
            ", Age=" & Integer'Image (Person2.Age));

   -- Close the file
   Close (File);
end Custom_File_Type;
```

---

## **9. Best Practices for File Handling in Ada**

1. **Always Close Files**: Use `Close` to release system resources. Ada does **not** close files automatically when a block ends, so close them explicitly (also in exception handlers).
  ```ada
   declare
      File : Ada.Text_IO.File_Type;
   begin
      Open (File, In_File, "example.txt");
      -- Use the file
      Close (File);  -- files are NOT closed automatically at the end of a block
   end;
  ```
2. **Handle Exceptions**: Use `exception` blocks to handle file-related errors gracefully.
3. **Use `End_Of_File` for Reading**: Always check for the end of the file when reading to avoid infinite loops.
4. **Prefer `Ada.Text_IO` for Text Files**: Use `Ada.Text_IO` for human-readable files and `Ada.Sequential_IO` or `Ada.Direct_IO` for binary files.
5. **Use `Ada.Directories` for File Management**: For operations like creating, deleting, or listing files, use `Ada.Directories`.
6. **Validate File Paths**: Ensure file paths are valid and accessible before performing operations.
7. **Use Binary Files for Structured Data**: For structured data (e.g., records, arrays), use `Ada.Sequential_IO` or `Ada.Direct_IO` for better performance and type safety.

---

## **10. Example: CSV File Parser**

Below is an example of reading and parsing a **CSV file** in Ada:

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure CSV_Parser is
   File   : File_Type;
   Line   : String(1..1024);
   Length : Integer;
   Column : Integer;
   Value  : String(1..100);
   Value_Length : Integer;
begin
   -- Open the CSV file
   Open (File => File, Mode => In_File, Name => "data.csv");

   -- Read the file line by line
   while not End_Of_File (File) loop
      Get_Line (File => File, Item => Line, Last => Length);

      -- Parse each line (comma-separated values)
      Column := 1;
      Value_Length := 0;
      for I in 1 .. Length loop
         if Line(I) = ',' then
            Put_Line ("Column " & Integer'Image (Column) & ": " & Value(1..Value_Length));
            Column := Column + 1;
            Value_Length := 0;
         else
            Value_Length := Value_Length + 1;
            Value(Value_Length) := Line(I);
         end if;
      end loop;
      
      -- Print the last column
      Put_Line ("Column " & Integer'Image (Column) & ": " & Value(1..Value_Length));
   end loop;

   -- Close the file
   Close (File);
end CSV_Parser;
```

---

## **11. Example: Binary File Operations**

Below is an example of **reading and writing binary data** (e.g., an array of integers) using `Ada.Sequential_IO`:

```ada
with Ada.Sequential_IO;
with Ada.Text_IO; use Ada.Text_IO;

procedure Binary_File_Operations is
   -- Define a file type for arrays of integers
   type Int_Array is array (1..10) of Integer;
   package Int_Array_IO is new Ada.Sequential_IO (Int_Array);
   use Int_Array_IO;

   File   : Int_Array_IO.File_Type;  -- qualify: Ada.Text_IO also has File_Type
   Data   : Int_Array := (others => 0);
begin
   -- Write an array to a binary file
   Create (File => File, Name => "data.bin");
   Write (File => File, Item => Data);
   Close (File);

   -- Read the array back from the file
   Open (File => File, Mode => In_File, Name => "data.bin");
   Read (File => File, Item => Data);
   Close (File);

   -- Print the array
   for I in Data'Range loop
      Put_Line ("Data(" & Integer'Image (I) & ") = " & Integer'Image (Data(I)));
   end loop;
end Binary_File_Operations;
```

---

## **12. Troubleshooting**


| **Issue**                               | **Solution**                                                                 |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| `Name_Error: File not found`            | Ensure the file exists and the path is correct.                              |
| `Use_Error: Permission denied`          | Check file permissions and ensure the program has access.                    |
| `End_Error: End of file reached`        | Use `End_Of_File` to check for the end of the file before reading.           |
| `Mode_Error: File opened in wrong mode` | Ensure the file is opened in the correct mode (e.g., `In_File`, `Out_File`). |
| `Data_Error: Invalid data format`       | Ensure the data being read matches the expected type.                        |
| `Device_Error: Disk full`               | Free up disk space or write to a different location.                         |


---

## **13. Useful Resources**

- [**Ada Text\_IO Documentation**](https://www.adacore.com/arm-docs/gnat_rm/_build/html/gnat_rm/gnat_rm/library_level_attributes.html#the-package-ada-text-io): Official documentation for `Ada.Text_IO`.
- [**Ada Sequential\_IO Documentation**](https://www.adacore.com/arm-docs/gnat_rm/_build/html/gnat_rm/gnat_rm/library_level_attributes.html#the-package-ada-sequential-io): Official documentation for `Ada.Sequential_IO`.
- [**Ada Direct\_IO Documentation**](https://www.adacore.com/arm-docs/gnat_rm/_build/html/gnat_rm/gnat_rm/library_level_attributes.html#the-package-ada-direct-io): Official documentation for `Ada.Direct_IO`.
- [**Ada Streams Documentation**](https://www.adacore.com/arm-docs/gnat_rm/_build/html/gnat_rm/gnat_rm/library_level_attributes.html#the-package-ada-streams-stream-io): Official documentation for `Ada.Streams.Stream_IO`.
- [**Ada Directories Documentation**](https://www.adacore.com/arm-docs/gnat_rm/_build/html/gnat_rm/gnat_rm/library_level_attributes.html#the-package-ada-directories): Official documentation for `Ada.Directories`.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!