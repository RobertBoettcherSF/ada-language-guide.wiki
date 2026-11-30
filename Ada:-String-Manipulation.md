# Ada: String Manipulation

---

## **Overview**

Ada provides **rich and type-safe** string manipulation capabilities through its **standard library packages**. Unlike many other languages, Ada treats strings as **first-class types** with **strong typing**, **bounds checking**, and **extensible functionality**. This ensures **safety, clarity, and maintainability** in text processing tasks.

Ada’s string handling is divided into several packages:

- **`Ada.Strings`**: Core string operations (e.g., concatenation, slicing).
- **`Ada.Strings.Fixed`**: Operations for **fixed-length strings** (e.g., `String(1..10)`).
- **`Ada.Strings.Bounded`**: **Bounded-length strings** with dynamic resizing (up to a maximum size).
- **`Ada.Strings.Unbounded`**: **Unbounded strings** (dynamic, no maximum size).
- **`Ada.Strings.Maps`**: Character sets and mappings (e.g., for case conversion, filtering).
- **`Ada.Strings.Text_Buffers`**: Text buffers for efficient string building (Ada 2012+).

---

## **1. Why Use Ada for String Manipulation?**


| Feature             | Benefit                                                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Type Safety**     | Compile-time checks for string operations (e.g., cannot concatenate `String` with `Integer` without conversion). |
| **Bounds Safety**   | Automatic bounds checking for string indices (prevents buffer overflows).                                        |
| **Flexibility**     | Multiple string types (`Fixed`, `Bounded`, `Unbounded`) for different use cases.                                 |
| **Extensibility**   | Define custom string operations via generics.                                                                    |
| **Portability**     | Works consistently across platforms.                                                                             |
| **Unicode Support** | Built-in support for `Wide_String` and `Wide_Wide_String` (full Unicode).                                        |


---

## **2. String Basics**

### **String Types**


| Type                   | Description                                                                  | Example                                    |
| ---------------------- | ---------------------------------------------------------------------------- | ------------------------------------------ |
| **`String`**           | **Fixed-length string** (e.g., `String(1..10)`). Length is part of the type. | `S : String(1..5) := "Hello";`             |
| **`Character`**        | A single character.                                                          | `C : Character := 'A';`                    |
| **`Wide_String`**      | Fixed-length string for **Unicode** (16-bit characters).                     | `WS : Wide_String(1..5) := "Hello";`       |
| **`Wide_Wide_String`** | Fixed-length string for **full Unicode** (32-bit characters).                | `WWS : Wide_Wide_String(1..5) := "Hello";` |


---

### **String Literals**

- **`"Hello"`**: A string literal of type `String(1..5)`.
- **`"A"`**: A string literal of type `String(1..1)` (compatible with `Character`).
- **`""`**: An empty string (type `String(1..0)`).

---

### **String Indexing**

- Strings are **1-indexed** in Ada (unlike 0-indexed in C/Python).
- Use **`S'First`**, **`S'Last`**, and **`S'Length`** to get bounds and length.

```ada
S : String := "Hello";
-- S'First = 1, S'Last = 5, S'Length = 5
-- S(1) = 'H', S(5) = 'o'
```

---

### **Example: Basic String Operations**

```ada
with Ada.Text_IO; use Ada.Text_IO;

procedure String_Basics is
   S1 : String := "Hello";
   S2 : String := "World";
   S3 : String := S1 & " " & S2;  -- Concatenation
begin
   Put_Line(S3);  -- "Hello World"
   Put_Line("Length: " & Integer'Image(S3'Length));  -- 11
   Put_Line("First character: " & S3(S3'First)'Image);  -- 'H'
   Put_Line("Last character: " & S3(S3'Last)'Image);  -- 'd'
end String_Basics;
```

---

## **3. String Assignment and Concatenation**

### **Assignment**

Strings can be assigned if their lengths match:

```ada
S1 : String(1..5) := "Hello";
S2 : String(1..5) := "World";
S2 := S1;  -- Valid: same length
```

---

### **Concatenation (`&`)**

Use the **`&`** operator to concatenate strings:

```ada
S1 : String := "Hello";
S2 : String := "World";
S3 : String := S1 & " " & S2;  -- "Hello World"
```

> **⚠️ Note**: The result of concatenation is a **new string** with a length equal to the sum of the operands.

---

## **4. Ada.Strings.Fixed**

**`Ada.Strings.Fixed`** provides operations for **fixed-length strings** (e.g., `String(1..10)`). This is the most commonly used string package for basic manipulation.

---

### **Key Subprograms**


| Subprogram                       | Description                               | Example                  |
| -------------------------------- | ----------------------------------------- | ------------------------ |
| **`"="`**                        | Check equality.                           | `S1 = S2`                |
| **`"<"`, `"<="`, `">"`, `">="`** | Lexicographical comparison.               | `S1 < S2`                |
| **`Index`**                      | Find the first occurrence of a substring. | `Index(S, "ell")`        |
| **`Index_Non_Blank`**            | Find the first non-blank character.       | `Index_Non_Blank(S)`     |
| **`Trim`**                       | Remove leading/trailing spaces.           | `Trim(S, Both)`          |
| **`Head`**                       | Get the first `N` characters.             | `Head(S, 3)`             |
| **`Tail`**                       | Get the last `N` characters.              | `Tail(S, 3)`             |
| **slice** (built in)             | Extract a substring.                      | `S(2 .. 4)`              |
| **`Insert`**                     | Insert a string into another.             | `Insert(S, 2, "XX")`     |
| **`Delete`**                     | Delete a substring.                       | `Delete(S, 2, 4)`        |
| **`Replace_Slice`**              | Replace a substring.                      | `Replace_Slice(S, 2, 4, "XX")` |
| **`Overwrite`**                  | Overwrite a substring.                    | `Overwrite(S, 2, "XX")`  |


---

### **Example: Using `Ada.Strings.Fixed`**

```ada
with Ada.Strings; use Ada.Strings;  -- Both
with Ada.Strings.Fixed; use Ada.Strings.Fixed;
with Ada.Text_IO; use Ada.Text_IO;

procedure Fixed_String_Example is
   -- Fixed strings cannot change length, so each result is a new constant
   -- Trim leading/trailing spaces
   S : constant String := Trim("  Hello World  ", Both);
begin
   Put_Line("Trimmed: '" & S & "'");  -- "Hello World"

   -- Find substring
   Put_Line("Index of 'World': " & Integer'Image(Index(S, "World")));  -- 7

   -- Extract substring (a slice)
   Put_Line("Slice: '" & S(7 .. 11) & "'");  -- "World"

   declare
      -- Replace substring
      R : constant String := Replace_Slice(S, 7, 11, "Ada");
      -- Insert substring (before position 6)
      I : constant String := Insert(R, 6, " ");
      -- Delete substring
      D : constant String := Delete(I, 6, 6);
   begin
      Put_Line("Replaced: '" & R & "'");  -- "Hello Ada"
      Put_Line("Inserted: '" & I & "'");  -- "Hello  Ada"
      Put_Line("Deleted: '" & D & "'");  -- "Hello Ada"
   end;
end Fixed_String_Example;
```

---

## **5. Ada.Strings.Bounded**

**`Ada.Strings.Bounded`** provides **bounded-length strings** that can **dynamically resize** up to a **maximum length**. This is useful when you need **flexibility** but still want **bounds safety**.

---

### **Declaration**

```ada
with Ada.Strings.Bounded;

-- Declare a bounded string with max length 100
package Bounded_100 is new Ada.Strings.Bounded.Generic_Bounded_Length(100);
use Bounded_100;

S : Bounded_String;
```

---

### **Key Subprograms**


| Subprogram              | Description                           | Example                      |
| ----------------------- | ------------------------------------- | ---------------------------- |
| **`To_Bounded_String`** | Convert `String` to `Bounded_String`. | `To_Bounded_String("Hello")` |
| **`To_String`**         | Convert `Bounded_String` to `String`. | `To_String(S)`               |
| **`Length`**            | Get the current length.               | `Length(S)`                  |
| **`Append`**            | Append a string.                      | `Append(S, "World")`         |
| **`"&"`**               | Prepend/concatenate.                  | `S := "Hello" & S`          |
| **`Insert`**            | Insert a string.                      | `Insert(S, 2, "XX")`         |
| **`Delete`**            | Delete a substring.                   | `Delete(S, 2, 4)`            |
| **`Replace_Slice`**     | Replace a substring.                  | `Replace_Slice(S, 2, 4, "XX")` |
| **`Slice`**             | Extract a substring (as a `String`).  | `Slice(S, 2, 4)`             |
| **`Trim`**              | Remove leading/trailing spaces.       | `Trim(S, Both)`              |


---

### **Example: Using `Ada.Strings.Bounded`**

```ada
with Ada.Strings; use Ada.Strings;  -- Both
with Ada.Strings.Bounded;
with Ada.Text_IO; use Ada.Text_IO;

procedure Bounded_String_Example is
   -- Declare a bounded string with max length 100
   package Bounded_100 is new Ada.Strings.Bounded.Generic_Bounded_Length(100);
   use Bounded_100;

   S : Bounded_String;
begin
   -- Assign from a String
   S := To_Bounded_String("Hello");
   Put_Line("Length: " & Integer'Image(Length(S)));  -- 5

   -- Append
   Append(S, " World");
   Put_Line("After append: '" & To_String(S) & "'");  -- "Hello World"

   -- Insert
   Insert(S, 6, " Beautiful");
   Put_Line("After insert: '" & To_String(S) & "'");  -- "Hello Beautiful World"

   -- Replace
   Replace_Slice(S, 6, 15, " Awesome");
   Put_Line("After replace: '" & To_String(S) & "'");  -- "Hello Awesome World"

   -- Trim
   S := To_Bounded_String("  Trim Me  ");
   S := Trim(S, Both);
   Put_Line("After trim: '" & To_String(S) & "'");  -- "Trim Me"
end Bounded_String_Example;
```

---

## **6. Ada.Strings.Unbounded**

**`Ada.Strings.Unbounded`** provides **unbounded strings** that can **grow dynamically** without a maximum size limit. This is ideal for **text processing** where the length is unknown or highly variable.

---

### **Declaration**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;

S : Unbounded_String;
```

---

### **Key Subprograms**


| Subprogram                | Description                             | Example                        |
| ------------------------- | --------------------------------------- | ------------------------------ |
| **`To_Unbounded_String`** | Convert `String` to `Unbounded_String`. | `To_Unbounded_String("Hello")` |
| **`To_String`**           | Convert `Unbounded_String` to `String`. | `To_String(S)`                 |
| **`Length`**              | Get the current length.                 | `Length(S)`                    |
| **`Append`**              | Append a string.                        | `Append(S, "World")`           |
| **`"&"`**                 | Prepend/concatenate.                    | `S := "Hello" & S`            |
| **`Insert`**              | Insert a string.                        | `Insert(S, 2, "XX")`           |
| **`Delete`**              | Delete a substring.                     | `Delete(S, 2, 4)`              |
| **`Replace_Slice`**       | Replace a substring.                    | `Replace_Slice(S, 2, 4, "XX")` |
| **`Slice`**               | Extract a substring (as a `String`).    | `Slice(S, 2, 4)`               |
| **`Trim`**                | Remove leading/trailing spaces.         | `Trim(S, Both)`                |
| **`Head`**                | Get the first `N` characters.           | `Head(S, 3)`                   |
| **`Tail`**                | Get the last `N` characters.            | `Tail(S, 3)`                   |
| **`"&"`**                 | Concatenate two unbounded strings.      | `S1 & S2`                      |


---

### **Example: Using `Ada.Strings.Unbounded`**

```ada
with Ada.Strings; use Ada.Strings;  -- Both
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Text_IO; use Ada.Text_IO;

procedure Unbounded_String_Example is
   S : Unbounded_String := To_Unbounded_String("Hello");
begin
   -- Append
   Append(S, " World");
   Put_Line("After append: " & To_String(S));  -- "Hello World"

   -- Prepend
   S := "Greetings, " & S;  -- there is no Prepend; use "&"
   Put_Line("After prepend: " & To_String(S));  -- "Greetings, Hello World"

   -- Insert
   Insert(S, 17, " Beautiful");  -- insert before position 17
   Put_Line("After insert: " & To_String(S));  -- "Greetings, Hello Beautiful World"

   -- Replace
   Replace_Slice(S, 17, 26, " Awesome");
   Put_Line("After replace: " & To_String(S));  -- "Greetings, Hello Awesome World"

   -- Slice
   Put_Line("Slice: " & Slice(S, 1, 9));  -- "Greetings" (Slice returns a String)

   -- Length
   Put_Line("Length: " & Integer'Image(Length(S)));

   -- Trim
   S := To_Unbounded_String("  Trim Me  ");
   S := Trim(S, Both);
   Put_Line("After trim: '" & To_String(S) & "'");  -- "Trim Me"
end Unbounded_String_Example;
```

---

## **7. Ada.Strings.Maps**

**`Ada.Strings.Maps`** provides **character sets** and **mapping functions** for **filtering, converting, or validating** characters in strings. This is useful for tasks like **case conversion, whitespace handling, or custom character filtering**.

---

### **Key Types**


| Type                             | Description                                                          |
| -------------------------------- | -------------------------------------------------------------------- |
| **`Character_Set`**              | A set of characters (e.g., for filtering).                           |
| **`Character_Mapping`**          | A mapping from characters to characters (e.g., for case conversion). |
| **`Character_Mapping_Function`** | A function that maps a character to another character.               |


---

### **Predefined Character Sets**


| Constant                                | Description              |
| --------------------------------------- | ------------------------ |
| **`Ada.Strings.Maps.Constants.Alphanumeric_Set`** | Letters and digits.      |
| **`Ada.Strings.Maps.Constants.Letter_Set`**       | Letters (A-Z, a-z).      |
| **`Ada.Strings.Maps.Constants.Decimal_Digit_Set`** | Digits (0-9).           |
| **`Ada.Strings.Maps.Constants.Lower_Set`**        | Lowercase letters.       |
| **`Ada.Strings.Maps.Constants.Upper_Set`**        | Uppercase letters.       |
| **`Ada.Strings.Maps.Constants.Basic_Set`**        | Basic letters (no diacritics). |
| **`Ada.Strings.Maps.Constants.Control_Set`**      | Control characters.      |
| **`Ada.Strings.Maps.Constants.Graphic_Set`**      | Printable characters.    |


---

### **Predefined Mappings**


| Constant                        | Description                   |
| ------------------------------- | ----------------------------- |
| **`Ada.Strings.Maps.Constants.Lower_Case_Map`** | Convert to lowercase.         |
| **`Ada.Strings.Maps.Constants.Upper_Case_Map`** | Convert to uppercase.         |
| **`Ada.Strings.Maps.Constants.Basic_Map`**      | Remove diacritics.            |
| **`Ada.Strings.Maps.Identity`**                 | Identity mapping (no change). |


---

### **Key Subprograms**


| Subprogram         | Description                              | Example                       |
| ------------------ | ---------------------------------------- | ----------------------------- |
| **`Is_In`**        | Check if a character is in a set.        | `Is_In('A', Upper_Case_Set)`  |
| **`To_Set`**       | Create a character set from a string.    | `To_Set("AEIOU")`             |
| **`To_Mapping`**   | Create a mapping from two sequences.     | `To_Mapping("abc", "ABC")`   |
| **`Translate`**    | Apply a mapping to a string.             | `Translate(S, Upper_Case_Map)` |
| **`Is_Subset`**    | Check if one set is a subset of another. | `Is_Subset(Set1, Set2)`       |
| **`Union`**        | Combine two sets.                        | `Union(Set1, Set2)`           |
| **`Intersection`** | Get the intersection of two sets.        | `Intersection(Set1, Set2)`    |
| **`Difference`**   | Get the difference of two sets.          | `Difference(Set1, Set2)`      |


---

### **Example: Using `Ada.Strings.Maps`**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings.Maps; use Ada.Strings.Maps;
with Ada.Strings.Maps.Constants; use Ada.Strings.Maps.Constants;
with Ada.Text_IO; use Ada.Text_IO;

procedure Maps_Example is
   S : Unbounded_String := To_Unbounded_String("Hello World 123!");
begin
   -- Convert to uppercase
   S := Translate(S, Upper_Case_Map);
   Put_Line("Uppercase: " & To_String(S));  -- "HELLO WORLD 123!"

   -- Convert to lowercase
   S := Translate(S, Lower_Case_Map);
   Put_Line("Lowercase: " & To_String(S));  -- "hello world 123!"

   -- Check if characters are alphanumeric
   for C of To_String(S) loop
      if Is_In(C, Alphanumeric_Set) then
         Put_Line("Alphanumeric: " & C);
      end if;
   end loop;

   -- Create a custom character set
   declare
      Vowels : Character_Set := To_Set("AEIOUaeiou");
   begin
      for C of To_String(S) loop
         if Is_In(C, Vowels) then
            Put_Line("Vowel: " & C);
         end if;
      end loop;
   end;
end Maps_Example;
```

---

## **8. String Conversion Functions**

### **`Ada.Strings.Unbounded` Conversions**


| Function                  | Description                             | Example                        |
| ------------------------- | --------------------------------------- | ------------------------------ |
| **`To_Unbounded_String`** | Convert `String` to `Unbounded_String`. | `To_Unbounded_String("Hello")` |
| **`To_String`**           | Convert `Unbounded_String` to `String`. | `To_String(S)`                 |
| **`To_Bounded_String`**   | Convert `String` to `Bounded_String`.   | `To_Bounded_String("Hello")`   |


---

### **Numeric to String**

Use **`Integer'Image`**, **`Float'Image`**, etc. to convert numbers to strings:

```ada
I : Integer := 42;
F : Float := 3.14;
S1 : String := Integer'Image(I);  -- " 42"
S2 : String := Float'Image(F);    -- " 3.1400000E+00"
```

---

### **String to Numeric**

Use **`Integer'Value`**, **`Float'Value`**, etc. to convert strings to numbers:

```ada
S : String := "42";
I : Integer := Integer'Value(S);
```

> **⚠️ Note**: These functions raise `Constraint_Error` if the string is not a valid number.

---

### **Example: Safe String-to-Integer Conversion**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Exceptions; use Ada.Exceptions;

procedure Safe_Conversion is
   S : String := "42";
   I : Integer;
begin
   I := Integer'Value(S);
   Put_Line("Integer: " & Integer'Image(I));

   exception
      when Constraint_Error =>
         Put_Line("Error: Invalid integer.");
end Safe_Conversion;
```

---

## **9. String Formatting**

### **Using `Ada.Text_IO`**

For **formatted output**, use `Ada.Text_IO.Put` with width and alignment:

```ada
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Integer_Text_IO; use Ada.Integer_Text_IO;
with Ada.Float_Text_IO; use Ada.Float_Text_IO;
with Ada.Strings.Fixed; use Ada.Strings.Fixed;

procedure Formatted_Output is
   S : String := "Hello";
   I : Integer := 42;
   F : Float := 3.14159;
begin
   -- Right-aligned string (width 10)
   Put("String: ");
   Put(Tail(S, 10));  -- Text_IO.Put has no Width for strings; Tail pads on the left
   New_Line;

   -- Right-aligned integer (width 5)
   Put("Integer: ");
   Put(I, Width => 5);
   New_Line;

   -- Float with precision (Fore=3, Aft=2)
   Put("Float: ");
   Put(F, Fore => 3, Aft => 2, Exp => 0);  -- Exp => 0: no exponent
   New_Line;
end Formatted_Output;
```

---

### **Custom Formatting with `Ada.Strings`**

For **custom formatting**, use string operations from `Ada.Strings.Fixed` or `Ada.Strings.Unbounded`:

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings; use Ada.Strings;
with Ada.Text_IO; use Ada.Text_IO;

procedure Custom_Formatting is
   Name : Unbounded_String := To_Unbounded_String("Alice");
   Age : Integer := 30;
   Result : Unbounded_String;
begin
   -- Format: "Name: Alice, Age: 30"
   Result := To_Unbounded_String("Name: ") & Name & ", Age: " & To_Unbounded_String(Age'Image);
   Put_Line(To_String(Result));
end Custom_Formatting;
```

---

## **10. String Searching and Replacing**

### **Searching**


| Function                          | Description                               | Example              |
| --------------------------------- | ----------------------------------------- | -------------------- |
| **`Index`**                       | Find the first occurrence of a substring. | `Index(S, "ell")`    |
| **`Index_Non_Blank`**             | Find the first non-blank character.       | `Index_Non_Blank(S)` |
| **`Ada.Strings.Fixed.Index`**     | Find a substring in a fixed string.       | `Index(S, "ell")`    |
| **`Ada.Strings.Unbounded.Index`** | Find a substring in an unbounded string.  | `Index(S, "ell")`    |


---

### **Replacing**


| Function                            | Description                     | Example                  |
| ----------------------------------- | ------------------------------- | ------------------------ |
| **`Ada.Strings.Fixed.Replace_Slice`**     | Replace in a fixed string (returns a new string). | `Replace_Slice(S, 2, 4, "XX")` |
| **`Ada.Strings.Unbounded.Replace_Slice`** | Replace in an unbounded string.  | `Replace_Slice(S, 2, 4, "XX")` |


---

### **Example: Find and Replace**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings; use Ada.Strings;
with Ada.Text_IO; use Ada.Text_IO;

procedure Find_And_Replace is
   S : Unbounded_String := To_Unbounded_String("Hello World, Hello Ada");
   Pos : Integer;
begin
   -- Find first occurrence of "Hello"
   Pos := Index(S, "Hello");
   Put_Line("First 'Hello' at position: " & Integer'Image(Pos));

   -- Replace all occurrences of "Hello" with "Hi"
   loop
      Pos := Index(S, "Hello");
      exit when Pos = 0;
      Replace_Slice(S, Pos, Pos + 4, "Hi");
   end loop;
   Put_Line("After replace: " & To_String(S));  -- "Hi World, Hi Ada"
end Find_And_Replace;
```

---

## **11. String Splitting**

Ada does not have a built-in `Split` function, but you can **implement it** using `Index` and `Slice`:

### **Example: Splitting a String by a Delimiter**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings; use Ada.Strings;
with Ada.Text_IO; use Ada.Text_IO;

procedure Split_String is
   S : Unbounded_String := To_Unbounded_String("Hello,World,Ada");
   Delimiter : String := ",";
   Start, End_Pos : Integer := 1;
   Token : Unbounded_String;
begin
   loop
      End_Pos := Index(S, Delimiter, Start);
      if End_Pos = 0 then
         Token := Unbounded_Slice(S, Start, Length(S));
      else
         Token := Unbounded_Slice(S, Start, End_Pos - 1);
      end if;
      Put_Line("Token: " & To_String(Token));
      Start := End_Pos + Delimiter'Length;
      exit when End_Pos = 0;
   end loop;
end Split_String;
```

**Output:**

```
Token: Hello
Token: World
Token: Ada
```

---

## **12. String Joining**

Use a loop to join strings with a delimiter:

### **Example: Joining Strings**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Text_IO; use Ada.Text_IO;

procedure Join_Strings is
   Tokens : array (1..3) of Unbounded_String := (
      To_Unbounded_String("Hello"),
      To_Unbounded_String("World"),
      To_Unbounded_String("Ada"));
   Result : Unbounded_String;
   Delimiter : String := ", ";
begin
   for I in Tokens'Range loop
      if I > Tokens'First then
         Append(Result, Delimiter);
      end if;
      Append(Result, Tokens(I));
   end loop;
   Put_Line("Joined: " & To_String(Result));  -- "Hello, World, Ada"
end Join_Strings;
```

---

## **13. String Case Conversion**

Use **`Ada.Strings.Maps`** for case conversion:

### **Example: Case Conversion**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings.Maps; use Ada.Strings.Maps;
with Ada.Strings.Maps.Constants; use Ada.Strings.Maps.Constants;
with Ada.Text_IO; use Ada.Text_IO;

procedure Case_Conversion is
   S : Unbounded_String := To_Unbounded_String("Hello World");
begin
   -- Convert to uppercase
   S := Translate(S, Upper_Case_Map);
   Put_Line("Uppercase: " & To_String(S));  -- "HELLO WORLD"

   -- Convert to lowercase
   S := Translate(S, Lower_Case_Map);
   Put_Line("Lowercase: " & To_String(S));  -- "hello world"
end Case_Conversion;
```

---

## **14. String Validation**

Use **`Ada.Strings.Maps`** to validate strings (e.g., check if a string is alphanumeric):

### **Example: Validating a String**

```ada
with Ada.Strings; use Ada.Strings;
with Ada.Strings.Maps; use Ada.Strings.Maps;
with Ada.Strings.Maps.Constants; use Ada.Strings.Maps.Constants;
with Ada.Text_IO; use Ada.Text_IO;

procedure Validate_String is
   S : String := "Hello123";
   Is_Valid : Boolean := True;
begin
   for C of S loop
      if not Is_In(C, Alphanumeric_Set) then
         Is_Valid := False;
         exit;
      end if;
   end loop;

   if Is_Valid then
      Put_Line("String is alphanumeric.");
   else
      Put_Line("String contains non-alphanumeric characters.");
   end if;
end Validate_String;
```

---

## **15. Unicode Strings**

Ada supports **Unicode** via `Wide_String` and `Wide_Wide_String`:


| Type                   | Description                           | Example                              |
| ---------------------- | ------------------------------------- | ------------------------------------ |
| **`Wide_String`**      | 16-bit Unicode string.                | `WS : Wide_String := "Hello";`       |
| **`Wide_Wide_String`** | 32-bit Unicode string (full Unicode). | `WWS : Wide_Wide_String := "Hello";` |


---

### **Unicode String Operations**

Use **`Ada.Wide_Text_IO`** for I/O with `Wide_String` and **`Ada.Wide_Wide_Text_IO`** for `Wide_Wide_String`:

```ada
with Ada.Wide_Text_IO; use Ada.Wide_Text_IO;

procedure Wide_String_Example is
   WS : Wide_String := "Bonjour le monde!";
begin
   Put_Line(WS);
end Wide_String_Example;
```

---

### **Unicode Character Sets**

Use **`Ada.Strings.Wide_Maps`** and **`Ada.Strings.Wide_Wide_Maps`** for Unicode character sets:

```ada
with Ada.Strings.Wide_Fixed; use Ada.Strings.Wide_Fixed;
with Ada.Strings.Wide_Maps.Wide_Constants; use Ada.Strings.Wide_Maps.Wide_Constants;

procedure Wide_Maps_Example is
   WS : Wide_String := "Bonjour 123!";
begin
   -- Convert to uppercase
   WS := Translate(WS, Upper_Case_Map);
end Wide_Maps_Example;
```

---

## **16. Best Practices**

### **✅ Do**

- **Use `Unbounded_String` for dynamic strings** (avoids length constraints).
- **Use `Bounded_String` for strings with a known maximum length** (safer than `Unbounded_String` for memory-constrained systems).
- **Use `Fixed_String` for static strings** (e.g., constants, small buffers).
- **Handle `Constraint_Error`** when converting strings to numbers.
- **Use `Ada.Strings.Maps` for character validation/conversion** (e.g., `Is_In`, `Translate`).
- **Prefer `Unbounded_String` for text processing** (easier to manipulate).
- **Use `Trim` to remove whitespace** (avoid manual trimming).

### **❌ Avoid**

- **Assuming strings are null-terminated** (Ada strings are **not** null-terminated like C strings).
- **Hardcoding string lengths** (use `S'Length` or `Length(S)`).
- **Using `String(1..0)` for empty strings** (use `""` instead).
- **Mixing `String` and `Unbounded_String` without conversion** (use `To_Unbounded_String` and `To_String`).
- **Ignoring bounds checks** (Ada raises `Constraint_Error` for out-of-bounds access).
- **Using `&` for concatenation in loops** (use `Append` for `Unbounded_String` or `Bounded_String`).

---

## **17. Common Pitfalls**


| Issue                                                 | Solution                                                                      |
| ----------------------------------------------------- | ----------------------------------------------------------------------------- |
| **`Constraint_Error` on string assignment**           | Ensure strings have the same length (for `String`) or use `Unbounded_String`. |
| **`Constraint_Error` on string-to-number conversion** | Validate the string before conversion or handle the exception.                |
| **Off-by-one errors in indexing**                     | Remember Ada strings are **1-indexed** (not 0-indexed).                       |
| **Inefficient string concatenation**                  | Use `Append` for `Unbounded_String`/`Bounded_String` in loops.                |
| **Assuming `Index` returns 0 for no match**           | `Index` returns `0` if the substring is not found.                            |
| **Unicode encoding issues**                           | Use `Wide_String` or `Wide_Wide_String` for Unicode text.                     |


---

## **18. Example: CSV Parser**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings; use Ada.Strings;
with Ada.Text_IO; use Ada.Text_IO;

procedure CSV_Parser is
   Input : Unbounded_String := To_Unbounded_String("Alice,Bob,Charlie");
   Delimiter : String := ",";
   Start, End_Pos : Integer := 1;
   Token : Unbounded_String;
begin
   loop
      End_Pos := Index(Input, Delimiter, Start);
      if End_Pos = 0 then
         Token := Unbounded_Slice(Input, Start, Length(Input));
      else
         Token := Unbounded_Slice(Input, Start, End_Pos - 1);
      end if;
      Put_Line("Token: " & To_String(Token));
      Start := End_Pos + Delimiter'Length;
      exit when End_Pos = 0;
   end loop;
end CSV_Parser;
```

**Output:**

```
Token: Alice
Token: Bob
Token: Charlie
```

---

## **19. Example: String Builder (Efficient Concatenation)**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Text_IO; use Ada.Text_IO;

procedure String_Builder is
   Result : Unbounded_String;
begin
   -- Append strings efficiently
   for I in 1..1000 loop
      Append(Result, "Token" & Integer'Image(I) & ", ");
   end loop;

   -- Remove the trailing comma and space
   if Length(Result) >= 2 then
      Delete(Result, Length(Result) - 1, Length(Result));
   end if;

   Put_Line("Result: " & To_String(Result));
end String_Builder;
```

---

## **20. Example: Palindrome Checker**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings.Maps; use Ada.Strings.Maps;
with Ada.Strings.Maps.Constants; use Ada.Strings.Maps.Constants;
with Ada.Text_IO; use Ada.Text_IO;

procedure Palindrome_Checker is
   S : Unbounded_String := To_Unbounded_String("A man, a plan, a canal: Panama");
   Clean_S : Unbounded_String;
   Is_Palindrome : Boolean := True;
begin
   -- Remove non-alphanumeric characters and convert to lowercase
   for C of To_String(S) loop
      if Is_In(C, Alphanumeric_Set) then
         Append(Clean_S, Value(Lower_Case_Map, C));
      end if;
   end loop;

   -- Check if it's a palindrome
   for I in 1..Length(Clean_S) / 2 loop
      if Element(Clean_S, I) /= Element(Clean_S, Length(Clean_S) - I + 1) then
         Is_Palindrome := False;
         exit;
      end if;
   end loop;

   if Is_Palindrome then
      Put_Line("It's a palindrome!");
   else
      Put_Line("Not a palindrome.");
   end if;
end Palindrome_Checker;
```

---

## **21. Example: Word Reversal**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings; use Ada.Strings;
with Ada.Text_IO; use Ada.Text_IO;

procedure Word_Reversal is
   S : Unbounded_String := To_Unbounded_String("Hello World");
   Reversed : Unbounded_String;
begin
   -- Reverse the string
   for I in reverse 1..Length(S) loop
      Append(Reversed, Element(S, I));
   end loop;

   Put_Line("Reversed: " & To_String(Reversed));  -- "dlroW olleH"
end Word_Reversal;
```

---

## **22. Example: String Tokenizer**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings; use Ada.Strings;
with Ada.Strings.Maps; use Ada.Strings.Maps;  -- Character_Set
with Ada.Text_IO; use Ada.Text_IO;

procedure String_Tokenizer is
   S : Unbounded_String := To_Unbounded_String("Hello World Ada");
   Delimiters : Character_Set := To_Set(" ");
   Start, End_Pos : Integer := 1;
   Token : Unbounded_String;
begin
   loop
      -- Skip delimiters
      while Start <= Length(S) and then Is_In(Element(S, Start), Delimiters) loop
         Start := Start + 1;
      end loop;

      if Start > Length(S) then
         exit;
      end if;

      -- Find end of token
      End_Pos := Start;
      while End_Pos <= Length(S) and then not Is_In(Element(S, End_Pos), Delimiters) loop
         End_Pos := End_Pos + 1;
      end loop;

      Token := Unbounded_Slice(S, Start, End_Pos - 1);
      Put_Line("Token: " & To_String(Token));

      Start := End_Pos + 1;
   end loop;
end String_Tokenizer;
```

**Output:**

```
Token: Hello
Token: World
Token: Ada
```

---

## **23. Comparison with Other Languages**


| Feature               | Ada                                            | C          | C++                   | Java              | Python        |
| --------------------- | ---------------------------------------------- | ---------- | --------------------- | ----------------- | ------------- |
| **Type Safety**       | ✅ Compile-time                                 | ❌ Runtime  | ⚠️ Partial            | ✅ Compile-time    | ❌ Runtime     |
| **Bounds Safety**     | ✅ Compile-time                                 | ❌ Manual   | ⚠️ Partial            | ✅ Compile-time    | ✅ Runtime     |
| **String Types**      | `String`, `Unbounded_String`, `Bounded_String` | `char*`    | `std::string`         | `String`          | `str`         |
| **Unicode Support**   | ✅ `Wide_String`, `Wide_Wide_String`            | ❌ Limited  | ⚠️ Partial            | ✅ Built-in        | ✅ Built-in    |
| **Dynamic Strings**   | ✅ `Unbounded_String`                           | ❌ Manual   | ✅ `std::string`       | ✅ `String`        | ✅ `str`       |
| **String Formatting** | ✅ `Ada.Text_IO`                                | ✅ `printf` | ✅ `iostream`          | ✅ `String.format` | ✅ `f-strings` |
| **String Splitting**  | ❌ Manual                                       | ❌ Manual   | ✅ `std::stringstream` | ✅ `String.split`  | ✅ `str.split` |
| **Memory Safety**     | ✅ Automatic                                    | ❌ Manual   | ⚠️ Partial            | ✅ Automatic       | ✅ Automatic   |


---

## **24. Further Reading**

- [Ada Reference Manual (ARM) - Strings](https://www.ada-auth.org/standards/22rm/html/RM-A-4.html)
- [AdaCore: Strings Documentation](https://docs.adacore.com/live/wave/docs/html/lrm_ugn/html/lrm_ugn/strings.html)
- [Learn Ada: Strings](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#strings)
- [GNAT User’s Guide: Strings](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#strings)
- [Ada 95 Rationale: Strings](http://www.ada-auth.org/standards/95rat/html/RAT-4.html)
- [Rosetta Code: String Examples in Ada](https://rosettacode.org/wiki/Category:Ada)

---

## **25. FAQ**

### **Q: How do I declare an empty string?**

A: Use `""` or `String(1..0) := (1..0 => ' ')` (though `""` is preferred).

### **Q: How do I get the length of a string?**

A: Use `S'Length` for `String` or `Length(S)` for `Unbounded_String`/`Bounded_String`.

### **Q: How do I concatenate strings?**

A: Use the `&` operator for `String` or `Append` for `Unbounded_String`/`Bounded_String`.

### **Q: How do I convert a string to uppercase/lowercase?**

A: Use `Translate` (from `Ada.Strings.Fixed` or `Ada.Strings.Unbounded`) with `Upper_Case_Map` or `Lower_Case_Map` from `Ada.Strings.Maps.Constants`, or `Ada.Characters.Handling.To_Upper`.

### **Q: How do I check if a string contains a substring?**

A: Use `Index(S, Substring) /= 0`.

### **Q: How do I split a string by a delimiter?**

A: Use `Index` and `Unbounded_Slice` in a loop (see **String Splitting** example).

### **Q: How do I replace all occurrences of a substring?**

A: Use `Replace_Slice` in a loop (see **Find and Replace** example).

### **Q: How do I convert a number to a string?**

A: Use `Integer'Image`, `Float'Image`, etc. For custom formatting, use `Ada.Text_IO`.

### **Q: How do I convert a string to a number?**

A: Use `Integer'Value`, `Float'Value`, etc. Handle `Constraint_Error` for invalid inputs.

### **Q: How do I handle Unicode strings?**

A: Use `Wide_String` or `Wide_Wide_String` and the corresponding `Ada.Wide_Text_IO` or `Ada.Wide_Wide_Text_IO` packages.

### **Q: How do I trim whitespace from a string?**

A: Use `Ada.Strings.Fixed.Trim` or `Ada.Strings.Unbounded.Trim` with `Both`, `Left`, or `Right`.

### **Q: How do I reverse a string?**

A: Loop from the end to the start and build a new string (see **Word Reversal** example).

### **Q: Can I use `Unbounded_String` with `Ada.Text_IO`?**

A: No, `Ada.Text_IO` only works with `String`. Use `To_String` to convert `Unbounded_String` to `String` first.

### **Q: How do I check if a string is numeric?**

A: Use `Ada.Strings.Maps` to check if all characters are digits:

```ada
Is_Numeric : Boolean := True;
for C of S loop
   if not Is_In(C, Decimal_Digit_Set)  -- from Ada.Strings.Maps.Constants then
      Is_Numeric := False;
      exit;
   end if;
end loop;
```

---

## **26. Summary**


| Concept                     | Description                                                   |
| --------------------------- | ------------------------------------------------------------- |
| **`String`**                | Fixed-length string (e.g., `String(1..10)`).                  |
| **`Unbounded_String`**      | Dynamic string (no maximum length).                           |
| **`Bounded_String`**        | Dynamic string with a maximum length.                         |
| **`Ada.Strings.Fixed`**     | Operations for fixed-length strings.                          |
| **`Ada.Strings.Unbounded`** | Operations for unbounded strings.                             |
| **`Ada.Strings.Bounded`**   | Operations for bounded strings.                               |
| **`Ada.Strings.Maps`**      | Character sets and mappings (e.g., case conversion).          |
| **`&`**                     | String concatenation.                                         |
| **`Index`**                 | Find a substring.                                             |
| **`Slice`**                 | Extract a substring.                                          |
| **`Trim`**                  | Remove whitespace.                                            |
| **`Translate`**             | Apply a character mapping (e.g., to uppercase).               |
| **`Append`**                | Append to a string (for `Unbounded_String`/`Bounded_String`). |
| **`To_Unbounded_String`**   | Convert `String` to `Unbounded_String`.                       |
| **`To_String`**             | Convert `Unbounded_String` to `String`.                       |


---

> **💬 Discussion**:  
> How do you currently handle strings in your Ada projects? Are there specific string manipulation tasks (e.g., parsing, validation) you’d like to streamline with Ada’s string packages?