# Ada: Generics

---

## **Overview**

**Generics** in Ada allow you to write **reusable, type-agnostic code** that can operate on **any type** or **set of types** without sacrificing type safety. They are Ada’s answer to **templates** in C++ or **generics** in other languages, but with **strong typing** and **compile-time customization**.

Generics enable you to:

- Write **one implementation** that works for **multiple types** (e.g., a `Stack` that works for `Integer`, `Float`, or custom types).
- **Parameterize** not just types, but also **values, subprograms, and even packages**.
- Maintain **type safety** and **readability** while avoiding code duplication.

---

## **1. Why Use Generics?**


| Problem              | Solution with Generics                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------ |
| **Code Duplication** | Write a single generic unit (e.g., a `Sort` procedure) that works for any comparable type. |
| **Type Safety**      | Ensure operations are valid for the instantiated type at compile time.                     |
| **Flexibility**      | Customize behavior via **formal parameters** (types, subprograms, etc.).                   |
| **Reusability**      | Share generic units across projects (e.g., data structures like `Lists`, `Maps`).          |
| **Performance**      | No runtime overhead—generics are **expanded at compile time**.                             |


---

## **2. Generic Units in Ada**

Ada supports **two types of generic units**:

1. **Generic Subprograms** (functions or procedures).
2. **Generic Packages** (groups of related declarations).

Both are **templates** that are **instantiated** with **actual parameters** to produce **concrete units**.

---

## **3. Generic Subprograms**

### **Syntax**

```ada
generic
   -- Formal parameters (types, objects, subprograms)
   type Item is private;
   type Item_Array is array (Positive range <>) of Item;
   with function "<" (Left, Right : Item) return Boolean is <>;
procedure Generic_Sort (List : in out Item_Array);
```

### **Key Components**

- **`generic`**: Marks the start of a generic unit.
- **Formal Parameters**: Placeholders for types, objects, or subprograms (e.g., `type Item`, `with function "<"`).
- **Subprogram Declaration**: The generic subprogram itself (e.g., `Generic_Sort`).

---

### **Example: Generic `Swap` Procedure**

#### **Declaration**

```ada
generic
   type T is private;  -- Formal type parameter
procedure Swap (A, B : in out T);
```

#### **Implementation**

```ada
procedure Swap (A, B : in out T) is
   Temp : T;
begin
   Temp := A;
   A := B;
   B := Temp;
end Swap;
```

#### **Instantiation**

```ada
-- Instantiate for Integer
procedure Swap_Integer is new Swap(T => Integer);

-- Instantiate for Float
procedure Swap_Float is new Swap(T => Float);
```

#### **Usage**

```ada
procedure Test_Swap is
   X : Integer := 10;
   Y : Integer := 20;
begin
   Swap_Integer(X, Y);
   -- X = 20, Y = 10
end Test_Swap;
```

---

## **4. Generic Packages**

Generic packages are **templates for packages** that can be instantiated with actual types or values.

### **Syntax**

```ada
generic
   -- Formal parameters
   type Item is private;
   Size : Integer := 100;
package Generic_Stack is
   type Stack is private;
   procedure Push (S : in out Stack; I : Item);
   procedure Pop (S : in out Stack; I : out Item);
private
   type Item_Array is array (1..Size) of Item;
   type Stack is record
      Data : Item_Array;
      Top  : Natural := 0;   -- each stack has its own top
   end record;
end Generic_Stack;
```

---

### **Example: Generic Stack Package**

#### **Specification (`generic_stack.ads`)**

```ada
generic
   type Item is private;  -- Formal type parameter
   Size : Integer := 100; -- Formal value parameter (default = 100)
package Generic_Stack is
   type Stack is private;
   procedure Push (S : in out Stack; I : Item);
   procedure Pop (S : in out Stack; I : out Item);
   function Is_Empty (S : Stack) return Boolean;
   function Is_Full (S : Stack) return Boolean;
   Stack_Overflow, Stack_Underflow : exception;
private
   type Item_Array is array (1..Size) of Item;
   type Stack is record
      Data : Item_Array;
      Top  : Natural := 0;   -- each stack has its own top
   end record;
end Generic_Stack;
```

#### **Body (`generic_stack.adb`)**

```ada
package body Generic_Stack is
   procedure Push (S : in out Stack; I : Item) is
   begin
      if Is_Full(S) then
         raise Stack_Overflow;
      end if;
      S.Top := S.Top + 1;
      S.Data(S.Top) := I;
   end Push;

   procedure Pop (S : in out Stack; I : out Item) is
   begin
      if Is_Empty(S) then
         raise Stack_Underflow;
      end if;
      I := S.Data(S.Top);
      S.Top := S.Top - 1;
   end Pop;

   function Is_Empty (S : Stack) return Boolean is
   begin
      return S.Top = 0;
   end Is_Empty;

   function Is_Full (S : Stack) return Boolean is
   begin
      return S.Top = Size;
   end Is_Full;
end Generic_Stack;
```

#### **Instantiation**

```ada
-- Instantiate for Integer (default size = 100)
package Integer_Stack is new Generic_Stack(Item => Integer);

-- Instantiate for Float with custom size
package Float_Stack is new Generic_Stack(Item => Float, Size => 200);
```

#### **Usage**

```ada
with Integer_Stack; use Integer_Stack;

procedure Test_Stack is
   S : Stack;
   X : Integer;
begin
   Push(S, 42);
   Push(S, 100);
   Pop(S, X); -- X = 100
end Test_Stack;
```

---

## **5. Formal Parameters**

Formal parameters define the **placeholders** in a generic unit. They can be:


| Type                          | Example                                        | Description                                                       |
| ----------------------------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| **`type`**                    | `type T is private;`                           | Any type (private = only operations defined for `T` are allowed). |
| **`type` with constraints**   | `type T is range <>;`                          | Signed integer type with unspecified range.                       |
| **`type` with discriminants** | `type T (<>) is private;`                      | Type with unknown discriminants.                                  |
| **`type` with interfaces**    | `type T is interface;`                         | Formal interface type.                                            |
| **Objects**                   | `Size : Integer := 100;`                       | Value parameter with default.                                     |
| **Subprograms**               | `with function "<" (A, B : T) return Boolean;` | Formal function parameter.                                        |
| **Packages**                  | `with package P is new Some_Package (<>);`     | Formal package parameter.                                         |


---

### **Common Formal Parameter Types**

#### **1. Formal Type Parameters**

```ada
generic
   type T is private;          -- Any type (no operations assumed)
   type Index is range <>;     -- Any integer type
   type Element is (<>);       -- Any discrete type
   type Array_Type is array (Index range <>) of Element;
```

#### **2. Formal Subprogram Parameters**

```ada
generic
   type T is private;
   with function "=" (Left, Right : T) return Boolean is <>;
   -- Requires "=" to be defined for T
```

#### **3. Formal Package Parameters**

```ada
generic
   with package Math is new Some_Math_Package (<>);
   -- Requires a package matching Some_Math_Package's interface
```

---

## **6. Constraints on Formal Types**

You can **constrain** formal types to ensure they support required operations:


| Constraint            | Example                                        | Purpose                                                 |
| --------------------- | ---------------------------------------------- | ------------------------------------------------------- |
| **`private`**         | `type T is private;`                           | No assumptions about `T` (only equality by default).    |
| **`limited private`** | `type T is limited private;`                   | No assignment or equality (e.g., for controlled types). |
| **`range <>`**        | `type T is range <>;`                          | Any signed integer type.                                |
| **`mod <>`**          | `type T is mod <>;`                            | Any modular integer type.                               |
| **`digits <>`**       | `type T is digits <>;`                         | Any floating-point type.                                |
| **`delta <>`**        | `type T is delta <>;`                          | Any fixed-point type.                                   |
| **`(<>)`**            | `type T is (<>);`                              | Any discrete type (e.g., `Integer`, `Boolean`, `Enum`). |
| **`array`**           | `type T is array (Index range <>) of Element;` | Any array type.                                         |
| **`access`**          | `type T is access Some_Type;`                  | Any access (pointer) type.                              |


---

### **Example: Generic Sort with Ordering**

#### **Declaration**

```ada
generic
   type T is private;
   type T_Array is array (Positive range <>) of T;
   with function "<" (Left, Right : T) return Boolean is <>;
procedure Generic_Sort (List : in out T_Array);
```

#### **Implementation**

```ada
procedure Generic_Sort (List : in out T_Array) is
   -- Bubble sort implementation
begin
   for I in List'First..List'Last - 1 loop
      for J in List'First..List'Last - I loop
         if List(J + 1) < List(J) then  -- only "<" is available
            -- Swap List(J) and List(J + 1)
            declare
               Temp : T := List(J);
            begin
               List(J) := List(J + 1);
               List(J + 1) := Temp;
            end;
         end if;
      end loop;
   end loop;
end Generic_Sort;
```

#### **Instantiation**

```ada
-- Instantiate for Integer
procedure Sort_Integer is new Generic_Sort(T => Integer);

-- Instantiate for a custom type (must define "<")
type Person is record
   Name : String(1..50);
   Age : Integer;
end record;

function "<" (A, B : Person) return Boolean is
begin
   return A.Age < B.Age;
end "<";

procedure Sort_Person is new Generic_Sort(T => Person);
```

---

## **7. Generic Child Packages**

You can extend generic packages with **child packages**, which can also be generic.

### **Example: Generic Stack with Child Package**

#### **Parent Package (`generic_stack.ads`)**

```ada
generic
   type Item is private;
   Size : Integer := 100;
package Generic_Stack is
   type Stack is private;
   procedure Push (S : in out Stack; I : Item);
   procedure Pop (S : in out Stack; I : out Item);
private
   type Item_Array is array (1..Size) of Item;
   type Stack is record
      Data : Item_Array;
      Top  : Natural := 0;   -- each stack has its own top
   end record;
end Generic_Stack;
```

#### **Child Package (`generic_stack.operations.ads`)**

```ada
generic  -- no new formals: Item and Size come from the parent
package Generic_Stack.Operations is
   function Stack_Size (S : Stack) return Integer;
   procedure Clear (S : in out Stack);
end Generic_Stack.Operations;
```

#### **Instantiation**

```ada
package Integer_Stack is new Generic_Stack(Item => Integer);
package Integer_Stack_Ops is new Integer_Stack.Operations;
```

---

## **8. Default Generic Parameters**

You can provide **default values** for generic parameters to make instantiation easier.

### **Example: Default Stack Size**

```ada
generic
   type Item is private;
   Size : Integer := 100;  -- Default size
package Generic_Stack is
   -- ...
end Generic_Stack;

-- Instantiation without specifying Size (uses default 100)
package Integer_Stack is new Generic_Stack(Item => Integer);

-- Instantiation with custom Size
package Big_Integer_Stack is new Generic_Stack(Item => Integer, Size => 1000);
```

---

## **9. Generic Formal Packages**

You can pass **packages** as formal parameters to generics. This is useful for **abstracting over interfaces** or **providing implementations** at instantiation time.

### **Example: Generic Package with Formal Package Parameter**

#### **Formal Package Declaration**

```ada
generic
   type T is private;
   with package Math is new Math_Ops(T);  -- Formal package parameter
   type T_Array is array (Positive range <>) of T;
package Generic_Stats is
   function Mean (Data : T_Array) return T;
end Generic_Stats;
```

#### **Math\_Ops Package (Expected Interface)**

```ada
generic
   type T is private;
package Math_Ops is
   function "+" (A, B : T) return T;
   function "/" (A, B : T) return T;
end Math_Ops;
```

#### **Instantiation**

```ada
-- Define Math_Ops for Float
package Float_Math is new Math_Ops(T => Float);

-- Instantiate Generic_Stats with Float_Math
package Float_Stats is new Generic_Stats(T => Float, Math => Float_Math);
```

---

## **10. Generic Instantiation Rules**

1. **All formal parameters must be provided** unless they have defaults.
2. **Actual parameters must match the constraints** of the formal parameters (e.g., if `T` is `range <>`, the actual type must be an integer type).
3. **Instantiation creates a new unit** (e.g., `Integer_Stack` is a distinct package from `Float_Stack`).
4. **Instantiation can occur in any declarative region** (package, subprogram, block).
5. **You cannot instantiate a generic unit with itself** (no recursive instantiation).

---

## **11. Common Use Cases for Generics**


| Use Case                    | Example                                         |
| --------------------------- | ----------------------------------------------- |
| **Data Structures**         | Generic `Stack`, `Queue`, `List`, `Map`.        |
| **Algorithms**              | Generic `Sort`, `Search`, `Merge`.              |
| **Type-Safe Containers**    | Generic `Vector`, `Matrix`, `Hash_Table`.       |
| **I/O Libraries**           | Generic `Read`/`Write` for custom types.        |
| **Mathematical Operations** | Generic `Matrix_Multiply` for any numeric type. |
| **Embedded Systems**        | Generic `Device_Driver` for different hardware. |


---

## **12. Example: Generic Linked List**

### **Specification (`generic_list.ads`)**

```ada
generic
   type Item is private;
package Generic_List is
   type List is private;
   type Node is private;
   type Pointer is access Node;

   procedure Insert (L : in out List; I : Item);
   procedure Delete (L : in out List; I : Item);
   function Contains (L : List; I : Item) return Boolean;
private
   type List is access Node;
   type Node is record
      Data : Item;
      Next : List;
   end record;
end Generic_List;
```

### **Body (`generic_list.adb`)**

```ada
package body Generic_List is
   procedure Insert (L : in out List; I : Item) is
      New_Node : List := new Node'(Data => I, Next => L);
   begin
      L := New_Node;
   end Insert;

   procedure Delete (L : in out List; I : Item) is
      Current, Previous : List;
   begin
      if L = null then
         return;
      end if;
      if L.Data = I then
         L := L.Next;
         return;
      end if;
      Previous := L;
      Current := L.Next;
      while Current /= null loop
         if Current.Data = I then
            Previous.Next := Current.Next;
            return;
         end if;
         Previous := Current;
         Current := Current.Next;
      end loop;
   end Delete;

   function Contains (L : List; I : Item) return Boolean is
      Current : List := L;
   begin
      while Current /= null loop
         if Current.Data = I then
            return True;
         end if;
         Current := Current.Next;
      end loop;
      return False;
   end Contains;
end Generic_List;
```

### **Instantiation and Usage**

```ada
-- Instantiate for strings (Item must be a definite type, so not plain String)
package String_List is new Generic_List(Item => Unbounded_String);

procedure Test_List is
   L : String_List.List;
begin
   String_List.Insert(L, To_Unbounded_String("Hello"));
   String_List.Insert(L, To_Unbounded_String("World"));
   if String_List.Contains(L, To_Unbounded_String("Hello")) then
      Ada.Text_IO.Put_Line("Found!");
   end if;
end Test_List;
```

---

## **13. Generic vs. Non-Generic Code**


| Feature         | Generic Code                              | Non-Generic Code                           |
| --------------- | ----------------------------------------- | ------------------------------------------ |
| **Reusability** | High (works for any type)                 | Low (type-specific)                        |
| **Type Safety** | Compile-time checks                       | Runtime checks (if using `any` types)      |
| **Performance** | No overhead (expanded at compile time)    | May have overhead (e.g., dynamic dispatch) |
| **Code Size**   | Larger (multiple instantiations)          | Smaller (single implementation)            |
| **Flexibility** | High (customizable via formal parameters) | Low (fixed behavior)                       |


---

## **14. Best Practices**

### **✅ Do**

- **Use generics for reusable abstractions** (e.g., data structures, algorithms).
- **Constrain formal types** (e.g., `type T is range <>`) to ensure required operations are available.
- **Document formal parameters** clearly in the generic unit’s specification.
- **Provide default values** for generic parameters where sensible.
- **Use child packages** to extend generic packages modularly.
- **Test generic units with multiple types** to ensure correctness.

### **❌ Avoid**

- **Overusing generics** for simple cases where a non-generic solution suffices.
- **Assuming operations exist** for formal types without constraints (e.g., assuming `+` works for `T` without `with function "+"`).
- **Creating overly complex formal parameters** (keep it simple and focused).
- **Instantiating generics in loops or at runtime** (instantiation is a compile-time operation).
- **Ignoring performance implications** (each instantiation generates new code).

---

## **15. Common Pitfalls**


| Issue                                  | Solution                                                                          |
| -------------------------------------- | --------------------------------------------------------------------------------- |
| **Missing operations for formal type** | Use constraints (e.g., `with function "<"`) or `private` with limited operations. |
| **Circular dependencies in generics**  | Restructure code or use forward declarations.                                     |
| **Instantiation errors**               | Ensure actual parameters match formal parameter constraints.                      |
| **Code bloat from instantiations**     | Limit instantiations to necessary types.                                          |
| **Generic units in separate files**    | Use a **generic specification** (`.ads`) and **body** (`.adb`) for clarity.       |


---

## **16. Advanced Topics**

### **1. Generic Formal Subprograms with Defaults**

You can provide **default subprograms** for formal parameters:

```ada
generic
   type T is private;
   type T_Array is array (Positive range <>) of T;
   with function "<" (A, B : T) return Boolean is <>;
   -- Default to Standard."<" if not provided
package Generic_Sort is
   procedure Sort (List : in out T_Array);
end Generic_Sort;
```

### **2. Generic Formal Derived Types**

```ada
generic
   type T is tagged private;
package Generic_Extensions is
   type Extended_T is new T with private;
   -- Add new operations for Extended_T
private
   type Extended_T is new T with null record;
end Generic_Extensions;
```

### **3. Generic Formal Packages with `<>`**

Use `<>` to indicate that the actual package must match the formal package’s interface:

```ada
generic
   with package P is new Some_Interface (<>);
package Generic_Wrapper is
   -- Use P's operations
end Generic_Wrapper;
```

### **4. Generic Contracts (Ada 2012+)**

You can use **preconditions/postconditions** with generics:

```ada
generic
   type T is private;
   type T_Array is array (Positive range <>) of T;
   with function "<" (A, B : T) return Boolean is <>;
procedure Generic_Sort (List : in out T_Array)
   with Post => Is_Sorted(List);
```

---

## **17. Real-World Examples**

### **1. Ada Standard Library Generics**

Ada’s standard library includes many generic units:

- **`Ada.Containers.Doubly_Linked_Lists`**: Generic doubly-linked list.
- **`Ada.Containers.Vectors`**: Generic dynamic array.
- **`Ada.Containers.Hashed_Maps`**: Generic hash map.
- **`Ada.Text_IO.Complex_IO`**: Generic I/O for complex numbers.

### **2. Custom Generic Math Library**

```ada
generic
   type Number is digits <>;
package Generic_Math is
   function Add (A, B : Number) return Number;
   function Multiply (A, B : Number) return Number;
end Generic_Math;

-- Instantiate for Float
package Float_Math is new Generic_Math(Number => Float);

-- Instantiate for a custom floating-point type (digits <> does not accept fixed point)
type My_Float_Type is digits 12;
package My_Float_Math is new Generic_Math(Number => My_Float_Type);
```

### **3. Generic Event System**

```ada
generic
   type Event is tagged private;
   with procedure Handle (E : Event);
package Event_Manager is
   procedure Register_Handler (H : access procedure (E : Event));
   procedure Trigger_Event (E : Event);
end Event_Manager;
```

---

## **18. Performance Considerations**

- **Code Expansion**: Each instantiation generates **new code**, which can increase binary size.
- **Inlining**: Use `pragma Inline` for generic subprograms to avoid function call overhead.
- **Shared Generics**: For large projects, consider **pre-instantiating** generics for common types (e.g., `Integer`, `Float`) in a shared library.

---

## **19. Generics vs. Other Languages**


| Feature                  | Ada Generics                   | C++ Templates             | Java Generics                  | Rust Generics    |
| ------------------------ | ------------------------------ | ------------------------- | ------------------------------ | ---------------- |
| **Type Safety**          | ✅ Compile-time                 | ✅ Compile-time            | ⚠️ Runtime (type erasure)      | ✅ Compile-time   |
| **Performance**          | ✅ No overhead                  | ✅ No overhead             | ⚠️ Runtime overhead            | ✅ No overhead    |
| **Flexibility**          | ✅ High (subprograms, packages) | ✅ High                    | ❌ Limited (no primitive types) | ✅ High           |
| **Syntax**               | Explicit (`is new`)            | Implicit (angle brackets) | Explicit (`<T>`)               | Explicit (`<T>`) |
| **Separate Compilation** | ✅ Yes                          | ❌ No (header-only)        | ✅ Yes                          | ✅ Yes            |


---

## **20. Further Reading**

- [Ada Reference Manual (ARM) - Generics](https://www.ada-auth.org/standards/22rm/html/RM-12-1.html)
- [AdaCore: Generics in Ada](https://www.adacore.com/ada-answers/generics)
- [Learn Ada: Generics](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#generics)
- [GNAT User’s Guide: Generic Units](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#generic-units)
- [Ada 95 Rationale: Generics](http://www.ada-auth.org/standards/95rat/html/RAT-12.html)

---

## **21. FAQ**

### **Q: Can I instantiate a generic unit inside another generic unit?**

A: Yes! This is called **nested instantiation** and is commonly used for building complex abstractions.

### **Q: How do I make a generic unit work with a custom type?**

A: Ensure the custom type meets the **constraints** of the formal parameters (e.g., if the generic requires `"<"`, define `"<"` for your type).

### **Q: Can I use generics with limited types (e.g., `limited private`)?**

A: Yes, but you cannot use operations like assignment or equality unless explicitly allowed.

### **Q: How do I debug generic code?**

A: Instantiate the generic with a **concrete type** (e.g., `Integer`) and debug the resulting code.

### **Q: Are there any restrictions on generic parameters?**

A: Yes. For example:

- You cannot use **`access` types** as formal parameters in some contexts.
- **Formal subprograms** must match the expected profile (parameter types, return type).

### **Q: Can I have a generic unit with no formal parameters?**

A: Yes, but it’s equivalent to a non-generic unit. This is rarely useful.

---

## **22. Summary**


| Concept                 | Description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| **Generic Subprograms** | Reusable procedures/functions parameterized by types/values. |
| **Generic Packages**    | Reusable packages parameterized by types/values.             |
| **Formal Parameters**   | Placeholders for types, objects, subprograms, or packages.   |
| **Instantiation**       | Creating a concrete unit from a generic template (`is new`). |
| **Constraints**         | Rules for formal parameters (e.g., `private`, `range <>`).   |
| **Default Parameters**  | Optional values for generic parameters.                      |
| **Child Packages**      | Extend generic packages hierarchically.                      |
| **Formal Packages**     | Pass packages as parameters to generics.                     |


---

> **💬 Discussion**:  
> How do you plan to use generics in your Ada projects? Are there specific abstractions you’d like to generalize (e.g., data structures, algorithms)?