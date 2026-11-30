# Ada: **Ada.Containers** – Vectors, Maps, and Lists

---

## **Overview**

**`Ada.Containers`** is Ada’s **standard library** for **generic data structures**, providing **type-safe, efficient, and reusable** containers like **vectors, lists, maps, and sets**. These containers are **highly customizable** and support **iterators, cursors, and algorithms** for modern Ada programming.

Unlike manual implementations (e.g., arrays or linked lists), `Ada.Containers` offers:

- **Automatic memory management** (no manual `new`/`delete` for most use cases).
- **Strong typing** (compile-time checks for element types).
- **Standardized APIs** (consistent across all containers).
- **Efficient operations** (optimized for performance).
- **Extensibility** (custom allocators, hashing, and ordering).

---

## **1. Why Use `Ada.Containers`?**


| Feature              | Benefit                                                                                |
| -------------------- | -------------------------------------------------------------------------------------- |
| **Type Safety**      | Compile-time checks for element types and operations.                                  |
| **Memory Safety**    | No dangling pointers or memory leaks (managed by Ada runtime).                         |
| **Reusability**      | Generic containers work with **any type** (e.g., `Integer`, `String`, custom records). |
| **Standardized API** | Consistent methods across all containers (e.g., `Append`, `Insert`, `Delete`).         |
| **Iterators**        | Easy traversal with **cursors** and **loops**.                                         |
| **Performance**      | Optimized implementations (e.g., hash tables for fast lookups).                        |
| **Extensibility**    | Customize hashing, ordering, and memory allocation.                                    |


---

## **2. Common Concepts**

### **Key Types and Terms**


| Term               | Description                                                                |
| ------------------ | -------------------------------------------------------------------------- |
| **`Container`**    | A data structure (e.g., `Vector`, `Map`, `List`).                          |
| **`Element_Type`** | The type of elements stored in the container (generic parameter).          |
| **`Cursor`**       | A **position** in the container (like an iterator in other languages).     |
| **`Position`**     | A location where an element can be inserted (e.g., before/after a cursor). |
| **`Length`**       | Number of elements in the container.                                       |
| **`Capacity`**     | Maximum number of elements the container can hold (for `Vector`).          |
| **`Has_Element`**  | Checks if a cursor points to a valid element.                              |
| **`Iterate`**      | Loop over all elements in the container.                                   |


---

### **Cursor Model**

Ada containers use **cursors** to reference elements. Cursors are **not indices** (unlike arrays) but **opaque objects** that point to elements. Key cursor operations:


| Operation                        | Description                               |
| -------------------------------- | ----------------------------------------- |
| **`First(Container)`**           | Returns a cursor to the first element.    |
| **`Next(Container, Cursor)`**    | Returns a cursor to the next element.     |
| **`Has_Element(Cursor)`**        | Checks if the cursor is valid.            |
| **`Element(Container, Cursor)`** | Returns the element at the cursor.        |
| **`Before/After`**               | Returns a position before/after a cursor. |


---

## **3. Ada.Containers.Vectors**

**Vectors** are **dynamic arrays** that grow and shrink as needed. They are ideal for **sequential access** and **random access by index**.

### **Declaration**

```ada
with Ada.Containers.Vectors;

package Integer_Vectors is new Ada.Containers.Vectors(
   Index_Type   => Natural,
   Element_Type => Integer);
use Integer_Vectors;
```

- **`Index_Type`**: Type for indexing (e.g., `Natural`, `Positive`).
- **`Element_Type`**: Type of elements stored in the vector.

---

### **Key Operations**


| Operation              | Description                       | Example                                           |
| ---------------------- | --------------------------------- | ------------------------------------------------- |
| **`Append`**           | Add an element to the end.        | `V.Append(42);`                                   |
| **`Prepend`**          | Add an element to the beginning.  | `V.Prepend(10);`                                  |
| **`Insert`**           | Insert an element at a position.  | `V.Insert(Before => 2, New_Item => 99);`           |
| **`Delete`**           | Remove an element at a position.  | `V.Delete(Index => 1);`                           |
| **`Replace_Element`**  | Replace an element at a position. | `V.Replace_Element(Index => 0, New_Item => 100);` |
| **`Element`**          | Get an element at a position.     | `X := V.Element(Index => 0);`                     |
| **`Length`**           | Number of elements.               | `N := V.Length;`                                  |
| **`Capacity`**         | Maximum capacity.                 | `C := V.Capacity;`                                |
| **`Clear`**            | Remove all elements.              | `V.Clear;`                                        |
| **`Reverse_Elements`** | Reverse the order of elements.    | `V.Reverse_Elements;`                             |
| **`Swap`**             | Swap two elements.                | `V.Swap(Index1 => 0, Index2 => 1);`               |


---

### **Example: Using Vectors**

```ada
with Ada.Containers.Vectors;
with Ada.Text_IO; use Ada.Text_IO;

procedure Vector_Example is
   -- Instantiate a vector of integers
   package Integer_Vectors is new Ada.Containers.Vectors(
      Index_Type   => Natural,
      Element_Type => Integer);
   use Integer_Vectors;

   V : Vector;
begin
   -- Append elements
   V.Append(10);
   V.Append(20);
   V.Append(30);

   -- Insert at position 1
   V.Insert(Before => 1, New_Item => 15);

   -- Iterate over the vector
   for I in V.First_Index .. V.Last_Index loop
      Put_Line("V(" & Natural'Image(I) & ") = " & Integer'Image(V.Element(Index => I)));
   end loop;

   -- Delete element at position 1
   V.Delete(Index => 1);

   -- Clear the vector
   V.Clear;
end Vector_Example;
```

---

### **Vector-Specific Features**

- **Random Access**: Use `Element(Index => N)` to access elements by index.
- **Capacity Management**: Vectors automatically resize but can be pre-allocated with `Reserve_Capacity`.
- **Slicing**: Use `Slice` to extract a sub-vector.

---

## **4. Ada.Containers.Doubly\_Linked\_Lists**

**Doubly Linked Lists** are **dynamic sequences** where elements are stored in **nodes** linked via pointers. They are ideal for **frequent insertions/deletions** at arbitrary positions.

### **Declaration**

```ada
with Ada.Containers.Indefinite_Doubly_Linked_Lists;

package String_Lists is new Ada.Containers.Indefinite_Doubly_Linked_Lists(
   Element_Type => String);
use String_Lists;
```

---

### **Key Operations**


| Operation           | Description                        | Example                                     |
| ------------------- | ---------------------------------- | ------------------------------------------- |
| **`Append`**        | Add an element to the end.         | `L.Append("Hello");`                        |
| **`Prepend`**       | Add an element to the beginning.   | `L.Prepend("World");`                       |
| **`Insert`**        | Insert an element before a cursor. | `L.Insert(Before => C, New_Item => "Ada");` |
| **`Delete`**        | Remove an element at a cursor.     | `L.Delete(C);`                              |
| **`First/Last`**    | Get cursor to first/last element.  | `C := L.First;`                             |
| **`Next/Previous`** | Move cursor forward/backward.      | `C := L.Next(C);`                           |
| **`Has_Element`**   | Check if cursor is valid.          | `if L.Has_Element(C) then ...`              |
| **`Element`**       | Get element at cursor.             | `S := L.Element(C);`                        |
| **`Length`**        | Number of elements.                | `N := L.Length;`                            |
| **`Clear`**         | Remove all elements.               | `L.Clear;`                                  |
| **`Reverse`**       | Reverse the list.                  | `L.Reverse;`                                |


---

### **Example: Using Doubly Linked Lists**

```ada
with Ada.Containers.Indefinite_Doubly_Linked_Lists;
with Ada.Text_IO; use Ada.Text_IO;

procedure List_Example is
   -- Instantiate a list of strings
   package String_Lists is new Ada.Containers.Indefinite_Doubly_Linked_Lists(
      Element_Type => String);
   use String_Lists;

   L : List;
   C : Cursor;
begin
   -- Append elements
   L.Append("Ada");
   L.Append("is");
   L.Append("awesome");

   -- Iterate over the list
   C := L.First;
   while Has_Element(C) loop
      Put_Line(Element(C));
      C := Next(C);
   end loop;

   -- Insert at the beginning
   L.Prepend("Hello");

   -- Delete the first element
   C := L.First;
   L.Delete(C);

   -- Clear the list
   L.Clear;
end List_Example;
```

---

### **List-Specific Features**

- **Bidirectional Traversal**: Use `Next` and `Previous` to move forward/backward.
- **Efficient Insertions/Deletions**: O(1) for operations at the ends or with a cursor.
- **No Random Access**: Unlike vectors, lists do not support index-based access.

---

## **5. Ada.Containers.Hashed\_Maps**

**Hashed Maps** are **associative containers** that store **key-value pairs** with **fast lookup** (average O(1) time complexity). They are ideal for **dictionaries, caches, or symbol tables**.

### **Declaration**

```ada
with Ada.Containers.Indefinite_Hashed_Maps;
with Ada.Strings.Hash;

-- String keys are indefinite, so use the Indefinite_ version;
-- Ada.Strings.Hash is the standard hash function for String
package String_To_Integer_Maps is new Ada.Containers.Indefinite_Hashed_Maps(
   Key_Type        => String,
   Element_Type    => Integer,
   Hash            => Ada.Strings.Hash,
   Equivalent_Keys => "=");
use String_To_Integer_Maps;
```

- **`Key_Type`**: Type of the keys (must support hashing and equality).
- **`Element_Type`**: Type of the values.
- **`Hash`**: Hash function for keys (must return `Hash_Type`).
- **`Equivalent_Keys`**: Equality function for keys.

---

### **Key Operations**


| Operation      | Description                         | Example                                      |
| -------------- | ----------------------------------- | -------------------------------------------- |
| **`Insert`**   | Insert a key-value pair.            | `M.Insert(Key => "Ada", New_Item => 1983);`  |
| **`Include`**  | Insert or replace a key-value pair. | `M.Include(Key => "Ada", New_Item => 2023);` |
| **`Delete`**   | Remove a key-value pair.            | `M.Delete(Key => "Ada");`                    |
| **`Find`**     | Find a key and return a cursor.     | `C := M.Find(Key => "Ada");`                 |
| **`Contains`** | Check if a key exists.              | `if M.Contains(Key => "Ada") then ...`       |
| **`Element`**  | Get the value for a key.            | `I := M.Element(Key => "Ada");`              |
| **`Length`**   | Number of key-value pairs.          | `N := M.Length;`                             |
| **`Clear`**    | Remove all key-value pairs.         | `M.Clear;`                                   |
| **`Iterate`**  | Loop over all key-value pairs.      | `M.Iterate(Process'Access);`                 |


---

### **Example: Using Hashed Maps**

```ada
with Ada.Containers.Indefinite_Hashed_Maps;
with Ada.Text_IO; use Ada.Text_IO;

procedure Map_Example is
   -- Define a hash function for String
   function Hash (Key : String) return Ada.Containers.Hash_Type is
   begin
      return Ada.Containers.Hash_Type(Key'Length);  -- poor hash: use Ada.Strings.Hash in real code
   end Hash;

   -- Instantiate a map from String to Integer
   package String_To_Integer_Maps is new Ada.Containers.Indefinite_Hashed_Maps(
      Key_Type        => String,
      Element_Type    => Integer,
      Hash            => Hash,
      Equivalent_Keys => "=");
   use String_To_Integer_Maps;

   M : Map;
   C : Cursor;
begin
   -- Insert key-value pairs
   M.Insert(Key => "Ada", New_Item => 1983);
   M.Insert(Key => "C", New_Item => 1972);
   M.Insert(Key => "Python", New_Item => 1991);

   -- Check if a key exists
   if M.Contains(Key => "Ada") then
      Put_Line("Ada's value: " & Integer'Image(M.Element(Key => "Ada")));
   end if;

   -- Iterate over the map
   C := M.First;
   while Has_Element(C) loop
      Put_Line(Key(C) & " => " & Integer'Image(Element(C)));
      C := Next(C);
   end loop;

   -- Delete a key
   M.Delete(Key => "C");

   -- Clear the map
   M.Clear;
end Map_Example;
```

---

### **Map-Specific Features**

- **Fast Lookup**: O(1) average time complexity for `Find`, `Contains`, and `Element`.
- **Custom Hashing**: Provide your own hash function for complex keys.
- **Key Uniqueness**: Keys must be unique (use `Include` to replace existing keys).

---

## **6. Ada.Containers.Ordered\_Maps**

**Ordered Maps** are **sorted associative containers** that store **key-value pairs** in **ascending order** based on a **comparison function**. They are ideal for **ordered dictionaries or sorted tables**.

### **Declaration**

```ada
with Ada.Containers.Indefinite_Ordered_Maps;

package Ordered_String_To_Integer_Maps is new Ada.Containers.Indefinite_Ordered_Maps(
   Key_Type        => String,
   Element_Type    => Integer,
   "<"             => "<");  -- Use default string comparison
use Ordered_String_To_Integer_Maps;
```

- **`Key_Type`**: Type of the keys (must support ordering via `<`).
- **`Element_Type`**: Type of the values.
- **`"<"`**: Comparison function for keys.

---

### **Key Operations**

Same as `Hashed_Maps`, but with **sorted iteration** (elements are traversed in order).


| Operation     | Description                        | Example                       |
| ------------- | ---------------------------------- | ----------------------------- |
| **`Floor`**   | Find the largest key ≤ given key.  | `C := M.Floor(Key => "B");`   |
| **`Ceiling`** | Find the smallest key ≥ given key. | `C := M.Ceiling(Key => "B");` |


---

### **Example: Using Ordered Maps**

```ada
with Ada.Containers.Indefinite_Ordered_Maps;
with Ada.Text_IO; use Ada.Text_IO;

procedure Ordered_Map_Example is
   -- Instantiate an ordered map from String to Integer
   package Ordered_Maps is new Ada.Containers.Indefinite_Ordered_Maps(
      Key_Type     => String,
      Element_Type => Integer,
      "<"          => "<");
   use Ordered_Maps;

   M : Map;
   C : Cursor;
begin
   -- Insert key-value pairs (automatically sorted)
   M.Insert(Key => "Zebra", New_Item => 1);
   M.Insert(Key => "Apple", New_Item => 2);
   M.Insert(Key => "Banana", New_Item => 3);

   -- Iterate in order
   C := M.First;
   while Has_Element(C) loop
      Put_Line(Key(C) & " => " & Integer'Image(Element(C)));
      C := Next(C);
   end loop;
end Ordered_Map_Example;
```

**Output:**

```
Apple =>  2
Banana =>  3
Zebra =>  1
```

---

## **7. Ada.Containers.Hashed\_Sets**

**Hashed Sets** are **unordered collections** of **unique elements** with **fast lookup** (average O(1) time complexity). They are ideal for **membership testing or deduplication**.

### **Declaration**

```ada
with Ada.Containers.Hashed_Sets;

function Hash (Element : Integer) return Ada.Containers.Hash_Type is
begin
   return Ada.Containers.Hash_Type(abs Element);
end Hash;

package Integer_Sets is new Ada.Containers.Hashed_Sets(
   Element_Type => Integer,
   Hash         => Hash,
   Equivalent_Elements => "=");
use Integer_Sets;
```

---

### **Key Operations**


| Operation      | Description                              | Example                      |
| -------------- | ---------------------------------------- | ---------------------------- |
| **`Insert`**   | Add an element (if not already present). | `S.Insert(42);`              |
| **`Include`**  | Add or replace an element.               | `S.Include(42);`             |
| **`Delete`**   | Remove an element.                       | `S.Delete(42);`              |
| **`Find`**     | Find an element and return a cursor.     | `C := S.Find(42);`           |
| **`Contains`** | Check if an element exists.              | `if S.Contains(42) then ...` |
| **`Length`**   | Number of elements.                      | `N := S.Length;`             |
| **`Clear`**    | Remove all elements.                     | `S.Clear;`                   |


---

### **Example: Using Hashed Sets**

```ada
with Ada.Containers.Hashed_Sets;
with Ada.Text_IO; use Ada.Text_IO;

procedure Set_Example is
   -- Define a hash function for Integer
   function Hash (Element : Integer) return Ada.Containers.Hash_Type is
   begin
      return Ada.Containers.Hash_Type(Element);
   end Hash;

   -- Instantiate a set of integers
   package Integer_Sets is new Ada.Containers.Hashed_Sets(
      Element_Type => Integer,
      Hash         => Hash,
      Equivalent_Elements => "=");
   use Integer_Sets;

   S : Set;
   C : Cursor;
begin
   -- Insert elements
   S.Insert(10);
   S.Insert(20);
   S.Insert(30);
   S.Insert(20);  -- Duplicate, ignored

   -- Check if an element exists
   if S.Contains(20) then
      Put_Line("20 is in the set.");
   end if;

   -- Iterate over the set
   C := S.First;
   while Has_Element(C) loop
      Put_Line(Integer'Image(Element(C)));
      C := Next(C);
   end loop;

   -- Delete an element
   S.Delete(20);

   -- Clear the set
   S.Clear;
end Set_Example;
```

---

## **8. Ada.Containers.Ordered\_Sets**

**Ordered Sets** are **sorted collections** of **unique elements** based on a **comparison function**. They are ideal for **sorted unique lists**.

### **Declaration**

```ada
with Ada.Containers.Ordered_Sets;

package Ordered_Integer_Sets is new Ada.Containers.Ordered_Sets(
   Element_Type => Integer,
   "<"          => "<");
use Ordered_Integer_Sets;
```

---

### **Key Operations**

Same as `Hashed_Sets`, but with **sorted iteration** and additional operations like `Floor` and `Ceiling`.

---

## **9. Generic Parameters for Containers**

All containers in `Ada.Containers` are **generic** and require **formal parameters** to be instantiated. Here’s a breakdown of the most common parameters:


| Parameter             | Description                       | Example                                  |
| --------------------- | --------------------------------- | ---------------------------------------- |
| **`Element_Type`**    | Type of elements stored.          | `Integer`, `String`, custom types        |
| **`Index_Type`**      | Type for indexing (Vectors only). | `Natural`, `Positive`                    |
| **`Key_Type`**        | Type of keys (Maps only).         | `String`, `Integer`                      |
| **`Hash`**            | Hash function for keys/elements.  | `function Hash(Key: T) return Hash_Type` |
| **`Equivalent_Keys`** | Equality function for keys.       | `"="`                                    |
| **`"<"`**             | Comparison function for ordering. | `"<"`                                    |


---

### **Custom Hash Functions**

For **custom types**, you must define a **hash function** that returns a `Hash_Type`:

```ada
with Ada.Containers;

function Hash (P : Person) return Ada.Containers.Hash_Type is
begin
   return Ada.Containers.Hash_Type(P.ID);  -- Hash by ID
end Hash;
```

---

### **Custom Equality Functions**

For **custom types**, you may need to define **equality** if the default `"="` is not sufficient:

```ada
function Equivalent_Persons (Left, Right : Person) return Boolean is
begin
   return Left.ID = Right.ID;
end Equivalent_Persons;
```

---

## **10. Iteration and Cursors**

All containers support **iteration** using cursors. The general pattern is:

```ada
C := Container.First;
while Has_Element(C) loop
   -- Process Container.Element(C)
   C := Next(C);
end loop;
```

---

### **`Iterate` Subprogram**

You can also use the `Iterate` procedure to loop over all elements:

```ada
procedure Process_Element (Position : Cursor) is
begin
   Put_Line(Integer'Image(Element(Position)));
end Process_Element;

-- Usage
Container.Iterate(Process_Element'Access);
```

---

### **Example: Iterating Over a Vector**

```ada
with Ada.Containers.Vectors;
with Ada.Text_IO; use Ada.Text_IO;

procedure Iterate_Vector is
   package Integer_Vectors is new Ada.Containers.Vectors(
      Index_Type   => Natural,
      Element_Type => Integer);
   use Integer_Vectors;

   V : Vector;
   C : Cursor;
begin
   V.Append(1);
   V.Append(2);
   V.Append(3);

   -- Iterate using a cursor
   C := V.First;
   while Has_Element(C) loop
      Put_Line(Integer'Image(Element(C)));
      C := Next(C);
   end loop;
end Iterate_Vector;
```

---

## **11. Memory Management**

- **Automatic Management**: Containers **automatically allocate and deallocate memory** as elements are added/removed.
- **No Manual `new`/`delete`**: Unlike raw pointers, containers handle memory for you.
- **Controlled Types**: Containers are **controlled types**, so memory is freed when the container goes out of scope.

---

### **Example: Memory-Safe Usage**

```ada
procedure Memory_Safe is
   package Integer_Vectors is new Ada.Containers.Vectors(
      Index_Type   => Natural,
      Element_Type => Integer);
   use Integer_Vectors;

   V : Vector;
begin
   V.Append(1);
   V.Append(2);
   -- Memory is automatically managed
end Memory_Safe;
-- V is automatically deallocated here
```

---

## **12. Performance Considerations**


| Container                | Insertion      | Deletion | Lookup   | Traversal | Memory Overhead            |
| ------------------------ | -------------- | -------- | -------- | --------- | -------------------------- |
| **Vector**               | O(1) amortized | O(n)     | O(1)     | O(1)      | Low                        |
| **Doubly\_Linked\_List** | O(1)           | O(1)     | O(n)     | O(1)      | Medium (per-node pointers) |
| **Hashed\_Map**          | O(1) avg       | O(1) avg | O(1) avg | O(n)      | Medium (hash table)        |
| **Ordered\_Map**         | O(log n)       | O(log n) | O(log n) | O(n)      | Medium (tree structure)    |
| **Hashed\_Set**          | O(1) avg       | O(1) avg | O(1) avg | O(n)      | Medium (hash table)        |
| **Ordered\_Set**         | O(log n)       | O(log n) | O(log n) | O(n)      | Medium (tree structure)    |


---

### **Choosing the Right Container**


| Use Case                                                 | Recommended Container |
| -------------------------------------------------------- | --------------------- |
| **Sequential access, random access by index**            | `Vector`              |
| **Frequent insertions/deletions at arbitrary positions** | `Doubly_Linked_List`  |
| **Fast key-value lookups (unordered)**                   | `Hashed_Map`          |
| **Sorted key-value pairs**                               | `Ordered_Map`         |
| **Unique elements (unordered)**                          | `Hashed_Set`          |
| **Unique elements (sorted)**                             | `Ordered_Set`         |


---

## **13. Example: Word Frequency Counter**

```ada
with Ada.Containers.Hashed_Maps;
with Ada.Text_IO; use Ada.Text_IO;
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with Ada.Strings.Fixed; use Ada.Strings.Fixed;  -- Index on String

procedure Word_Frequency is
   -- Define a hash function for Unbounded_String
   function Hash (Key : Unbounded_String) return Ada.Containers.Hash_Type is
   begin
      return Ada.Containers.Hash_Type(Length(Key));
   end Hash;

   -- Instantiate a map from Unbounded_String to Integer
   package Word_Maps is new Ada.Containers.Hashed_Maps(
      Key_Type        => Unbounded_String,
      Element_Type    => Integer,
      Hash            => Hash,
      Equivalent_Keys => "=");
   use Word_Maps;

   M : Map;
   C : Cursor;
   Word : Unbounded_String;
   Count : Integer;

   -- Example input
   Input : String := "ada is great and ada is powerful";
   Start, End_Pos : Integer := 1;
begin
   -- Split input into words
   loop
      End_Pos := Index(Input(Start..Input'Last), " ");
      if End_Pos = 0 then
         Word := To_Unbounded_String(Input(Start..Input'Last));
         if M.Contains(Key => Word) then
            Count := M.Element(Key => Word);
            M.Include(Key => Word, New_Item => Count + 1);
         else
            M.Insert(Key => Word, New_Item => 1);
         end if;
         exit;
      else
         Word := To_Unbounded_String(Input(Start..End_Pos - 1));
         if M.Contains(Key => Word) then
            Count := M.Element(Key => Word);
            M.Include(Key => Word, New_Item => Count + 1);
         else
            M.Insert(Key => Word, New_Item => 1);
         end if;
         Start := End_Pos + 1;
      end if;
   end loop;

   -- Print word frequencies
   C := M.First;
   while Has_Element(C) loop
      Put_Line(To_String(Key(C)) & " => " & Integer'Image(Element(C)));
      C := Next(C);
   end loop;
end Word_Frequency;
```

**Output:**

```
is =>  2
and =>  1
ada =>  2
great =>  1
powerful =>  1
```

---

## **14. Example: Priority Queue (Using Ordered Sets)**

```ada
with Ada.Containers.Ordered_Sets;
with Ada.Text_IO; use Ada.Text_IO;

procedure Priority_Queue_Example is
   -- Define a priority type
   type Priority is range 1..10;

   -- Define a job type with priority ("task" is a reserved word)
   type Job is record
      ID : Integer;
      P  : Priority;
   end record;

   -- Define ordering for tasks (higher priority first)
   function "<" (Left, Right : Job) return Boolean is
   begin
      if Left.P = Right.P then
         return Left.ID < Right.ID;
      else
         return Left.P > Right.P;  -- Higher priority comes first
      end if;
   end "<";

   -- Instantiate an ordered set of tasks
   package Task_Queues is new Ada.Containers.Ordered_Sets(
      Element_Type => Job,
      "<"          => "<");
   use Task_Queues;

   Q : Set;
   C : Cursor;
begin
   -- Add tasks with priorities
   Q.Insert(Job'(ID => 1, P => 3));
   Q.Insert(Job'(ID => 2, P => 1));
   Q.Insert(Job'(ID => 3, P => 2));

   -- Process tasks in priority order
   C := Q.First;
   while Has_Element(C) loop
      declare
         T : Job := Element(C);
      begin
         Put_Line("Processing Task " & Integer'Image(T.ID) & " (Priority: " & Priority'Image(T.P) & ")");
      end;
      C := Next(C);
   end loop;
end Priority_Queue_Example;
```

**Output:**

```
Processing Task 1 (Priority:  3)
Processing Task 3 (Priority:  2)
Processing Task 2 (Priority:  1)
```

---

## **15. Best Practices**

### **✅ Do**

- **Use containers for dynamic data**: Prefer `Vectors` or `Lists` over manual arrays/linked lists.
- **Leverage cursors for iteration**: Avoid index-based loops for lists/maps.
- **Handle exceptions**: Containers may raise `Constraint_Error` or `Program_Error` for invalid operations.
- **Use `Has_Element`**: Always check if a cursor is valid before dereferencing.
- **Preallocate vectors**: Use `Reserve_Capacity` for vectors if you know the maximum size in advance.
- **Customize hashing/ordering**: Provide efficient hash/comparison functions for custom types.

### **❌ Avoid**

- **Assuming cursor validity**: Always check `Has_Element` before using a cursor.
- **Modifying containers during iteration**: Can invalidate cursors (use `Iterate` with a copy if needed).
- **Using raw pointers**: Containers are safer and more maintainable.
- **Ignoring memory overhead**: Containers like `Hashed_Maps` use more memory than arrays.
- **Reinventing the wheel**: Use standard containers instead of writing your own.

---

## **16. Common Pitfalls**


| Issue                                   | Solution                                                                       |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| **`Constraint_Error` on insertion**     | Ensure the container has enough capacity (use `Reserve_Capacity` for vectors). |
| **Invalid cursor access**               | Always check `Has_Element` before using a cursor.                              |
| **Duplicate keys in maps**              | Use `Include` to replace existing keys or check `Contains` first.              |
| **Slow lookups in ordered containers**  | Use `Hashed_Maps`/`Hashed_Sets` if order is not required.                      |
| **Memory leaks with cursors**           | Cursors are not pointers—no need to free them.                                 |
| **Assuming order in hashed containers** | Use `Ordered_Maps`/`Ordered_Sets` if order matters.                            |


---

## **17. Advanced Topics**

### **1. Controlling Memory Allocation**

The standard containers have **no allocator parameter** (there is no `Ada.Containers.Allocators`). To avoid the heap, use a **bounded** container:

```ada
with Ada.Containers.Bounded_Vectors;

-- The standard containers have no allocator parameter.
-- To avoid heap allocation, use a bounded container with a fixed capacity:
package Bounded_Int_Vectors is new Ada.Containers.Bounded_Vectors(
   Index_Type   => Natural,
   Element_Type => Integer);

V : Bounded_Int_Vectors.Vector(Capacity => 100);
```

---

### **2. Indefinite Containers**

For **indefinite types** (e.g., `String`, class-wide types), use the `Indefinite_` versions (Ada 2005+):

- **`Ada.Containers.Indefinite_Vectors`** with `Element_Type => String`.
- **`Ada.Containers.Indefinite_Hashed_Maps`** with `Key_Type => String`.

Example:

```ada
package String_Vectors is new Ada.Containers.Indefinite_Vectors(
   Index_Type   => Natural,
   Element_Type => String);
```

---

### **3. Container Aggregates (Ada 2022+)**

Ada 2022 introduces **container aggregates** for easier initialization:

```ada
-- Initialize a vector with elements (Ada 2022+)
V : Vector := [1, 2, 3, 4];
```

---

### **4. Parallel Iteration**

For **parallel processing**, you can use `Ada.Containers` with **Ada’s tasking** or **parallel loops** (Ada 2022+):

```ada
-- Parallel iteration (Ada 2022 syntax; GNAT 14 does not implement it yet)
parallel for E of V loop
   Process_Element (E);
end loop;
```

---

## **18. Comparison with Other Languages**


| Feature                | Ada (`Containers`) | C++ (STL)   | Java (Collections) | Python (Built-in) |
| ---------------------- | ------------------ | ----------- | ------------------ | ----------------- |
| **Type Safety**        | ✅ Compile-time     | ⚠️ Partial  | ✅ Compile-time     | ❌ Runtime         |
| **Memory Safety**      | ✅ Automatic        | ❌ Manual    | ✅ Automatic        | ✅ Automatic       |
| **Generic Containers** | ✅ Yes              | ✅ Yes       | ✅ Yes              | ✅ Yes             |
| **Iterators**          | ✅ Cursors          | ✅ Iterators | ✅ Iterators        | ✅ Iterators       |
| **Custom Hashing**     | ✅ Yes              | ✅ Yes       | ✅ Yes              | ✅ Yes             |
| **Ordered Containers** | ✅ Yes              | ✅ Yes       | ✅ Yes              | ✅ Yes             |
| **Performance**        | ✅ Optimized        | ✅ Optimized | ⚠️ JIT-dependent   | ⚠️ Interpreted    |
| **Extensibility**      | ✅ High             | ✅ High      | ✅ High             | ✅ High            |


---

## **19. Further Reading**

- [Ada Reference Manual (ARM) - Containers](https://www.ada-auth.org/standards/22rm/html/RM-A-18.html)
- [AdaCore: Containers Documentation](https://docs.adacore.com/live/wave/docs/html/lrm_ugn/html/lrm_ugn/containers.html)
- [Learn Ada: Containers](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#containers)
- [GNAT User’s Guide: Containers](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#containers)
- [Ada 2012 Containers Tutorial](https://www.adacore.com/uploads/documents/AdaCore-Containers-Tutorial.pdf)

---

## **20. FAQ**

### **Q: Can I use `Ada.Containers` with indefinite types (e.g., `String`)?**

A: Yes, but `String` is indefinite: use `Ada.Containers.Indefinite_Vectors` or `Ada.Containers.Indefinite_Hashed_Maps` (Ada 2005+), or store `Ada.Strings.Unbounded.Unbounded_String` in the ordinary containers.

### **Q: How do I sort a vector?**

A: Use `Ada.Containers.Generic_Sort` (from `Ada.Containers.Generic_Array_Sort` for arrays or implement a custom sort for vectors). Alternatively, copy elements to an array and sort it.

### **Q: Can I use `Ada.Containers` in embedded systems?**

A: Yes, but be mindful of **memory usage** (dynamic allocation may not be available on all embedded platforms). Use **static allocators** if needed.

### **Q: How do I find an element in a vector?**

A: Use a loop with `Element` and `Index`, or write a helper function:

```ada
function Find (V : Vector; E : Element_Type) return Cursor is
begin
   for I in V.First_Index .. V.Last_Index loop
      if V.Element(Index => I) = E then
         return V.To_Cursor(Index => I);
      end if;
   end loop;
   return No_Element;
end Find;
```

### **Q: Can I use `Ada.Containers` with limited types?**

A: No, containers require **assignable and copyable** types. For limited types, use **access types** or **custom containers**.

### **Q: How do I reserve capacity for a vector?**

A: Use `Reserve_Capacity`:

```ada
V.Reserve_Capacity(1000);
```

### **Q: Can I use `Ada.Containers` with multithreading?**

A: Containers are **not thread-safe by default**. Use **protected types** or **synchronized interfaces** for thread-safe access.

---

## **21. Summary**


| Container                | Description   | Use Case                         | Lookup   | Insertion      | Deletion |
| ------------------------ | ------------- | -------------------------------- | -------- | -------------- | -------- |
| **`Vector`**             | Dynamic array | Sequential access, random access | O(1)     | O(1) amortized | O(n)     |
| **`Doubly_Linked_List`** | Linked list   | Frequent insertions/deletions    | O(n)     | O(1)           | O(1)     |
| **`Hashed_Map`**         | Hash table    | Fast key-value lookups           | O(1) avg | O(1) avg       | O(1) avg |
| **`Ordered_Map`**        | Sorted tree   | Ordered key-value pairs          | O(log n) | O(log n)       | O(log n) |
| **`Hashed_Set`**         | Hash set      | Unique elements, fast lookups    | O(1) avg | O(1) avg       | O(1) avg |
| **`Ordered_Set`**        | Sorted set    | Unique elements, sorted          | O(log n) | O(log n)       | O(log n) |


---

> **💬 Discussion**:  
> Which `Ada.Containers` do you plan to use in your projects? Are there specific use cases (e.g., graphs, caches) you’d like to implement with these containers?