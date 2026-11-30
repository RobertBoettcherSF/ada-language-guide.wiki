# Ada for Embedded Systems

Ada is a **powerful, safe, and reliable** language for **embedded systems development**, particularly in **safety-critical** and **real-time** applications. Its strong typing, built-in concurrency, and support for low-level programming make it an excellent choice for embedded projects in industries like **aerospace, defense, medical devices, and automotive systems**.

This guide covers the **tools, workflows, and best practices** for using Ada in embedded development.

---

## **1. Why Use Ada for Embedded Systems?**

Ada offers several advantages for embedded development:

- **Safety and Reliability**: Strong typing, compile-time checks, and runtime protection reduce bugs.
- **Concurrency**: Built-in support for **tasks** and **synchronization** (e.g., `protected` types, `rendezvous`).
- **Real-Time Support**: Features like **priority-based scheduling**, **timing constraints**, and **interrupt handling** are natively supported.
- **Hardware Access**: Direct hardware manipulation via **address clauses**, **volatile objects**, and **inline assembly**.
- **Standardized**: Ada is an **ISO standard (ISO/IEC 8652)**, ensuring consistency across compilers.
- **Proven in Industry**: Used in **avionics (DO-178C), railway (EN 50128), and medical (IEC 62304) systems**.

---

## **2. Embedded Ada Platforms and Compilers**

### **A. GNAT for Embedded (GNAT Embedded)**

**GNAT Embedded** is a version of the **GNAT compiler** optimized for **bare-metal and embedded targets**. It supports a wide range of architectures, including **ARM, AVR, RISC-V, and PowerPC**.

#### **Key Features**

- **Cross-compilation** for multiple embedded targets.
- **Lightweight runtime** (e.g., **Zero-Footprint (ZFP)** and **Ravenscar** profiles).
- **Integration with embedded toolchains** (e.g., ARM GCC, AVR-GCC).
- **Support for custom memory layouts** (e.g., no heap, custom stack sizes).

#### **Supported Architectures**


| **Architecture** | **Target**                   | **Notes**                                         |
| ---------------- | ---------------------------- | ------------------------------------------------- |
| ARM              | `arm-eabi`, `arm-elf`        | Supports Cortex-M, Cortex-R, and Cortex-A.        |
| AVR              | `avr-elf`                    | For Atmel AVR microcontrollers (e.g., Arduino).   |
| RISC-V           | `riscv32-elf`, `riscv64-elf` | Supports 32-bit and 64-bit RISC-V.                |
| PowerPC          | `powerpc-elf`                | For PowerPC-based embedded systems.               |
| LEON             | `sparc-elf`                  | For LEON processors (used in space applications). |


#### **Installation**

GNAT Embedded is available as part of **GNAT Pro** or can be built from source. For open-source projects, use **Alire** or download pre-built binaries from [Adacore](https://www.adacore.com/download).

##### **Using Alire (for supported targets)**

```bash
alr toolchain --install gnat_embedded
```

##### **Manual Installation**

1. Download the **GNAT Embedded** toolchain for your target from [Adacore](https://www.adacore.com/download).
2. Extract and add the `bin` directory to your `PATH`.
3. Verify the installation:
  ```bash
   arm-eabi-gnatmake --version
  ```

---

### **B. Ravenscar Profile**

The **Ravenscar profile** is a **subset of Ada** designed for **high-integrity real-time systems**. It restricts features that are hard to analyze or predict (e.g., dynamic memory allocation, recursion) to ensure **deterministic behavior**.

#### **Key Features**

- **No dynamic memory allocation** (only static or stack-based).
- **No recursion** (ensures predictable stack usage).
- **No asynchronous transfer of control** (simplifies concurrency).
- **Bounded execution times** (critical for real-time systems).

#### **Enabling Ravenscar**

Ravenscar is enabled with `pragma Profile (Ravenscar);` (or by using a Ravenscar runtime such as `light-tasking-*`). To apply the pragma to the whole project, add this to your project file (`my_project.gpr`):

```ada
package Builder is
   -- gnat.adc contains: pragma Profile (Ravenscar);
   for Global_Configuration_Pragmas use "gnat.adc";
end Builder;
```

---

### **C. SPARK for Embedded**

[**SPARK**](https://www.adacore.com/sparkpro) is a **formally verifiable subset of Ada** ideal for **high-assurance embedded systems**. It allows you to **prove the absence of runtime errors** (e.g., buffer overflows, division by zero) at compile time.

#### **Key Features**

- **Formal verification** of code correctness.
- **Automatic proof** of properties (e.g., no null pointer dereferences).
- **Integration with GNAT Pro** for seamless development.

#### **Example: SPARK for Embedded**

```ada
procedure Safe_Divide (A, B : Integer; Result : out Integer) with
  SPARK_Mode,
  Pre  => B /= 0 and then not (A = Integer'First and B = -1),
  Post => Result = A / B
is
begin
   Result := A / B;
end Safe_Divide;
```

---

### **D. Other Embedded Ada Compilers**


| **Compiler**              | **Developer** | **Target**             | **License**                        | **Website**                                 |
| ------------------------- | ------------- | ---------------------- | ---------------------------------- | ------------------------------------------- |
| **GNAT Pro for Embedded** | Adacore       | ARM, AVR, RISC-V, etc. | Proprietary (Free for open source) | [Adacore](https://www.adacore.com/embedded) |
| **Aonix ObjectAda**       | Aonix         | Multiple               | Proprietary                        | [Aonix](https://www.aonix.com/)             |
| **Green Hills Ada**       | Green Hills   | ARM, PowerPC, etc.     | Proprietary                        | [Green Hills](https://www.ghs.com/)         |
| **PTC ObjectAda**         | PTC           | Multiple               | Proprietary                        | [PTC](https://www.ptc.com/)                 |


---

## **3. Setting Up an Embedded Ada Development Environment**

### **A. Toolchain Setup**

1. **Install the cross-compiler** for your target (e.g., `arm-eabi-gnatmake`).
2. **Install a text editor or IDE** (e.g., VSCode, GNAT Studio, or Eclipse with Ada plugins).
3. **Install a debugger** (e.g., GDB for embedded targets, OpenOCD, or J-Link).

### **B. Example: Setting Up for ARM Cortex-M**

1. **Install GNAT Embedded for ARM:**
  ```bash
   wget https://community.download.adacore.com/v1/gNAT_Embedded_GPL_2023/gnat-embedded-12.2.0-arm-elf-linux-x86_64-bin.tar.gz
   tar -xzf gnat-embedded-12.2.0-arm-elf-linux-x86_64-bin.tar.gz
   export PATH=$PATH:$(pwd)/gnat-embedded-12.2.0-arm-elf-linux-x86_64-bin/bin
  ```
2. **Verify the installation:**
  ```bash
   arm-eabi-gnatmake --version
  ```
3. **Install OpenOCD for debugging:**
  ```bash
   sudo apt install openocd  # Linux (Debian/Ubuntu)
  ```

---

## **4. Cross-Compiling Ada for Embedded Targets**

### **A. Basic Cross-Compilation**

1. **Write a simple Ada program** (`blink.adb`):
  ```ada
   with Ada.Real_Time; use Ada.Real_Time;
   with Board_LED; use Board_LED;  -- your board support code (provides LED_Toggle)

   procedure Blink is
      Period : Time_Span := Milliseconds (500);
      Next   : Time := Clock + Period;
   begin
      loop
         LED_Toggle;
         delay until Next;
         Next := Next + Period;
      end loop;
   end Blink;
  ```
2. **Cross-compile for ARM:**
  ```bash
   arm-eabi-gnatmake -P blink.gpr -cargs -mcpu=cortex-m4 -mthumb
  ```
3. **Link for the target:**
  ```bash
   arm-eabi-gnatlink -o blink.elf blink.o -TSTM32F407VGTx_FLASH.ld
  ```

---

### **B. Using GPRbuild for Cross-Compilation**

1. **Create a project file** (`blink.gpr`):
  ```ada
   project Blink is
      for Target use "arm-eabi";
      for Runtime ("Ada") use "light-tasking-stm32f4";
      for Source_Dirs use ("src");
      for Object_Dir use "obj";
      for Exec_Dir use "bin";
      for Main use ("blink.adb");

      package Compiler is
         for Default_Switches ("Ada") use ("-mcpu=cortex-m4", "-mthumb");
      end Compiler;

      package Linker is
         for Default_Switches ("Ada") use ("-TSTM32F407VGTx_FLASH.ld", "-Wl,--gc-sections");
      end Linker;
   end Blink;
  ```
2. **Build the project:**
  ```bash
   gprbuild -P blink.gpr
  ```

---

## **5. Target-Specific Considerations**

### **A. Memory Layout**

Embedded systems often require **custom memory layouts** (e.g., flash, RAM, stack, heap). Use a **linker script** to define memory regions.

#### **Example Linker Script (`STM32F407VGTx_FLASH.ld`)**

```plaintext
MEMORY
{
  FLASH (rx)      : ORIGIN = 0x08000000, LENGTH = 1024K
  RAM (xrw)       : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS
{
  .text : { *(.text*) } > FLASH
  .rodata : { *(.rodata*) } > FLASH
  .data : { *(.data*) } > RAM AT > FLASH
  .bss : { *(.bss*) } > RAM
  .stack : { *(.stack*) } > RAM
}
```

### **B. Startup Code**

Embedded systems require **startup code** to initialize hardware (e.g., clocks, memory). This is typically written in **assembly** or **C** and linked with your Ada code.

#### **Example: Minimal Startup Code**

```asm
; Reset handler
.reset:
  ldr sp, =_stack_end
  bl _ada_init
  bl main
  b .

; Data initialization
_ada_init:
  ldr r0, =_data_start
  ldr r1, =_data_end
  ldr r2, =_data_flash
  b .Lcopy_data
.Lcopy_data_loop:
  ldr r3, [r2], #4
  str r3, [r0], #4
.Lcopy_data:
  cmp r0, r1
  bne .Lcopy_data_loop
  bx lr
```

### **C. Hardware Abstraction Layer (HAL)**

Use a **HAL** to interact with hardware (e.g., GPIO, UART, SPI). For ARM Cortex-M, you can use:

- [**Ada_Drivers_Library**](https://github.com/AdaCore/Ada_Drivers_Library) STM32 drivers (for STM32 microcontrollers).
- [**Ada\_Drivers\_Library**](https://github.com/AdaCore/Ada_Drivers_Library) (for various embedded platforms).

#### **Example: Blinking an LED with Ada_Drivers_Library (STM32)**

```ada
with STM32.Device; use STM32.Device;
with STM32.GPIO; use STM32.GPIO;
with Ada.Real_Time; use Ada.Real_Time;

procedure Blink is
   LED_Pin : GPIO_Point := PA5; -- Example: Pin A5
   Period  : Time_Span := Milliseconds (500);
   Next    : Time := Clock + Period;
begin
   -- Configure LED pin as output
   Enable_Clock (LED_Pin);
   Configure_IO (LED_Pin, (Mode        => Mode_Out,
                           Resistors   => Floating,
                           Output_Type => Push_Pull,
                           Speed       => Speed_2MHz));

   loop
      -- Toggle LED
      Toggle (LED_Pin);
      delay until Next;
      Next := Next + Period;
   end loop;
end Blink;
```

---

## **6. Real-Time Features in Ada for Embedded**

Ada provides **built-in real-time features** for embedded systems:

### **A. Tasks and Synchronization**

Ada’s **tasking model** is ideal for real-time systems:

#### **Example: Periodic Task**

```ada
with Ada.Real_Time; use Ada.Real_Time;

procedure Main is
   task Periodic_Task is
      pragma Priority (10); -- Set task priority
   end Periodic_Task;

   task body Periodic_Task is
      Period : Time_Span := Milliseconds (100);
      Next   : Time := Clock + Period;
   begin
      loop
         -- Do work here
         delay until Next;
         Next := Next + Period;
      end loop;
   end Periodic_Task;

begin
   null; -- Main procedure does nothing
end Main;
```

### **B. Protected Objects**

Use **protected objects** for **thread-safe data access**:

```ada
protected type Safe_Counter is
   procedure Increment;
   function Get return Integer;
private
   Count : Integer := 0;
end Safe_Counter;

protected body Safe_Counter is
   procedure Increment is
   begin
      Count := Count + 1;
   end Increment;

   function Get return Integer is
   begin
      return Count;
   end Get;
end Safe_Counter;
```

### **C. Timing and Delays**

Use `Ada.Real_Time` for **precise timing**:

```ada
with Ada.Real_Time; use Ada.Real_Time;

procedure Timed_Loop is
   Period : Time_Span := Milliseconds (100);
   Next   : Time := Clock + Period;
begin
   loop
      -- Do work here
      delay until Next;
      Next := Next + Period;
   end loop;
end Timed_Loop;
```

---

## **7. Memory Management in Embedded Ada**

### **A. Static Memory Allocation**

Embedded systems often **avoid dynamic memory allocation** to prevent fragmentation and ensure determinism. Use **static allocation** instead:

```ada
-- Static array
type Buffer is array (1 .. 100) of Byte;
My_Buffer : Buffer;
```

### **B. Custom Storage Pools**

If dynamic allocation is required, use **custom storage pools** to control memory usage:

```ada
with System; use System;
with System.Storage_Pools; use System.Storage_Pools;
with System.Storage_Elements; use System.Storage_Elements;

procedure Custom_Pool_Example is
   -- A simple fixed-size arena pool (memory is never freed)
   type Arena_Pool is new Root_Storage_Pool with record
      Data : Storage_Array (1 .. 1_024);
      Top  : Storage_Offset := 0;
   end record;

   overriding procedure Allocate
     (Pool : in out Arena_Pool; Addr : out Address;
      Size, Alignment : Storage_Count);
   overriding procedure Deallocate
     (Pool : in out Arena_Pool; Addr : Address;
      Size, Alignment : Storage_Count) is null;
   overriding function Storage_Size (Pool : Arena_Pool) return Storage_Count is
     (Pool.Data'Length);

   procedure Allocate
     (Pool : in out Arena_Pool; Addr : out Address;
      Size, Alignment : Storage_Count)
   is
      Base  : constant Integer_Address := To_Integer (Pool.Data'Address);
      Next  : Integer_Address := Base + Integer_Address (Pool.Top);
      Align : constant Integer_Address := Integer_Address (Alignment);
   begin
      Next := (Next + Align - 1) / Align * Align;  -- round up
      if Next - Base + Integer_Address (Size) > Pool.Data'Length then
         raise Storage_Error;
      end if;
      Addr := To_Address (Next);
      Pool.Top := Storage_Offset (Next - Base) + Size;
   end Allocate;

   Pool : Arena_Pool;

   -- Allocate from the custom pool
   type My_Integer_Access is access Integer with Storage_Pool => Pool;

   X : My_Integer_Access := new Integer'(42);
begin
   -- Use X
   X.all := X.all + 1;
end Custom_Pool_Example;
```

### **C. Ravenscar Profile Restrictions**

The **Ravenscar profile** restricts memory management to ensure determinism:

- **No dynamic allocation** (use static or stack-based allocation).
- **No recursion** (to prevent stack overflow).
- **No secondary stack** (simplifies memory usage).

---

## **8. Debugging Embedded Ada Applications**

### **A. Using GDB for Embedded Targets**

1. **Connect to the target** using OpenOCD or J-Link:
  ```bash
   openocd -f interface/stlink.cfg -f target/stm32f4x.cfg &
   arm-eabi-gdb blink.elf
  ```
2. **Load the program onto the target:**
  ```
   (gdb) target remote localhost:3333
   (gdb) load
  ```
3. **Set breakpoints and debug:**
  ```
   (gdb) break blink.adb:10
   (gdb) continue
  ```

### **B. Using GNAT Studio for Embedded Debugging**

1. **Create a debug configuration** in GNAT Studio for your embedded target.
2. **Connect to the target** using OpenOCD or J-Link.
3. **Set breakpoints** and debug interactively.

---

## **9. Interfacing with Hardware**

### **A. Direct Register Access**

Ada allows **direct hardware register access** using **address clauses** and **volatile objects**:

```ada
-- Define a register at a specific memory address
GPIOA_ODR : Integer with
   Address => System'To_Address (16#40020014#),
   Volatile,
   Import;

-- Write to the register
GPIOA_ODR := 16#00000020#; -- Set bit 5 (LED on)
```

### **B. Using `volatile` for Hardware Registers**

Use the `volatile` keyword to prevent the compiler from optimizing away register accesses:

```ada
type Register is mod 2**32;

GPIO_ODR : Register with
   Address => System'To_Address (16#40020014#),
   Volatile,
   Import;

-- Toggle a bit
GPIO_ODR := GPIO_ODR xor 16#00000020#;
```

### **C. Inline Assembly**

For **low-level operations**, use **inline assembly** with GNAT's `System.Machine_Code.Asm`:

```ada
with System.Machine_Code; use System.Machine_Code;

procedure Enable_Interrupts is
begin
   Asm ("cpsie i", Volatile => True); -- Enable interrupts (ARM)
end Enable_Interrupts;
```

---

## **10. Example: Complete Embedded Ada Project (Blinking LED on STM32)**

### **A. Project Structure**

```plaintext
my_embedded_project/
├── src/
│   ├── blink.adb
│   └── blink.gpr
├── obj/
└── bin/
```

### **B. `blink.adb`**

```ada
with STM32.Device; use STM32.Device;
with STM32.GPIO; use STM32.GPIO;
with Ada.Real_Time; use Ada.Real_Time;

procedure Blink is
   LED_Pin : GPIO_Point := PA5; -- LED on STM32 discovery board
   Period  : Time_Span := Milliseconds (500);
   Next    : Time := Clock + Period;
begin
   -- Configure LED pin as output
   Enable_Clock (LED_Pin);
   Configure_IO (LED_Pin, (Mode        => Mode_Out,
                           Resistors   => Floating,
                           Output_Type => Push_Pull,
                           Speed       => Speed_2MHz));

   loop
      Toggle (LED_Pin);
      delay until Next;
      Next := Next + Period;
   end loop;
end Blink;
```

### **C. `blink.gpr`**

```ada
project Blink is
   for Target use "arm-eabi";
   for Runtime ("Ada") use "light-tasking-stm32f4";
   for Source_Dirs use ("src");
   for Object_Dir use "obj";
   for Exec_Dir use "bin";
   for Main use ("blink.adb");

   package Compiler is
      for Default_Switches ("Ada") use ("-mcpu=cortex-m4", "-mthumb", "-gnatN");
   end Compiler;

   package Linker is
      for Default_Switches ("Ada") use ("-TSTM32F407VGTx_FLASH.ld", "-Wl,--gc-sections");
   end Linker;
end Blink;
```

### **D. Build and Flash**

```bash
# Cross-compile
arm-eabi-gprbuild -P blink.gpr

# Flash to the board (using st-flash)
st-flash write bin/blink.elf 0x08000000
```

---

## **11. Tools and IDEs for Embedded Ada**


| **Tool**                   | **Purpose**                                          | **Website**                                                                                             |
| -------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **GNAT Studio**            | IDE for Ada development (supports embedded targets). | [GNAT Studio](https://www.adacore.com/gnatstudio)                                                       |
| **VSCode + Ada Extension** | Lightweight editing with Ada support.                | [Ada Extension](https://marketplace.visualstudio.com/items?itemName=Adacore.ada)                        |
| **Eclipse + Ada Plugins**  | IDE with embedded debugging support.                 | [Eclipse](https://www.eclipse.org/)                                                                     |
| **OpenOCD**                | On-chip debugging for embedded targets.              | [OpenOCD](http://openocd.org/)                                                                          |
| **J-Link**                 | Debug probe for ARM Cortex-M.                        | [SEGGER J-Link](https://www.segger.com/products/debug-probes/j-link/)                                   |
| **ST-Link**                | Debug probe for STM32 microcontrollers.              | [ST-Link](https://www.st.com/en/development-tools/stlink-in-circuit-debugger-programmer-for-stm32.html) |


---

## **12. Case Studies: Ada in Embedded Systems**


| **Project**                                | **Domain**  | **Ada Features Used**                         | **Outcome**                                   |
| ------------------------------------------ | ----------- | --------------------------------------------- | --------------------------------------------- |
| **European Space Agency (ESA) Missions**   | Aerospace   | Ravenscar, SPARK, real-time tasks.            | High-reliability software for satellites.     |
| **Lockheed Martin F-35**                   | Defense     | Concurrency, real-time, hardware interfacing. | Avionics software with DO-178C certification. |
| **Medical Devices (e.g., Infusion Pumps)** | Medical     | SPARK, Ravenscar, formal verification.        | FDA-approved safety-critical systems.         |
| **Thales Railway Signaling**               | Railway     | Real-time tasks, protected objects.           | EN 50128-compliant systems.                   |
| **Ampere Computing**                       | Data Center | Low-latency, real-time.                       | High-performance embedded controllers.        |


---

## **13. Best Practices for Embedded Ada Development**

1. **Use Ravenscar for Real-Time Systems**: Ensures determinism and predictability.
2. **Avoid Dynamic Memory Allocation**: Use static or stack-based allocation to prevent fragmentation.
3. **Leverage Ada’s Strong Typing**: Define custom types for hardware registers and data structures.
4. **Use Protected Objects for Shared Data**: Ensures thread-safe access to global variables.
5. **Enable All Warnings**: Compile with `-gnatwa` to catch potential issues early.
6. **Test on Target Early**: Validate your code on the actual hardware as soon as possible.
7. **Use Static Analysis Tools**: Integrate tools like **CodePeer** or **SPARK** to catch bugs early.
8. **Document Hardware Interfaces**: Clearly document how Ada code interacts with hardware registers.

---

## **14. Troubleshooting**


| **Issue**                              | **Solution**                                                     |
| -------------------------------------- | ---------------------------------------------------------------- |
| `arm-eabi-gnatmake: command not found` | Ensure the cross-compiler is installed and in your `PATH`.       |
| `Linker script not found`              | Verify the linker script path in your project file.              |
| `Hardware not responding`              | Check your hardware connections and clock configurations.        |
| `GDB cannot connect to target`         | Ensure OpenOCD/J-Link is running and the target is powered.      |
| `Memory overflow`                      | Reduce stack/heap usage or increase memory in the linker script. |
| `SPARK proof failures`                 | Add more annotations (e.g., `Pre`, `Post`) or simplify the code. |


---

## **15. Useful Resources**

- [**Adacore Embedded Ada**](https://www.adacore.com/embedded): Official Adacore embedded resources.
- [**GNAT Embedded Documentation**](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/embedded_systems.html): GNAT Embedded user guide.
- [**Ada_Drivers_Library**](https://github.com/AdaCore/Ada_Drivers_Library): includes drivers for STM32 microcontrollers.
- [**Ada\_Drivers\_Library**](https://github.com/AdaCore/Ada_Drivers_Library): Ada drivers for embedded platforms.
- [**Ravenscar Profile Documentation**](https://www.adacore.com/uploads/tech-papers/Ravenscar-Profile.pdf): Guide to the Ravenscar profile.
- [**SPARK for Embedded**](https://www.adacore.com/sparkpro/embedded): SPARK for high-assurance embedded systems.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!