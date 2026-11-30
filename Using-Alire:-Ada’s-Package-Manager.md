# Using Alire: Ada’s Package Manager

**Alire** is Ada’s official package manager, designed to simplify dependency management, project scaffolding, and toolchain handling. It allows you to easily fetch, build, and integrate Ada libraries and tools into your projects.

---

## **Prerequisites**

Before using Alire, ensure you have:

- A working **Ada environment** (GNAT installed). See the [Setting Up Ada with GNAT](Setting-Up-Ada-with-GNAT) guide if you haven’t set this up yet.
- **Python 3.6+** (required to run Alire).
- **Git** (for cloning repositories).

---

## **1. Installing Alire**

### **Linux/macOS/Windows (via Python)**

1. **Open a terminal/command prompt.**
2. **Install Alire using `pip`:**
  ```bash
   pip install alire
  ```

   If you encounter permission issues, use:
3. **Add Alire to your `PATH`:**
  - If you installed Alire with `--user`, ensure `~/.local/bin` (or `%APPDATA%\Python\Scripts` on Windows) is in your `PATH`.
  - Restart your terminal.
4. **Verify the installation:**
  ```bash
   alr --version
  ```

   You should see the installed version (e.g., `Alire 2.0.0`).

---

## **2. Basic Alire Commands**

Alire provides a set of commands to manage projects and dependencies. Here are the most common ones:


| **Command**              | **Description**                                  |
| ------------------------ | ------------------------------------------------ |
| `alr --version`          | Check the installed version of Alire.            |
| `alr update`             | Update Alire and its index of available crates.  |
| `alr toolchain`          | List or manage available toolchains.             |
| `alr new <project_name>` | Create a new Ada project.                        |
| `alr get <crate>`        | Fetch a crate (library) and its dependencies.    |
| `alr build`              | Build the current project.                       |
| `alr run`                | Run the current project.                         |
| `alr exec <command>`     | Execute a command in the context of the project. |
| `alr with <crate>`       | Add a dependency to your project.                |
| `alr show <crate>`       | Display information about a crate.               |


---

## **3. Creating a New Project**

1. **Create a new project:**
  ```bash
   alr new hello_alire
  ```

   This creates a new directory `hello_alire` with a basic project structure.
2. **Navigate into the project directory:**
  ```bash
   cd hello_alire
  ```
3. **Build the project:**
  ```bash
   alr build
  ```
4. **Run the project:**
  ```bash
   alr run
  ```

---

## **4. Adding Dependencies**

Alire makes it easy to add dependencies (called *crates*) to your project.

1. **Search for available crates:**
  ```bash
   alr search <keyword>
  ```

   For example, to search for a logging library:
2. **Add a dependency to your project:**
  ```bash
   alr with <crate_name>
  ```

   For example, to add the `AUnit` testing framework:

   This updates your `alire.toml` file to include the dependency.
3. **Build the project with dependencies:**
  ```bash
   alr build
  ```

   Alire automatically fetches and builds the required dependencies.

---

## **5. Managing Toolchains**

Alire can manage multiple Ada toolchains (compilers) for you.

1. **List available toolchains:**
  ```bash
   alr toolchain
  ```
2. **Select a toolchain for your project:**
  ```bash
   alr toolchain --select <toolchain_name>
  ```

   For example, to use GNAT Community:
3. **Install a new toolchain:**
  ```bash
   alr toolchain --install <toolchain_name>
  ```

---

## **6. Working with Existing Projects**

If you have an existing Ada project, you can integrate Alire into it:

1. **Navigate to your project directory.**
2. **Initialize Alire in the project:**
  ```bash
   alr init
  ```

   This creates an `alire.toml` file for your project.
3. **Add dependencies and build:**
  ```bash
   alr with <crate_name>
   alr build
  ```

---

## **7. Updating Alire and Crates**

1. **Update Alire itself:**
  ```bash
   alr update
  ```
2. **Update project dependencies:**
  ```bash
   alr update <crate_name>
  ```

   Or update all dependencies:

---

## **8. Example: Using a Crate**

Let’s create a project that uses `Ada.Text_IO` (from the standard library, no crate needed) and a third-party crate like `AUnit`.

1. **Create a new project:**
  ```bash
   alr new demo_project
   cd demo_project
  ```
2. **Add `AUnit` as a dependency:**
  ```bash
   alr with aunit
  ```
3. **Add a test package and edit `src/demo_project.adb`** (GNAT wants one unit per file, so this is three files):
  ```ada
  -- src/demo_tests.ads
  with AUnit;            use AUnit;
  with AUnit.Test_Cases; use AUnit.Test_Cases;

  package Demo_Tests is
     type Simple_Test is new Test_Case with null record;
     overriding procedure Register_Tests (Test : in out Simple_Test);
     overriding function Name (Test : Simple_Test) return Message_String;
  end Demo_Tests;

  -- src/demo_tests.adb
  with Ada.Text_IO; use Ada.Text_IO;

  package body Demo_Tests is
     procedure Test_Example (Test : in out Test_Case'Class) is
        pragma Unreferenced (Test);
     begin
        Put_Line ("Running a simple AUnit test!");
     end Test_Example;

     overriding procedure Register_Tests (Test : in out Simple_Test) is
        use AUnit.Test_Cases.Registration;
     begin
        Register_Routine (Test, Test_Example'Access, "Example test");
     end Register_Tests;

     overriding function Name (Test : Simple_Test) return Message_String is
       (Format ("Simple_Test"));
  end Demo_Tests;

  -- src/demo_project.adb
  with Ada.Text_IO; use Ada.Text_IO;
  with AUnit.Reporter.Text;
  with AUnit.Run;
  with AUnit.Test_Suites; use AUnit.Test_Suites;
  with Demo_Tests;

  procedure Demo_Project is
     function Suite return Access_Test_Suite is
        S : constant Access_Test_Suite := new Test_Suite;
     begin
        S.Add_Test (new Demo_Tests.Simple_Test);
        return S;
     end Suite;

     procedure Run is new AUnit.Run.Test_Runner (Suite);
     Reporter : AUnit.Reporter.Text.Text_Reporter;
  begin
     Put_Line ("Hello from Demo Project!");
     Run (Reporter);
  end Demo_Project;
  ```
4. **Build and run:**
  ```bash
   alr build
   alr run
  ```

---

## **9. Troubleshooting**


| **Issue**                | **Solution**                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| `alr: command not found` | Ensure Alire is installed and added to your `PATH`. Restart your terminal.                   |
| `No toolchain available` | Install a toolchain using `alr toolchain --install <toolchain_name>`.                        |
| `Dependency not found`   | Run `alr update` to refresh the crate index.                                                 |
| Build failures           | Check the error message and ensure all dependencies are correctly specified in `alire.toml`. |
| Permission errors        | Use `pip install --user alire` and ensure `~/.local/bin` is in your `PATH`.                  |


---

## **10. Useful Resources**

- [**Alire Documentation**](https://alire.ada.dev/): Official Alire documentation.
- [**Alire Crate Catalog**](https://alire.ada.dev/crates): Browse available crates.
- [**Alire GitHub Repository**](https://github.com/alire-project/alire): Source code and issue tracker.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!