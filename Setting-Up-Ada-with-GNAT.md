# Setting Up Ada with GNAT

This guide will walk you through the process of setting up the **Ada programming language** using the **GNAT compiler**, which is part of the GNU Compiler Collection (GCC). GNAT is the most widely used open-source Ada compiler and is available on most platforms.

---

## **Prerequisites**

Before you begin, ensure you have the following:

- A **Linux**, **macOS**, or **Windows** system.
- **Basic familiarity with the command line/terminal** (for installation and verification).
- **Administrator/sudo access** (for installing packages).

---

## **1. Installing GNAT**

The installation process varies depending on your operating system. Choose the method that applies to you.

### **Linux (Debian/Ubuntu and Derivatives)**

1. **Update your package list:**
  ```bash
   sudo apt update
  ```
2. **Install GNAT:**
  ```bash
   sudo apt install gnat
  ```
3. **(Optional) Install GPS (GNAT Programming Studio):**  
 GPS is an IDE for Ada development.
  ```bash
   sudo apt install gps
  ```

---

### **Linux (Fedora/RHEL/CentOS)**

1. **Install GNAT using `dnf`:**
  ```bash
   sudo dnf install gcc-gnat
  ```
2. **(Optional) Install GPS:**
  ```bash
   sudo dnf install gps
  ```

---

### **macOS (Using Homebrew)**

1. **Install Homebrew** (if not already installed):  
 Follow the instructions at [brew.sh](https://brew.sh).
2. **Install GNAT:**
  ```bash
   brew install gnat
  ```

---

### **Windows**

#### **Option 1: Using GNAT Community Edition (Recommended)**

1. **Download the installer** from [Adacore's GNAT Community download page](https://www.adacore.com/download).
2. **Run the installer** and follow the on-screen instructions.
3. **Add GNAT to your PATH** (if not automatically added).

#### **Option 2: Using MSYS2**

1. **Install MSYS2** from [msys2.org](https://www.msys2.org/).
2. **Open the MSYS2 terminal** and update packages:
  ```bash
   pacman -Syu
  ```
3. **Install GNAT:**
  ```bash
   pacman -S mingw-w64-x86_64-gnat
  ```

---

## **2. Verify the Installation**

After installation, verify that GNAT is working correctly:

1. **Open a terminal/command prompt.**
2. **Check the GNAT version:**
  ```bash
   gnat --version
  ```

   You should see output similar to:
3. **(Optional) Check GPS:**  
 If you installed GPS, run:
  ```bash
   gps
  ```

---

## **3. Write and Compile Your First Ada Program**

1. **Create a new file** named `hello.adb` with the following content:
  ```ada
   with Ada.Text_IO; use Ada.Text_IO;
  
   procedure Hello is
   begin
      Put_Line("Hello, Ada!");
   end Hello;
  ```
2. **Compile the program:**
  ```bash
   gnatmake hello.adb
  ```
3. **Run the executable:**
  - **Linux/macOS:**
  - **Windows:**
    ```bash
    hello.exe
    ```

   You should see the output:

---

## **4. Next Steps**

Now that you have GNAT installed, explore these resources to deepen your Ada knowledge:

- [**Ada Language Reference Manual**](https://www.adaic.org/resources/add_content/standards/22aarm/html/AA-RM.html): The official Ada standard.
- [**Adacore Documentation**](https://docs.adacore.com/): Comprehensive guides and tutorials.
- [**Learn Ada**](https://learn.adacore.com/): Free interactive courses.
- [**Ada on GitHub**](https://github.com/topics/ada): Explore open-source Ada projects.

---

## **5. Troubleshooting**

### **Common Issues and Fixes**


| **Issue**                              | **Solution**                                                                               |
| -------------------------------------- | ------------------------------------------------------------------------------------------ |
| `gnat: command not found`              | Ensure GNAT is installed and added to your `PATH`. Restart your terminal.                  |
| Permission denied when running `hello` | Make the file executable: `chmod +x hello` (Linux/macOS).                                  |
| GPS fails to start                     | Ensure you installed GPS and its dependencies. Try running `gps` from the terminal.        |
| GNAT not available in package manager  | Use the [GNAT Community installer](https://www.adacore.com/download) or build from source. |


---

### **Building GNAT from Source**

If GNAT is not available via your package manager, you can [build it from source](https://gcc.gnu.org/install/). This is advanced and typically unnecessary for most users.

---

## **Feedback and Contributions**

Found an issue or have suggestions? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!