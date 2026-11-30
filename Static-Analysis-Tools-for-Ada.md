# Static Analysis Tools for Ada

Static analysis tools are essential for **improving code quality, detecting potential bugs, and enforcing coding standards** in Ada projects. These tools analyze your code without executing it, helping you catch issues early in the development process.

This guide covers the most popular **static analysis tools for Ada**, their features, installation, and usage.

---

## **1. Why Use Static Analysis for Ada?**

Static analysis helps you:

- Detect **potential bugs** (e.g., uninitialized variables, null pointer dereferences).
- Enforce **coding standards** (e.g., naming conventions, style rules).
- Identify **security vulnerabilities** (e.g., buffer overflows, unsafe type conversions).
- Improve **code maintainability** (e.g., dead code, unused variables).
- Ensure **compliance** with industry standards (e.g., MISRA, DO-178C).

---

## **2. Overview of Static Analysis Tools for Ada**


| **Tool**                                                                  | **Developer** | **Purpose**                                                        | **License**                        | **Website**                                                 |
| ------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------ | ---------------------------------- | ----------------------------------------------------------- |
| [**GNAT Static Analysis Suite**](https://www.adacore.com/static-analysis) | Adacore       | Rule-based analysis, coding standards, and metrics.                | Proprietary (Free for open source) | [Adacore](https://www.adacore.com/static-analysis)          |
| [**SPARK**](https://www.adacore.com/sparkpro)                             | Adacore       | Formal verification for high-assurance Ada (subset of Ada).        | Proprietary (Free for open source) | [SPARK](https://www.adacore.com/sparkpro)                   |
| [**CodePeer**](https://www.adacore.com/codepeer)                          | Adacore       | Advanced static analysis for detecting runtime errors.             | Proprietary (Free for open source) | [CodePeer](https://www.adacore.com/codepeer)                |
| [**AdaControl**](https://www.adacore.com/adacontrol)                      | Adacore       | Coding standard enforcement (e.g., MISRA, internal rules).         | GPL                                | [AdaControl GitHub](https://github.com/AdaCore/ada-control) |
| [**Libadalang**](https://www.adacore.com/libadalang)                      | Adacore       | Framework for Ada source code analysis and manipulation.           | GPL                                | [Libadalang GitHub](https://github.com/AdaCore/libadalang)  |
| [**SonarQube Ada Plugin**](https://www.sonarqube.org/)                    | SonarSource   | Integration with SonarQube for code quality and security analysis. | LGPL                               | [SonarQube](https://www.sonarqube.org/)                     |


---

## **3. GNAT Static Analysis Suite**

The **GNAT Static Analysis Suite** includes tools for **coding standards, metrics, and rule-based analysis**. It is part of the **GNAT Pro** toolset but is also available for free use in open-source projects.

### **Key Features**

- **GNATcheck**: Enforces coding standards (e.g., AdaCore’s internal rules or custom rules).
- **GNATmetric**: Computes code metrics (e.g., complexity, lines of code).
- **GNATtest**: Generates test harnesses for unit testing.

### **Installation**

The GNAT Static Analysis Suite is included with **GNAT Pro** or can be built from source.

#### **Linux/macOS (Using Alire)**

If available via Alire:

```bash
alr with gnatcheck
```

#### **Manual Installation**

1. Download the tools from [Adacore’s website](https://www.adacore.com/download).
2. Follow the installation instructions for your platform.

---

### **Using GNATcheck**

1. **Create a configuration file** (`gnatcheck.cfg`) to define rules:
  ```plaintext
   --  Example: Enforce naming conventions
   rule "Identifier_Naming" => (Convention => "Lowercase_With_Underscores");
  ```
2. **Run GNATcheck on your project:**
  ```bash
   gnatcheck -P my_project.gpr -rules gnatcheck.cfg
  ```
3. **Review the output** for violations and warnings.

---

### **Using GNATmetric**

1. **Run GNATmetric on your project:**
  ```bash
   gnatmetric -P my_project.gpr
  ```
2. **Output includes:**
  - Cyclomatic complexity.
  - Lines of code (LOC).
  - Number of subprograms, packages, etc.

---

## **4. SPARK**

**SPARK** is a **formally verifiable subset of Ada** designed for high-assurance systems (e.g., aviation, defense, and medical devices). It uses **static analysis and formal proofs** to guarantee the absence of runtime errors.

### **Key Features**

- **Formal verification** of Ada code.
- **Automatic proof** of properties (e.g., no buffer overflows, no division by zero).
- **Integration with GNAT Pro** for seamless development.

### **Installation**

SPARK is included with **GNAT Pro** or can be installed via:

#### **Linux/macOS (Using Alire)**

```bash
alr with spark
```

#### **Manual Installation**

1. Download **SPARK Pro** from [Adacore’s website](https://www.adacore.com/sparkpro).
2. Follow the installation instructions.

---

### **Using SPARK**

1. **Annotate your Ada code** with SPARK-specific pragma and contracts:
  ```ada
   pragma SPARK_Mode (On);

   procedure Increment (X : in out Integer) with
     Pre  => X < Integer'Last,
     Post => X = X'Old + 1
   is
   begin
      X := X + 1;
   end Increment;
  ```
2. **Analyze the code** using the SPARK toolset:
  ```bash
   spark analyze my_file.adb
  ```
3. **Review the proof results** and address any unproven checks.

---

## **5. CodePeer**

**CodePeer** is an **advanced static analysis tool** that detects **runtime errors, vulnerabilities, and suspicious code patterns** in Ada programs.

### **Key Features**

- Detects **runtime errors** (e.g., buffer overflows, null dereferences).
- Identifies **security vulnerabilities** (e.g., unsafe type conversions).
- Provides **detailed reports** with explanations and suggestions.

### **Installation**

CodePeer is included with **GNAT Pro** or available for free use in open-source projects.

#### **Manual Installation**

1. Download CodePeer from [Adacore’s website](https://www.adacore.com/codepeer).
2. Follow the installation instructions.

---

### **Using CodePeer**

1. **Run CodePeer on your project:**
  ```bash
   codepeer -P my_project.gpr
  ```
2. **Review the HTML report** generated by CodePeer (e.g., `codepeer_report/index.html`).
3. **Address the issues** flagged in the report.

---

## **6. AdaControl**

**AdaControl** is a **coding standard enforcement tool** for Ada. It checks your code against **customizable rules** (e.g., MISRA, internal standards).

### **Key Features**

- Enforces **naming conventions** (e.g., `Lowercase_With_Underscores`).
- Detects **style violations** (e.g., unused variables, dead code).
- Supports **custom rule sets**.

### **Installation**

AdaControl is **open-source** and available on GitHub.

#### **Linux/macOS (Using Alire)**

```bash
alr with adacontrol
```

#### **Manual Installation**

1. Clone the repository:
  ```bash
   git clone https://github.com/AdaCore/ada-control.git
  ```
2. Build and install:
  ```bash
   cd ada-control
   make
   sudo make install
  ```

---

### **Using AdaControl**

1. **Create a configuration file** (`adacontrol.cfg`) to define rules:
  ```plaintext
   --  Example: Enforce lowercase identifiers
   +R1: Identifier in lower case with underscores
  ```
2. **Run AdaControl on your project:**
  ```bash
   adacontrol -P my_project.gpr -config adacontrol.cfg
  ```
3. **Review the output** for violations.

---

## **7. Libadalang**

**Libadalang** is a **framework for Ada source code analysis and manipulation**. It provides **libraries and tools** for parsing, analyzing, and transforming Ada code.

### **Key Features**

- **Parse Ada code** into an Abstract Syntax Tree (AST).
- **Analyze and manipulate** Ada code programmatically.
- **Build custom static analysis tools**.

### **Installation**

Libadalang is **open-source** and available via Alire.

#### **Using Alire**

```bash
alr with libadalang
```

#### **Manual Installation**

1. Clone the repository:
  ```bash
   git clone https://github.com/AdaCore/libadalang.git
  ```
2. Build and install:
  ```bash
   cd libadalang
   make
   sudo make install
  ```

---

### **Using Libadalang**

1. **Write a custom analysis tool** in Ada using Libadalang’s API:
  ```ada
  with Ada.Text_IO;          use Ada.Text_IO;
  with Libadalang.Analysis; use Libadalang.Analysis;
  with Libadalang.Common;   use Libadalang.Common;

  procedure Analyze_Code is
     Context : constant Analysis_Context := Create_Context;
     Unit    : constant Analysis_Unit := Context.Get_From_File ("my_file.adb");

     function Visit (Node : Ada_Node'Class) return Visit_Status is
     begin
        -- Example: Print all identifiers
        if Node.Kind = Ada_Identifier then
           Put_Line ("Found identifier: " & Node.Image);
        end if;
        return Into;
     end Visit;
  begin
     -- Traverse the AST and perform analysis
     Unit.Root.Traverse (Visit'Access);
  end Analyze_Code;
  ```
2. **Compile and run** your analysis tool.

---

## **8. SonarQube Ada Plugin**

**SonarQube** is a popular **code quality and security analysis platform**. The **Ada plugin** enables static analysis of Ada projects in SonarQube.

### **Key Features**

- **Code quality metrics** (e.g., complexity, duplication).
- **Security hotspot detection** (e.g., vulnerabilities).
- **Integration with CI/CD pipelines**.

### **Installation**

1. Install **SonarQube** (local or server).
2. Install the **Ada plugin** from the SonarQube Marketplace.

### **Using SonarQube for Ada**

1. **Configure your project** for SonarQube analysis:
  - Create a `sonar-project.properties` file:
2. **Run SonarQube analysis:**
  ```bash
   sonar-scanner
  ```
3. **View the results** in the SonarQube dashboard.

---

## **9. Comparison of Static Analysis Tools**


| **Tool**       | **Best For**                                 | **Strengths**                              | **Limitations**                     | **License**                        |
| -------------- | -------------------------------------------- | ------------------------------------------ | ----------------------------------- | ---------------------------------- |
| **GNATcheck**  | Coding standards, rule-based analysis.       | Highly customizable, integrates with GNAT. | Requires configuration.             | Proprietary (Free for open source) |
| **SPARK**      | Formal verification, high-assurance systems. | Guarantees absence of runtime errors.      | Limited to SPARK subset of Ada.     | Proprietary (Free for open source) |
| **CodePeer**   | Runtime error detection, security.           | Detects complex bugs, detailed reports.    | Proprietary (Free for open source). | Proprietary (Free for open source) |
| **AdaControl** | Coding standards, style checks.              | Open-source, customizable rules.           | Limited to static analysis.         | GPL                                |
| **Libadalang** | Custom analysis tools, AST manipulation.     | Flexible, powerful for custom tools.       | Requires programming knowledge.     | GPL                                |
| **SonarQube**  | Code quality, security, CI/CD integration.   | Broad ecosystem, supports many languages.  | Requires SonarQube setup.           | LGPL                               |


---

## **10. Integrating Static Analysis into Your Workflow**

### **A. Using GPRbuild**

If your project uses **GPRbuild**, you can integrate static analysis tools into your build process:

1. **Add a custom build step** in your `my_project.gpr` file:
  ```ada
   package Builder is
      for Switches ("Ada") use ("-g"); -- Enable debug symbols
   end Builder;

   package Compiler is
      for Default_Switches ("Ada") use ("-gnatwa"); -- Enable all warnings
   end Compiler;

   -- GPRbuild has no post-build hook: run GNATcheck as a separate step
   -- (see below)
  ```
2. **Build, then run GNATcheck** as a separate step:
  ```bash
   gprbuild -P my_project.gpr
   gnatcheck -P my_project.gpr
  ```

---

### **B. Using Alire**

If your project uses **Alire**, you can add static analysis as a custom command:

1. **Add a script** to run analysis tools in your project’s `alire.toml`:
  ```toml
  [build-switches]
  "*".debug_info = "Yes"

  [[actions]]
  type = "post-build"
  command = ["gnatcheck", "-P", "my_project.gpr"]
  ```
2. **Run the analysis** after building:
  ```bash
   alr build
  ```

---

## **11. Best Practices for Static Analysis**

1. **Start Early**: Integrate static analysis into your **development workflow** from the beginning.
2. **Customize Rules**: Tailor the rules to your **project’s coding standards**.
3. **Automate**: Run static analysis **automatically** (e.g., in CI/CD pipelines).
4. **Review Results**: Address **all critical issues** before merging code.
5. **Combine Tools**: Use **multiple tools** (e.g., AdaControl + CodePeer) for comprehensive analysis.

---

## **12. Troubleshooting**


| **Issue**              | **Solution**                                                              |
| ---------------------- | ------------------------------------------------------------------------- |
| `Tool not found`       | Ensure the tool is installed and added to your `PATH`.                    |
| `No rules configured`  | Create a configuration file (e.g., `gnatcheck.cfg`) and specify rules.    |
| `False positives`      | Adjust the tool’s sensitivity or exclude specific files.                  |
| `Slow analysis`        | Limit the scope (e.g., analyze only modified files) or use a faster tool. |
| `SPARK proof failures` | Add more annotations (e.g., `Pre`, `Post`) or simplify the code.          |


---

## **13. Useful Resources**

- [**Adacore Static Analysis Tools**](https://www.adacore.com/static-analysis): Official documentation for GNAT Static Analysis Suite.
- [**SPARK Documentation**](https://docs.adacore.com/spark2014-docs/html/lrm/): SPARK reference manual.
- [**CodePeer Documentation**](https://docs.adacore.com/codepeer-docs/html/): CodePeer user guide.
- [**AdaControl GitHub**](https://github.com/AdaCore/ada-control): Source code and issue tracker.
- [**Libadalang GitHub**](https://github.com/AdaCore/libadalang): Source code and examples.
- [**SonarQube Ada Plugin**](https://www.sonarqube.org/): SonarQube documentation.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!