# Ada: **Ada.Numerics** – Math and Randomness

---

## **Overview**

**`Ada.Numerics`** is Ada’s **standard library** for **mathematical operations, numerical computing, and randomness**. It provides a **type-safe, portable, and precise** way to perform:

- **Elementary math** (e.g., trigonometry, logarithms, exponentials).
- **Special functions** are not part of the standard (see section 4 for importing them from C).
- **Complex number arithmetic** (e.g., addition, multiplication, polar/rectangular conversions).
- **Random number generation** (e.g., uniform, normal, discrete distributions).

Unlike lower-level math libraries (e.g., C’s `math.h`), `Ada.Numerics` is **strongly typed** and **designed for safety and clarity**, with built-in support for **generic types** (e.g., `Float`, `Long_Float`, custom floating-point types).

---

## **1. Why Use `Ada.Numerics`?**


| Feature             | Benefit                                                                                                                          |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Type Safety**     | Compile-time checks for mathematical operations (e.g., cannot take the log of a negative number without handling the exception). |
| **Portability**     | Works consistently across platforms (Windows, Linux, embedded systems).                                                          |
| **Precision**       | Supports **multiple floating-point types** (e.g., `Float`, `Long_Float`, `Long_Long_Float`).                                     |
| **Generics**        | Works with **any floating-point type** (e.g., custom `Float` types).                                                             |
| **Randomness**      | Built-in **pseudo-random number generators** (`Float_Random`, `Discrete_Random`); not for cryptography.                           |
| **Complex Numbers** | Native support for **complex arithmetic** (e.g., `a + bi`).                                                                      |


---

## **2. Package Structure**

`Ada.Numerics` is divided into **child packages** for different mathematical domains:

```
Ada.Numerics
├── Elementary_Functions       -- Float instance of Generic_Elementary_Functions (sin, cos, log, exp, ...)
├── Generic_Elementary_Functions -- The generic version, for any floating-point type
├── Generic_Complex_Types      -- Complex number types and operations (Complex_Types = Float instance)
│   └── Generic_Complex_Elementary_Functions -- Complex math (sin, cos, log, etc.)
├── Float_Random               -- Random Float values in 0.0 .. 1.0 (not generic)
└── Discrete_Random            -- Generic: random values of a discrete type (Integer, enums, etc.)
```

---

## **3. Ada.Numerics.Elementary\_Functions**

### **Overview**

Provides **basic mathematical functions** for **floating-point types** (e.g., `Float`, `Long_Float`). The generic version, `Ada.Numerics.Generic_Elementary_Functions`, works with any floating-point type; `Ada.Numerics.Elementary_Functions` is its ready-made instance for `Float`.

---

### **Declaration**

```ada
with Ada.Numerics.Generic_Elementary_Functions;

-- Instantiate for Float (or just use the ready-made Ada.Numerics.Elementary_Functions)
package Float_Functions is new Ada.Numerics.Generic_Elementary_Functions(Float);
use Float_Functions;
```

---

### **Trigonometric Functions**


| Function           | Description                                | Example                    |
| ------------------ | ------------------------------------------ | -------------------------- |
| **`Sin(X)`**       | Sine of `X` (radians).                     | `Sin(0.0)` = `0.0`         |
| **`Cos(X)`**       | Cosine of `X` (radians).                   | `Cos(0.0)` = `1.0`         |
| **`Tan(X)`**       | Tangent of `X` (radians).                  | `Tan(0.0)` = `0.0`         |
| **`Arcsin(X)`**    | Inverse sine (result in radians).          | `Arcsin(1.0)` = `π/2`      |
| **`Arccos(X)`**    | Inverse cosine (result in radians).        | `Arccos(0.0)` = `π/2`      |
| **`Arctan(X)`**    | Inverse tangent (result in radians).       | `Arctan(1.0)` = `π/4`      |
| **`Arctan(X, Y)`** | 2-argument arctangent (result in radians). | `Arctan(1.0, 1.0)` = `π/4` |
| **`Sinh(X)`**      | Hyperbolic sine.                           | `Sinh(0.0)` = `0.0`        |
| **`Cosh(X)`**      | Hyperbolic cosine.                         | `Cosh(0.0)` = `1.0`        |
| **`Tanh(X)`**      | Hyperbolic tangent.                        | `Tanh(0.0)` = `0.0`        |
| **`Arcsinh(X)`**   | Inverse hyperbolic sine.                   | `Arcsinh(0.0)` = `0.0`     |
| **`Arccosh(X)`**   | Inverse hyperbolic cosine.                 | `Arccosh(1.0)` = `0.0`     |
| **`Arctanh(X)`**   | Inverse hyperbolic tangent.                | `Arctanh(0.0)` = `0.0`     |


---

### **Exponential and Logarithmic Functions**


| Function           | Description                   | Example                    |
| ------------------ | ----------------------------- | -------------------------- |
| **`Exp(X)`**       | Exponential function (`e^X`). | `Exp(0.0)` = `1.0`         |
| **`Log(X)`**       | Natural logarithm (base `e`). | `Log(1.0)` = `0.0`         |
| **`Log(X, Base)`** | Logarithm with custom base.   | `Log(100.0, 10.0)` = `2.0` |
| **`Log(X, 2.0)`**  | Base-2 logarithm.             | `Log(8.0, 2.0)` = `3.0`    |
| **`Log(X, 10.0)`** | Base-10 logarithm.            | `Log(100.0, 10.0)` = `2.0` |
| **`Sqrt(X)`**      | Square root.                  | `Sqrt(4.0)` = `2.0`        |
| **`X ** (1.0/3.0)`** | Cube root (no `Cbrt` function). | `8.0 ** (1.0/3.0)` = `2.0` |
| **`**`**           | Exponentiation (`X ** Y`).    | `2.0 ** 3.0` = `8.0`       |


---

### **Rounding and Absolute Value Functions**


These are **attributes** of the floating-point type (and the `abs` operator), not functions of the package:

| Attribute                 | Description               | Example                         |
| ------------------------- | ------------------------- | ------------------------------- |
| **`Float'Floor(X)`**      | Largest integer ≤ `X`.    | `Float'Floor(3.7)` = `3.0`      |
| **`Float'Ceiling(X)`**    | Smallest integer ≥ `X`.   | `Float'Ceiling(3.2)` = `4.0`    |
| **`Float'Rounding(X)`**   | Round to nearest integer. | `Float'Rounding(3.5)` = `4.0`   |
| **`Float'Truncation(X)`** | Truncate fractional part. | `Float'Truncation(3.7)` = `3.0` |
| **`abs X`**               | Absolute value.           | `abs (-3.0)` = `3.0`            |


---

### **Example: Using Elementary Functions**

```ada
with Ada.Numerics.Generic_Elementary_Functions;
with Ada.Text_IO; use Ada.Text_IO;

procedure Math_Example is
   -- Instantiate for Float
   package Float_Funcs is new Ada.Numerics.Generic_Elementary_Functions(Float);
   use Float_Funcs;

   X : Float := 1.0;
   Y : Float;
begin
   -- Trigonometric functions
   Y := Sin(X);
   Put_Line("Sin(1.0) = " & Float'Image(Y));

   Y := Cos(X);
   Put_Line("Cos(1.0) = " & Float'Image(Y));

   -- Logarithmic functions
   Y := Log(Exp(X));
   Put_Line("Log(Exp(1.0)) = " & Float'Image(Y));

   -- Rounding (an attribute, not a function of the package)
   Y := Float'Rounding(3.7);
   Put_Line("Round(3.7) = " & Float'Image(Y));
end Math_Example;
```

---

## **4. Special Functions (not in the standard library)**

### **Overview**

Ada's standard library has **no** special-functions package. On GNAT you can import them from the C math library (`libm`), which provides:

- **Gamma functions** (generalized factorial).
- **Error functions** (probability, statistics).
- **Bessel functions** (wave propagation, heat conduction).

---

### **Declaration**

```ada
with Interfaces.C; use Interfaces.C;

-- Ada has no special-functions package: import them from the C math library
pragma Linker_Options ("-lm");
function Tgamma (X : double) return double
  with Import, Convention => C, External_Name => "tgamma";
function Erf (X : double) return double
  with Import, Convention => C, External_Name => "erf";
function J0 (X : double) return double
  with Import, Convention => C, External_Name => "j0";
```

---

### **Gamma and Factorial Functions**


| Function           | Description                        | Example                  |
| ------------------ | ---------------------------------- | ------------------------ |
| **`tgamma(x)`**    | Gamma function (`Γ(X)`).           | `tgamma(1.0)` = `1.0`    |
| **`lgamma(x)`**    | Natural log of the gamma function. | `lgamma(1.0)` = `0.0`    |


---

### **Error Functions**


| Function      | Description                   | Example             |
| ------------- | ----------------------------- | ------------------- |
| **`erf(x)`**  | Error function.               | `erf(0.0)` = `0.0`  |
| **`erfc(x)`** | Complementary error function. | `erfc(0.0)` = `1.0` |


---

### **Bessel Functions**


| Function             | Description                                     | Example                        |
| -------------------- | ----------------------------------------------- | ------------------------------ |
| **`jn(n, x)`** (`j0`, `j1`) | Bessel function of the first kind (order `n`).  | `j0(0.0)` = `1.0`     |
| **`yn(n, x)`** (`y0`, `y1`) | Bessel function of the second kind (order `n`). | `y0(1.0)` = `0.0883`  |


---

### **Example: Using Special Functions**

```ada
with Interfaces.C; use Interfaces.C;
with Ada.Text_IO; use Ada.Text_IO;

procedure Special_Functions_Example is
   -- Imported from the C math library (libm)
   pragma Linker_Options ("-lm");
   function Tgamma (X : double) return double
     with Import, Convention => C, External_Name => "tgamma";
   function Erf (X : double) return double
     with Import, Convention => C, External_Name => "erf";
   function J0 (X : double) return double
     with Import, Convention => C, External_Name => "j0";

   X : Long_Float := 1.0;
   Y : Long_Float;
begin
   -- Gamma function
   Y := Long_Float(Tgamma(double(X)));
   Put_Line("Gamma(1.0) = " & Long_Float'Image(Y));

   -- Error function
   Y := Long_Float(Erf(double(X)));
   Put_Line("Erf(1.0) = " & Long_Float'Image(Y));

   -- Bessel function
   Y := Long_Float(J0(double(X)));
   Put_Line("Bessel_J(0, 1.0) = " & Long_Float'Image(Y));
end Special_Functions_Example;
```

---

## **5. Ada.Numerics.Generic\_Complex\_Types**

### **Overview**

Provides **complex number types** and **basic operations** (e.g., addition, multiplication). Complex numbers are represented as `a + bi`, where `a` and `b` are real numbers, and `i` is the imaginary unit (`√-1`).

---

### **Declaration**

```ada
with Ada.Numerics.Generic_Complex_Types;

-- Instantiate for Float (Ada.Numerics.Complex_Types is the ready-made Float instance)
package Float_Complex is new Ada.Numerics.Generic_Complex_Types(Float);
use Float_Complex;
```

---

### **Complex Number Types**


| Type            | Description                     | Example                        |
| --------------- | ------------------------------- | ------------------------------ |
| **`Complex`**   | Complex number type (`a + bi`). | `Z : Complex := (1.0, 2.0);`   |
| **`Imaginary`** | Imaginary number type (`bi`).   | `I : Imaginary := 2.0 * i;`    |
| **`Real`**      | Real part of a complex number.  | `Re : Real := Re(Z);`          |


---

### **Creating Complex Numbers**


| Function                     | Description                                 | Example                                  |
| ---------------------------- | ------------------------------------------- | ---------------------------------------- |
| **`Compose_From_Cartesian`** | Create from real and imaginary parts.       | `Z := Compose_From_Cartesian(1.0, 2.0);` |
| **`Compose_From_Polar`**     | Create from magnitude and argument (angle). | `Z := Compose_From_Polar(1.0, π/4);`     |
| **`To_Complex`**             | Convert real to complex.                    | `Z := To_Complex(1.0);`                  |


---

### **Complex Number Operations**


| Operation | Description                  | Example   |
| --------- | ---------------------------- | --------- |
| **`+`**   | Addition.                    | `Z1 + Z2` |
| **`-`**   | Subtraction.                 | `Z1 - Z2` |
| **`*`**   | Multiplication.              | `Z1 * Z2` |
| **`/`**   | Division.                    | `Z1 / Z2` |
| **`**`**  | Exponentiation.              | `Z ** 2`  |
| **`abs`** | Absolute value (magnitude).  | `abs(Z)`  |
| **`arg`** | Argument (angle in radians). | `arg(Z)`  |


---

### **Complex Number Attributes**


| Attribute          | Description                          | Example        |
| ------------------ | ------------------------------------ | -------------- |
| **`Re(Z)`**        | Real part of `Z`.                    | `Re(Z)`        |
| **`Im(Z)`**        | Imaginary part of `Z`.               | `Im(Z)`        |
| **`Modulus(Z)`**   | Magnitude of `Z` (`√(Re² + Im²)`).   | `Modulus(Z)`   |
| **`Argument(Z)`**  | Angle of `Z` in radians.             | `Argument(Z)`  |
| **`Conjugate(Z)`** | Complex conjugate of `Z` (`a - bi`). | `Conjugate(Z)` |


---

### **Example: Using Complex Numbers**

```ada
with Ada.Numerics.Generic_Complex_Types;
with Ada.Text_IO; use Ada.Text_IO;

procedure Complex_Example is
   -- Instantiate for Float
   package Float_Complex is new Ada.Numerics.Generic_Complex_Types(Float);
   use Float_Complex;

   Z1, Z2, Z3 : Complex;
begin
   -- Create complex numbers
   Z1 := Compose_From_Cartesian(1.0, 2.0);  -- 1 + 2i
   Z2 := Compose_From_Cartesian(3.0, 4.0);  -- 3 + 4i

   -- Addition
   Z3 := Z1 + Z2;
   Put_Line("Z1 + Z2 = " & Z3'Image);

   -- Multiplication
   Z3 := Z1 * Z2;
   Put_Line("Z1 * Z2 = " & Z3'Image);

   -- Magnitude and argument
   Put_Line("|Z1| = " & Float'Image(Modulus(Z1)));
   Put_Line("arg(Z1) = " & Float'Image(Argument(Z1)));
end Complex_Example;
```

---

## **6. Ada.Numerics.Generic\_Complex\_Elementary\_Functions**

### **Overview**

Provides **elementary mathematical functions** for **complex numbers** (e.g., `Sin`, `Cos`, `Exp`, `Log`).

---

### **Declaration**

```ada
with Ada.Numerics.Generic_Complex_Elementary_Functions;

-- Instantiate with the Float_Complex package from above
package Float_Complex_Funcs is new Ada.Numerics.Generic_Complex_Elementary_Functions(Float_Complex);
use Float_Complex_Funcs;
```

---

### **Complex Trigonometric Functions**


| Function        | Description             | Example              |
| --------------- | ----------------------- | -------------------- |
| **`Sin(Z)`**    | Sine of `Z`.            | `Sin((0.0, 1.0))`    |
| **`Cos(Z)`**    | Cosine of `Z`.          | `Cos((0.0, 1.0))`    |
| **`Tan(Z)`**    | Tangent of `Z`.         | `Tan((0.0, 1.0))`    |
| **`Arcsin(Z)`** | Inverse sine of `Z`.    | `Arcsin((0.0, 1.0))` |
| **`Arccos(Z)`** | Inverse cosine of `Z`.  | `Arccos((0.0, 1.0))` |
| **`Arctan(Z)`** | Inverse tangent of `Z`. | `Arctan((0.0, 1.0))` |


---

### **Complex Exponential and Logarithmic Functions**


| Function      | Description                  | Example                    |
| ------------- | ---------------------------- | -------------------------- |
| **`Exp(Z)`**  | Exponential of `Z` (`e^Z`).  | `Exp((0.0, 1.0))`          |
| **`Log(Z)`**  | Natural logarithm of `Z`.    | `Log((1.0, 0.0))`          |
| **`Sqrt(Z)`** | Square root of `Z`.          | `Sqrt((0.0, 1.0))`         |
| **`**`**      | Exponentiation (`Z1 ** Z2`). | `(1.0, 0.0) ** (0.0, 1.0)` |


---

### **Example: Using Complex Elementary Functions**

```ada
with Ada.Numerics.Generic_Complex_Types;
with Ada.Numerics.Generic_Complex_Elementary_Functions;
with Ada.Text_IO; use Ada.Text_IO;

procedure Complex_Functions_Example is
   -- Instantiate for Float
   package Float_Complex is new Ada.Numerics.Generic_Complex_Types(Float);
   use Float_Complex;

   package Float_Complex_Funcs is new Ada.Numerics.Generic_Complex_Elementary_Functions(Float_Complex);
   use Float_Complex_Funcs;

   Z : Complex := Compose_From_Cartesian(0.0, 1.0);  -- i
begin
   -- Exponential of i (Euler's formula: e^(iπ) = -1)
   Put_Line("Exp(i) = " & Exp(Z)'Image);

   -- Sine of i
   Put_Line("Sin(i) = " & Sin(Z)'Image);

   -- Square root of i
   Put_Line("Sqrt(i) = " & Sqrt(Z)'Image);
end Complex_Functions_Example;
```

---

## **7. Ada.Numerics.Float\_Random**

### **Overview**

Provides **pseudo-random `Float` values** in `0.0 .. 1.0`. The package is **not generic**. The algorithm is implementation-defined (GNAT uses a Mersenne Twister).

---

### **Declaration**

```ada
with Ada.Numerics.Float_Random;

-- Not generic: it always produces Float values in 0.0 .. 1.0
use Ada.Numerics.Float_Random;
```

---

### **Random Number Generator**


| Type/Procedure       | Description                                | Example           |
| -------------------- | ------------------------------------------ | ----------------- |
| **`Generator`**      | The random number generator state.         | `G : Generator;`  |
| **`Reset(G)`**       | Reset the generator to a default state.    | `Reset(G);`       |
| **`Reset(G, Seed)`** | Reset the generator with a custom seed.    | `Reset(G, 42);`   |
| **`Random(G)`**      | Generate a random `Float` in `[0.0, 1.0)`. | `X := Random(G);` |


---

### **Example: Generating Random Floats**

```ada
with Ada.Numerics.Float_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure Random_Float_Example is
   -- Float_Random is not generic: just use it
   use Ada.Numerics.Float_Random;

   G : Generator;
   X : Float;
begin
   -- Initialize the generator
   Reset(G);

   -- Generate 10 random numbers
   for I in 1..10 loop
      X := Random(G);
      Put_Line("Random " & Integer'Image(I) & ": " & Float'Image(X));
   end loop;
end Random_Float_Example;
```

---

### **Generating Random Numbers in a Range**

To generate a random number in a range `[A, B)`:

```ada
A : Float := 5.0;
B : Float := 10.0;
X : Float := A + (B - A) * Random(G);
```

---

## **8. Ada.Numerics.Discrete\_Random**

### **Overview**

Provides **pseudo-random number generation** for **discrete types** (e.g., `Integer`, `Boolean`, custom enumerations).

---

### **Declaration**

```ada
with Ada.Numerics.Discrete_Random;

-- Instantiate for Integer
package Integer_Random is new Ada.Numerics.Discrete_Random(Integer);
use Integer_Random;
```

---

### **Random Number Generator**


| Type/Procedure       | Description                             | Example           |
| -------------------- | --------------------------------------- | ----------------- |
| **`Generator`**      | The random number generator state.      | `G : Generator;`  |
| **`Reset(G)`**       | Reset the generator to a default state. | `Reset(G);`       |
| **`Reset(G, Seed)`** | Reset the generator with a custom seed. | `Reset(G, 42);`   |
| **`Random(G)`**      | Generate a random value of the type.    | `N := Random(G);` |


---

### **Example: Generating Random Integers**

```ada
with Ada.Numerics.Discrete_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure Random_Integer_Example is
   -- Instantiate for Integer
   package Integer_Random is new Ada.Numerics.Discrete_Random(Integer);
   use Integer_Random;

   G : Generator;
   N : Integer;
begin
   -- Initialize the generator
   Reset(G);

   -- Generate 10 random integers
   for I in 1..10 loop
      N := Random(G);
      Put_Line("Random " & Integer'Image(I) & ": " & Integer'Image(N));
   end loop;
end Random_Integer_Example;
```

---

### **Generating Random Integers in a Range**

To generate a random integer in a range `[A, B]`:

```ada
A : Integer := 1;
B : Integer := 10;
N : Integer := A + Random(G) mod (B - A + 1);
```

---

### **Example: Random Boolean**

```ada
with Ada.Numerics.Discrete_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure Random_Boolean_Example is
   -- Instantiate for Boolean
   package Boolean_Random is new Ada.Numerics.Discrete_Random(Boolean);
   use Boolean_Random;

   G : Generator;
   B : Boolean;
begin
   Reset(G);

   for I in 1..10 loop
      B := Random(G);
      Put_Line("Random " & Integer'Image(I) & ": " & Boolean'Image(B));
   end loop;
end Random_Boolean_Example;
```

---

### **Example: Random Enumeration**

```ada
with Ada.Numerics.Discrete_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure Random_Enumeration_Example is
   type Color is (Red, Green, Blue);

   -- Instantiate for Color
   package Color_Random is new Ada.Numerics.Discrete_Random(Color);
   use Color_Random;

   G : Generator;
   C : Color;
begin
   Reset(G);

   for I in 1..10 loop
      C := Random(G);
      Put_Line("Random " & Integer'Image(I) & ": " & Color'Image(C));
   end loop;
end Random_Enumeration_Example;
```

---

## **9. Random Values in a Range** (Ada 2022)

### **Overview**

There is **no** `Ada.Numerics.Random_Number_Generators` package. What Ada 2022 adds is a `Random (G, First, Last)` function in `Discrete_Random`, so you no longer need the `mod` trick. Neither generator is cryptographically secure.

---

### **Declaration**

```ada
with Ada.Numerics.Discrete_Random;

-- Ada 2022: Random can take a range directly
package Int_Random is new Ada.Numerics.Discrete_Random(Integer);
use Int_Random;
G : Generator;
Dice : Integer := Random(G, First => 1, Last => 6);
```

---

### **Example: Using a Random Number Generator**

```ada
with Ada.Numerics.Discrete_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure RNG_Example is
   package Int_Random is new Ada.Numerics.Discrete_Random(Integer);
   use Int_Random;

   G : Generator;
   X : Integer;
begin
   Reset(G);                           -- time-dependent seed
   X := Random(G, First => 1, Last => 100);  -- Ada 2022 range form
   Put_Line("Random number: " & Integer'Image(X));
end RNG_Example;
```

---

## **10. Mathematical Constants**

`Ada.Numerics` provides **mathematical constants** via the `Ada.Numerics` parent package:


| Constant     | Description                                      | Value     |
| ------------ | ------------------------------------------------ | --------- |
| **`Pi`**     | π (ratio of circle’s circumference to diameter). | \~3.14159 |
| **`π`**      | Same as `Pi` (Unicode name).                     | \~3.14159 |
| **`e`**      | Euler’s number (`e`).                            | \~2.71828 |

Those are the only constants. Write `Pi / 2.0` or `Sqrt(2.0)` for others.


---

### **Example: Using Mathematical Constants**

```ada
with Ada.Numerics; use Ada.Numerics;
with Ada.Text_IO; use Ada.Text_IO;

procedure Constants_Example is
begin
   Put_Line("Pi = " & Float'Image(Float(Pi)));
   Put_Line("E = " & Float'Image(Float(e)));
   Put_Line("Pi / 2 = " & Float'Image(Float(Pi / 2.0)));
end Constants_Example;
```

---

## **11. Error Handling**

`Ada.Numerics` functions may raise the following exceptions:


| Exception            | Cause                                                             |
| -------------------- | ----------------------------------------------------------------- |
| **`Argument_Error`** | Invalid argument (e.g., `Sqrt(-1.0)`, `Log(0.0)`).                |
| **`Range_Error`**    | Result is outside the range of the type (e.g., `Float` overflow). |


---

### **Example: Handling Math Errors**

```ada
with Ada.Numerics.Generic_Elementary_Functions;
with Ada.Text_IO; use Ada.Text_IO;

procedure Error_Handling_Example is
   package Float_Funcs is new Ada.Numerics.Generic_Elementary_Functions(Float);
   use Float_Funcs;

   X : Float := -1.0;
   Y : Float;
begin
   Y := Sqrt(X);
   Put_Line("Sqrt(-1.0) = " & Float'Image(Y));

   exception
      when Ada.Numerics.Argument_Error =>
         Put_Line("Error: Cannot take square root of a negative number.");
end Error_Handling_Example;
```

---

## **12. Performance Considerations**

- **Floating-point precision**: Use `Long_Float` or `Long_Long_Float` for higher precision.
- **Random number generation**: `Discrete_Random` and `Float_Random` are **fast** but **not cryptographically secure**. For cryptography, use an operating-system source such as `/dev/urandom` or a crypto library.
- **Complex arithmetic**: Complex operations are **slower** than real operations (due to additional computations).
- **Avoid redundant calculations**: Cache results of expensive functions (e.g., `Sin`, `Exp`).

---

## **13. Best Practices**

### **✅ Do**

- **Use `Long_Float` or `Long_Long_Float`** for higher precision in numerical computing.
- **Reset random generators with a seed** for reproducibility (e.g., `Reset(G, 42)`).
- **Handle `Argument_Error`** for invalid inputs (e.g., `Log(0.0)`).
- **Use `Complex_Types` for complex arithmetic** (avoid manual implementations).
- **Leverage generics** to write reusable math code (e.g., for custom floating-point types).
- **Use `Ada.Numerics` constants** (e.g., `Pi`, `E`) instead of hardcoding values.

### **❌ Avoid**

- **Assuming all math functions work for all inputs** (e.g., `Log(0.0)` raises `Argument_Error`).
- **Using `Float` for high-precision work** (use `Long_Float` or `Long_Long_Float`).
- **Hardcoding random seeds** (use `Reset(G)` without a seed for true randomness).
- **Reinventing math functions** (use `Ada.Numerics` instead of manual implementations).
- **Ignoring floating-point rounding errors** (be aware of precision limitations).

---

## **14. Common Pitfalls**


| Issue                                  | Solution                                                                                              |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **`Argument_Error` on invalid inputs** | Validate inputs before calling functions (e.g., check `X >= 0` before `Sqrt(X)`).                     |
| **Floating-point precision errors**    | Use higher-precision types (e.g., `Long_Float`) or libraries like `GNAT.GMP` for arbitrary precision. |
| **Random numbers not random enough**   | Use a better seed (e.g., from `Ada.Calendar`) or a cryptographic generator.                           |
| **Complex number overflow**            | Check the magnitude of intermediate results.                                                          |
| **Slow complex arithmetic**            | Avoid complex operations in performance-critical loops.                                               |


---

## **15. Example: Statistical Analysis**

```ada
with Ada.Numerics.Float_Random;
with Ada.Numerics.Generic_Elementary_Functions;
with Ada.Text_IO; use Ada.Text_IO;

procedure Statistical_Analysis is
   -- Float_Random is not generic: just use it
   use Ada.Numerics.Float_Random;

   package Float_Funcs is new Ada.Numerics.Generic_Elementary_Functions(Float);
   use Float_Funcs;

   G : Generator;
   Sum, Mean, Variance : Float := 0.0;
   N : Integer := 1000;
   X : Float;
begin
   Reset(G);

   -- Generate N random numbers and compute mean/variance
   for I in 1..N loop
      X := Random(G);
      Sum := Sum + X;
   end loop;
   Mean := Sum / Float(N);

   Sum := 0.0;
   for I in 1..N loop
      X := Random(G);
      Sum := Sum + (X - Mean) ** 2;
   end loop;
   Variance := Sum / Float(N);

   Put_Line("Mean: " & Float'Image(Mean));
   Put_Line("Variance: " & Float'Image(Variance));
end Statistical_Analysis;
```

---

## **16. Example: Monte Carlo Pi Estimation**

```ada
with Ada.Numerics.Float_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure Monte_Carlo_Pi is
   -- Float_Random is not generic: just use it
   use Ada.Numerics.Float_Random;

   G : Generator;
   N : Integer := 1_000_000;
   Inside : Integer := 0;
   X, Y : Float;
   Pi_Estimate : Float;
begin
   Reset(G);

   -- Monte Carlo simulation
   for I in 1..N loop
      X := Random(G);
      Y := Random(G);
      if X**2 + Y**2 <= 1.0 then
         Inside := Inside + 1;
      end if;
   end loop;

   -- Estimate Pi
   Pi_Estimate := 4.0 * Float(Inside) / Float(N);
   Put_Line("Pi estimate: " & Float'Image(Pi_Estimate));
end Monte_Carlo_Pi;
```

---

## **17. Example: Complex Fractal (Mandelbrot Set)**

```ada
with Ada.Numerics.Generic_Complex_Types;
with Ada.Text_IO; use Ada.Text_IO;

procedure Mandelbrot_Example is
   -- Instantiate for Float
   package Float_Complex is new Ada.Numerics.Generic_Complex_Types(Float);
   use Float_Complex;

   Max_Iterations : Integer := 100;
   Width, Height : Integer := 40;
   C, Z : Complex;
   Iterations : Integer;
begin
   for I in 1..Height loop
      for J in 1..Width loop
         -- Map pixel to complex plane
         C := Compose_From_Cartesian(
            Float(J) / Float(Width) * 3.5 - 2.5,
            Float(I) / Float(Height) * 2.0 - 1.0);

         Z := (0.0, 0.0);
         Iterations := 0;

         -- Mandelbrot iteration
         while Iterations < Max_Iterations and Modulus(Z) <= 2.0 loop
            Z := Z * Z + C;
            Iterations := Iterations + 1;
         end loop;

         -- Print pixel (simplified)
         if Iterations = Max_Iterations then
            Put("*");
         else
            Put(" ");
         end if;
      end loop;
      New_Line;
   end loop;
end Mandelbrot_Example;
```

---

## **18. Example: Custom Random Number Generator**

```ada
with Ada.Numerics.Discrete_Random;
with Ada.Text_IO; use Ada.Text_IO;

procedure Custom_RNG_Example is
   -- Define a custom type
   type Die_Roll is range 1..6;

   -- Instantiate for Die_Roll
   package Die_Random is new Ada.Numerics.Discrete_Random(Die_Roll);
   use Die_Random;

   G : Generator;
   Roll : Die_Roll;
begin
   Reset(G, 42);  -- Seed for reproducibility

   for I in 1..10 loop
      Roll := Random(G);
      Put_Line("Roll " & Integer'Image(I) & ": " & Die_Roll'Image(Roll));
   end loop;
end Custom_RNG_Example;
```

---

## **19. Comparison with Other Languages**


| Feature             | Ada (`Numerics`)          | C (`math.h`)    | C++ (`<cmath>`)  | Java (`Math`)   | Python (`math`, `random`) |
| ------------------- | ------------------------- | --------------- | ---------------- | --------------- | ------------------------- |
| **Type Safety**     | ✅ Compile-time            | ❌ Runtime       | ⚠️ Partial       | ✅ Compile-time  | ❌ Runtime                 |
| **Generics**        | ✅ Any floating-point type | ❌ No            | ✅ Templates      | ❌ No            | ❌ No                      |
| **Complex Numbers** | ✅ Built-in                | ❌ No            | ⚠️ Partial       | ❌ No            | ✅ Built-in                |
| **Random Numbers**  | ✅ Built-in (pseudo-random) | ❌ Manual        | ⚠️ Partial       | ✅ Built-in      | ✅ Built-in                |
| **Precision**       | ✅ Multiple types          | ⚠️ `double`     | ✅ Multiple types | ✅ `double`      | ✅ Arbitrary precision     |
| **Error Handling**  | ✅ Exceptions              | ❌ Manual checks | ❌ Manual checks  | ❌ Manual checks | ✅ Exceptions              |
| **Constants**       | ✅ Built-in (`Pi`, `E`)    | ✅ Built-in      | ✅ Built-in       | ✅ Built-in      | ✅ Built-in                |


---

## **20. Further Reading**

- [Ada Reference Manual (ARM) - Numerics](https://www.ada-auth.org/standards/22rm/html/RM-A-5.html)
- [AdaCore: Numerics Documentation](https://docs.adacore.com/live/wave/docs/html/lrm_ugn/html/lrm_ugn/numerics.html)
- [Learn Ada: Numerics](https://learn.adacore.com/courses/ada_for_embedded_c/course/ada_for_embedded_c.html#numerics)
- [GNAT User’s Guide: Numerics](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnat_and_program_execution.html#numerics)
- [Ada 95 Rationale: Numerics](http://www.ada-auth.org/standards/95rat/html/RAT-8.html)
- [Rosetta Code: Mathematical Examples in Ada](https://rosettacode.org/wiki/Category:Ada)

---

## **21. FAQ**

### **Q: How do I compute the square root of a number?**

A: Use `Sqrt(X)` from `Ada.Numerics.Elementary_Functions`.

### **Q: How do I generate a random integer between 1 and 100?**

A: Use `Ada.Numerics.Discrete_Random`:

```ada
N : Integer := 1 + Random(G) mod 100;
```

### **Q: How do I compute the sine of an angle in degrees?**

A: Convert degrees to radians first:

```ada
Degrees : Float := 90.0;
Radians : Float := Degrees * (Pi / 180.0);
Y := Sin(Radians);  -- Y = 1.0
```

### **Q: How do I create a complex number?**

A: Use `Compose_From_Cartesian`:

```ada
Z : Complex := Compose_From_Cartesian(1.0, 2.0);  -- 1 + 2i
```

### **Q: How do I generate a random float between 0 and 1?**

A: Use `Random(G)` from `Ada.Numerics.Float_Random`.

### **Q: How do I handle `Argument_Error` for invalid inputs?**

A: Use an exception handler:

```ada
begin
   Y := Sqrt(X);
exception
   when Ada.Numerics.Argument_Error =>
      Put_Line("Error: Invalid input for Sqrt.");
end;
```

### **Q: How do I compute the magnitude of a complex number?**

A: Use `Modulus(Z)` from `Ada.Numerics.Complex_Types`.

### **Q: How do I seed a random number generator with the current time?**

A: Plain `Reset(G)` already uses a time-dependent state. For an explicit seed from `Ada.Calendar`:

```ada
Seed : Integer := Integer(Ada.Calendar.Seconds(Ada.Calendar.Clock));  -- seconds since midnight
Reset(G, Seed);  -- (plain Reset(G) also seeds from the clock)
```

### **Q: Can I use `Ada.Numerics` with custom floating-point types?**

A: Yes! Instantiate the generic packages with your custom type:

```ada
package My_Float_Funcs is new Ada.Numerics.Generic_Elementary_Functions(My_Float);
```

### **Q: How do I compute the factorial of a number?**

A: Ada has no gamma function, but you can import C's `tgamma` (see section 4) and use `tgamma(N + 1)`:

```ada
function Tgamma (X : Interfaces.C.double) return Interfaces.C.double
  with Import, Convention => C, External_Name => "tgamma";  -- C math library
Factorial : Float := Float(Tgamma(Interfaces.C.double(N + 1)));
```

For integers, write a loop or use recursion.

---

## **22. Summary**


| Concept                            | Description                                                 |
| ---------------------------------- | ----------------------------------------------------------- |
| **`Elementary_Functions`**         | Basic math (trigonometry, logarithms, exponentials).        |
| **C `libm` imports**               | Special functions (gamma, Bessel, error functions).         |
| **`Complex_Types`**                | Complex number types and operations.                        |
| **`Complex_Elementary_Functions`** | Complex math (sin, cos, exp, etc.).                         |
| **`Float_Random`**                 | Random numbers for floating-point types.                    |
| **`Discrete_Random`**              | Random numbers for discrete types (Integer, Boolean, etc.). |
| **`Random(G, First, Last)`**       | Random value in a range (Ada 2022).                          |
| **`Pi`, `E`, etc.**                | Mathematical constants.                                     |
| **`Argument_Error`**               | Exception for invalid inputs (e.g., `Sqrt(-1.0)`).          |
| **`Reset(G)`**                     | Reset a random number generator.                            |


---

> **💬 Discussion**:  
> How do you currently handle math and randomness in your Ada projects? Are there specific numerical challenges (e.g., matrix operations, custom distributions) you’d like to address with `Ada.Numerics`?