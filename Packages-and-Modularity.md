# Ada: Packages and Modularity

---

## **Overview**

Ada’s **packages** are the primary mechanism for achieving **modularity**, **encapsulation**, and **abstraction** in the language. They allow you to organize code into logical units, control visibility, and promote reusability. Packages are central to writing maintainable, large-scale Ada programs.

---

## **1. What Are Packages?**

A **package** in Ada is a **compilation unit** that groups related declarations (types, objects, subprograms) under a single namespace. Packages have two parts:

- **Specification (`*.ads`)**: Defines the **interface** of the package—what is visible to other units.
- **Body (`*.adb`)**: Contains the **implementation** of the subprograms and tasks declared in the specification.

### **Key Features**

- **Encapsulation**: Hide implementation details from users of the package.
- **Modularity**: Split large programs into manageable, independent modules.
- **Reusability**: Write once, use across multiple programs.
- **Separate Compilation**: Specifications and bodies can be compiled independently.

---

## **2. Package Specification (`*.ads`)**

The **specification** declares the **public interface** of the package—what other units can see and use.

### **Syntax**

```ada
package Package_Name is
   -- Declarations (types, constants, variables, subprograms)
   type Type_Name is ...;
   procedure Procedure_Name (Parameters);
   function Function_Name (Parameters) return Return_Type;
end Package_Name;
```

### **Example: `math_utils.ads`**

```ada
package Math_Utils is
   -- Public type
   type Vector is array (Integer range <>) of Float;

   -- Public subprograms
   function Dot_Product (A, B : Vector) return Float;
   procedure Normalize (V : in out Vector);

   -- Public constant
   Pi : constant Float := 3.14159;
end Math_Utils;
```

---

## **3. Package Body (`*.adb`)**

The **body** implements the subprograms declared in the specification. It may also contain **private declarations** (only visible within the package).

### **Syntax**

```ada
package body Package_Name is
   -- Implementation of subprograms
   procedure Procedure_Name (Parameters) is
   begin
      -- Code
   end Procedure_Name;

   function Function_Name (Parameters) return Return_Type is
   begin
      -- Code
   end Function_Name;
end Package_Name;
```

### **Example: `math_utils.adb`**

```ada
with Ada.Numerics.Elementary_Functions; use Ada.Numerics.Elementary_Functions;  -- Sqrt

package body Math_Utils is
   function Dot_Product (A, B : Vector) return Float is
      Result : Float := 0.0;
   begin
      for I in A'Range loop
         Result := Result + A(I) * B(I);
      end loop;
      return Result;
   end Dot_Product;

   procedure Normalize (V : in out Vector) is
      Length : Float := 0.0;
   begin
      for I in V'Range loop
         Length := Length + V(I) ** 2;
      end loop;
      Length := Sqrt(Length);
      for I in V'Range loop
         V(I) := V(I) / Length;
      end loop;
   end Normalize;
end Math_Utils;
```

---

## **4. Using Packages: The `with` Clause**

To use a package, you **`with`** it in your code. This makes its public declarations visible.

### **Syntax**

```ada
with Package_Name;
use Package_Name;  -- Optional: Avoids prefixing declarations with `Package_Name.`

procedure Main is
   -- Use declarations from Package_Name
begin
   null;
end Main;
```

### **Example: Using `Math_Utils`**

```ada
with Math_Utils; use Math_Utils;

procedure Test_Math is
   A, B : Vector := (1.0, 2.0, 3.0, 4.0);
   Result : Float;
begin
   Result := Dot_Product(A, B);
   Normalize(A);
end Test_Math;
```

> **⚠️ Note**: The `use` clause is optional. Without it, you must prefix declarations (e.g., `Math_Utils.Dot_Product`).

---

## **5. Private Types and Data Hiding**

Ada allows **private types** to hide implementation details from users of the package.

### **Syntax**

```ada
package Package_Name is
   type Private_Type is private;  -- Only the name is visible
   procedure Modify (X : in out Private_Type);
private
   -- Full definition (only visible within the package)
   type Private_Type is record
      Field1 : Integer;
      Field2 : Float;
   end record;
end Package_Name;
```

### **Example: `bank_account.ads`**

```ada
package Bank_Account is
   type Account is private;
   procedure Deposit (A : in out Account; Amount : Float);
   procedure Withdraw (A : in out Account; Amount : Float);
   function Balance (A : Account) return Float;
private
   type Account is record
      Owner : String(1..50);
      Current_Balance : Float := 0.0;
   end record;
end Bank_Account;
```

### **Implementation: `bank_account.adb`**

```ada
package body Bank_Account is
   procedure Deposit (A : in out Account; Amount : Float) is
   begin
      A.Current_Balance := A.Current_Balance + Amount;
   end Deposit;

   procedure Withdraw (A : in out Account; Amount : Float) is
   begin
      if Amount <= A.Current_Balance then
         A.Current_Balance := A.Current_Balance - Amount;
      else
         raise Constraint_Error with "Insufficient funds";
      end if;
   end Withdraw;

   function Balance (A : Account) return Float is
   begin
      return A.Current_Balance;
   end Balance;
end Bank_Account;
```

---

## **6. Child Packages (Hierarchical Packages)**

Ada supports **nested packages** (child packages) to organize related functionality hierarchically.

### **Syntax**

```ada
package Parent.Child is
   -- Declarations for the child package
end Parent.Child;
```

### **Example: `math_utils.vectors.ads`**

```ada
package Math_Utils.Vectors is
   function Cross_Product (A, B : Vector) return Vector;
end Math_Utils.Vectors;
```

### **Using Child Packages**

```ada
with Math_Utils.Vectors;
use Math_Utils.Vectors;

procedure Test is
   A, B, Result : Vector := (1.0, 0.0, 0.0);
begin
   Result := Cross_Product(A, B);
end Test;
```

> **📌 Tip**: Child packages are useful for **modularizing large libraries** (e.g., `Math_Utils.Vectors`, `Math_Utils.Matrices`).

---

## **7. Limited With Clauses (Avoiding Circular Dependencies)**

To break circular dependencies, use **`limited with`** to reference a package **without** making its declarations visible.

### **Syntax**

```ada
limited with Package_Name;
package Another_Package is
   type My_Type is access Package_Name.Some_Type;
end Another_Package;
```

### **When to Use**

- When you need to **declare an access type** pointing to a type in another package.
- When two packages **depend on each other** (e.g., `A` uses `B`, and `B` uses `A`).

---

## **8. Package Initialization and Finalization**

Ada allows **elaborate code** to run when a package is initialized or finalized.

### **Package Elaboration**

- The **specification** is elaborated first (types, constants, etc.).
- The **body** is elaborated next (subprograms, local variables).
- **`begin` block** in the body runs **once** when the package is elaborated.

### **Example: Initialization in `bank_account.adb`**

```ada
package body Bank_Account is
   -- ... (previous code)

   -- Initialization code
   Total_Accounts : Integer := 0;

begin
   -- Runs when the package is elaborated
   Total_Accounts := 0;
   Put_Line("Bank_Account package initialized");
end Bank_Account;
```

### **Finalization**

- Use **`Finalize`** or **controlled types** (`Finalize`, `Adjust`, `Initialize`) for cleanup.
- Example: Closing files, freeing memory.

---

## **9. Separate Compilation and File Structure**

Ada packages are typically split into **two files**:

```
project/
├── src/
│   ├── math_utils.ads   # Specification
│   └── math_utils.adb   # Body
└── main.adb
```

### **Compilation Workflow**

1. Compile the **specification** (`gprbuild math_utils.ads`).
2. Compile the **body** (`gprbuild math_utils.adb`).
3. Compile the **main program** (`gprbuild main.adb`).

> **💡 Tip**: Use **GNAT Project Files (`.gpr`)** to manage dependencies automatically.

---

## **10. Best Practices**

### **✅ Do**

- **Group related functionality** in packages (e.g., `Math_Utils`, `String_Utils`).
- **Use private types** to hide implementation details.
- **Document package interfaces** with comments in the specification.
- **Keep packages small and focused** (Single Responsibility Principle).
- **Use child packages** for hierarchical organization.

### **❌ Avoid**

- **Monolithic packages** (too many unrelated declarations).
- **Exposing internal types** (use `private` where possible).
- **Circular dependencies** (use `limited with` if necessary).
- **Global state** in packages (prefer parameters and return values).

---

## **11. Common Pitfalls**


| Issue                        | Solution                                                                |
| ---------------------------- | ----------------------------------------------------------------------- |
| **Circular dependencies**    | Use `limited with` or restructure packages.                             |
| **Missing `with` clause**    | Ensure all used packages are `with`ed.                                  |
| **Private type access**      | Only access private components within the package.                      |
| **Elaboration order issues** | Use `Elaborate_All` or `Elaborate_Body` pragmas.                        |
| **Name clashes**             | Use `use type` or fully qualify names (e.g., `Package_Name.Type_Name`). |


---

## **12. Example: Full Package Workflow**

### **Step 1: Define the Specification (`string_utils.ads`)**

```ada
package String_Utils is
   function To_Upper (S : String) return String;
   function Trim (S : String) return String;
end String_Utils;
```

### **Step 2: Implement the Body (`string_utils.adb`)**

```ada
package body String_Utils is
   function To_Upper (S : String) return String is
   begin
      return Result : String (S'Range) do
         for I in S'Range loop
            if S(I) in 'a'..'z' then
               Result(I) := Character'Val (Character'Pos(S(I)) - 32);
            else
               Result(I) := S(I);
            end if;
         end loop;
      end return;
   end To_Upper;

   function Trim (S : String) return String is
   begin
      -- Implementation of Trim
      return S; -- Simplified for example
   end Trim;
end String_Utils;
```

### **Step 3: Use the Package (`main.adb`)**

```ada
with String_Utils; use String_Utils;
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   Input : String := "  hello world  ";
   Output : constant String := To_Upper(Trim(Input));  -- String needs a size
begin
   Put_Line("Result: " & Output);
end Main;
```

### **Step 4: Compile and Run**

```bash
# Compile
 gprbuild string_utils.ads string_utils.adb main.adb

# Run
 ./main
```

---

## **13. Advanced Topics**

### **Generic Packages**

Packages can be **generic** to support reusable templates.

#### **Example: Generic Stack**

```ada
generic
   type Item is private;
package Stacks is
   type Stack is private;
   procedure Push (S : in out Stack; I : Item);
   procedure Pop (S : in out Stack; I : out Item);
private
   type Stack is array (1..100) of Item;
   Top : Integer := 0;
end Stacks;
```

#### **Instantiation**

```ada
package Integer_Stacks is new Stacks(Item => Integer);
```

### **Package Renaming**

Rename packages for clarity or to avoid name clashes.

```ada
package Math renames Math_Utils;
```

### **Pragmas for Packages**

- **`Pragma Pure`**: Package has no internal state (only constants and pure functions).
- **`Pragma Preelaborate`**: Package can be preelaborated (used in other preelaborated units).
- **`Pragma Elaborate_All`**: Ensures all units `with`ed by this package are elaborated first.

---

## **14. Real-World Use Cases**


| Use Case                 | Package Example                                |
| ------------------------ | ---------------------------------------------- |
| **Math Library**         | `Math_Utils` (vectors, matrices, trigonometry) |
| **String Manipulation**  | `String_Utils` (trim, split, replace)          |
| **File I/O**             | `File_Utils` (read/write, parsing)             |
| **Data Structures**      | `Lists`, `Maps`, `Stacks`                      |
| **Hardware Abstraction** | `GPIO`, `Sensors` (embedded systems)           |
| **Game Development**     | `Graphics`, `Physics`, `Audio`                 |


---

## **15. Further Reading**

- [Ada Reference Manual (ARM) - Packages](https://www.ada-auth.org/standards/22rm/html/RM-7-2.html)
- [AdaCore: Packages and Modularity](https://www.adacore.com/ada-answers/packages)
- [Learn Ada: Packages](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#packages-and-modularity)
- [GNAT User’s Guide: Managing Projects](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html)

---

## **16. FAQ**

### **Q: Can a package have multiple bodies?**

A: No, a package has **one specification** and **one body**. However, child packages can extend functionality.

### **Q: How do I make a package’s subprogram inline?**

A: Use the `Inline` pragma in the specification:

```ada
package Math_Utils is
   function Square (X : Float) return Float;
   pragma Inline (Square);
end Math_Utils;
```

### **Q: Can I have a package without a body?**

A: Yes, if the package only contains **type declarations, constants, or subprograms with no implementation** (e.g., generic packages).

### **Q: How do I handle errors in package subprograms?**

A: Use **exceptions** (e.g., `raise Constraint_Error with "Message";`).

### **Q: Are packages thread-safe?**

A: By default, **no**. Use **protected types** or **synchronized interfaces** for thread safety.

---

## **17. Summary**


| Concept                   | Description                                    |
| ------------------------- | ---------------------------------------------- |
| **Package Specification** | Defines the public interface (`*.ads`).        |
| **Package Body**          | Implements the subprograms (`*.adb`).          |
| **`with` Clause**         | Imports a package for use.                     |
| **Private Types**         | Hide implementation details.                   |
| **Child Packages**        | Organize related functionality hierarchically. |
| **`limited with`**        | Break circular dependencies.                   |
| **Elaboration**           | Initialization code in the `begin` block.      |
| **Generic Packages**      | Reusable templates for types/subprograms.      |


---

> **💬 Discussion**: How do you currently organize your Ada code? Are there specific challenges with modularity you’d like to address?