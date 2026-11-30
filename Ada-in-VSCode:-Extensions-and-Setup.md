# Ada in VSCode: Extensions and Setup

This guide will help you set up **Visual Studio Code (VSCode)** for **Ada development** using extensions, so you can write, build, and debug Ada code efficiently.

---

## **Prerequisites**

Before you begin, ensure you have:

- [**VSCode**](https://code.visualstudio.com/) installed.
- [**GNAT**](Setting-Up-Ada-with-GNAT) (the Ada compiler) installed and available in your `PATH`.
- **(Optional)** [Alire](Using-Alire:-Ada%E2%80%99s-Package-Manager) installed if you plan to manage Ada projects with dependencies.

---

## **1. Installing VSCode Extensions for Ada**

To work with Ada in VSCode, you’ll need to install the following extensions:

### **Essential Extensions**


| **Extension**                                                                                                      | **Purpose**                                                                         | **Installation Link**                                                               |
| ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| [**Ada**](https://marketplace.visualstudio.com/items?itemName=Adacore.ada)                                         | Syntax highlighting, code navigation, and integration with the Ada Language Server. | [Install Ada Extension](vscode:extension/Adacore.ada)                               |
| [**CodeLLDB**](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)                            | Debugging support for Ada (and other languages) using LLDB.                         | [Install CodeLLDB](vscode:extension/vadimcn.vscode-lldb)                            |
| [**GNAT Studio Integration**](https://marketplace.visualstudio.com/items?itemName=Adacore.gnat-studio-integration) | (Optional) Integration with GNAT Studio for advanced features.                      | [Install GNAT Studio Integration](vscode:extension/Adacore.gnat-studio-integration) |


### **How to Install Extensions**

1. Open **VSCode**.
2. Go to the **Extensions** view by clicking the **Extensions icon** in the Activity Bar (or press `Ctrl+Shift+X` / `Cmd+Shift+X` on macOS).
3. Search for the extension by name (e.g., `Ada`).
4. Click **Install** for each extension.

---

## **2. Configuring VSCode for Ada**

### **A. Configuring the Ada Extension**

1. **Open VSCode Settings:**
  - Press `Ctrl+,` (or `Cmd+,` on macOS) to open **Settings**.
  - Search for `Ada`.
2. **Set the Ada Executable Path:**
  - Ensure the `Ada: Executable Path` setting points to your GNAT compiler (e.g., `gnat` or the full path like `/usr/bin/gnat`).
  - Example for **Windows**: `C:\GNAT\bin\gnat.exe`
  - Example for **Linux/macOS**: `/usr/bin/gnat`
3. **Enable the Language Server:**
  - Ensure `Ada: Use Language Server` is checked.

---

### **B. Configuring CodeLLDB for Debugging**

1. **Install LLDB:**
  - **Linux (Debian/Ubuntu):**
  - **macOS:**
    ```bash
    brew install lldb
    ```
  - **Windows:**  
  Download LLDB from the [LLVM releases page](https://github.com/llvm/llvm-project/releases) or use the version bundled with GNAT.
2. **Configure CodeLLDB in VSCode:**
  - Open the **Run and Debug** view (`Ctrl+Shift+D` / `Cmd+Shift+D`).
  - Click **Create a launch.json file** and select **LLDB**.
  - Replace the default configuration with the following for Ada:
    ```json
    {
      "version": "0.2.0",
      "configurations": [
        {
          "name": "Debug Ada",
          "type": "lldb",
          "request": "launch",
          "program": "${workspaceFolder}/<your_executable_name>",
          "args": [],
          "cwd": "${workspaceFolder}"
        }
      ]
    }
    ```
  - Replace `<your_executable_name>` with the name of your compiled Ada executable (e.g., `hello` or `hello.exe` on Windows).

---

## **3. Creating and Running an Ada Project in VSCode**

### **A. Create a Simple Ada Program**

1. **Create a new file** named `hello.adb` in your project folder:
  ```ada
   with Ada.Text_IO; use Ada.Text_IO;
  
   procedure Hello is
   begin
      Put_Line("Hello from VSCode!");
   end Hello;
  ```
2. **Save the file** (`Ctrl+S` / `Cmd+S`).

---

### **B. Build the Program**

1. **Open the integrated terminal** in VSCode (`Ctrl+`) or (`Cmd+`) on macOS).
2. **Compile the program:**
  ```bash
   gnatmake hello.adb
  ```
3. **Run the program:**
  - **Linux/macOS:**
  - **Windows:**
    ```bash
    hello.exe
    ```

---

### **C. Debug the Program**

1. **Set a breakpoint** by clicking to the left of a line number in your `hello.adb` file.
2. **Start debugging:**
  - Press `F5` or click the **Run and Debug** button in the Activity Bar.
  - Select the **Debug Ada** configuration you created earlier.
3. **VSCode will launch the debugger** and stop at your breakpoint.

---

## **4. Using Alire with VSCode**

If you’re using [Alire](Using-Alire:-Ada%E2%80%99s-Package-Manager) to manage your Ada projects:

1. **Open your Alire project folder** in VSCode.
2. **Use the integrated terminal** to run Alire commands:
  ```bash
   alr build
   alr run
  ```
3. **Configure the Ada extension** to recognize your Alire-managed project:
  - Ensure the `Ada: Project File` setting points to your `alire.toml` or `.gpr` file.

---

## **5. Recommended VSCode Settings for Ada**

Add the following to your `settings.json` (accessible via `Ctrl+,` / `Cmd+,` &gt; **Open Settings (JSON)**) for a better Ada experience:

```json
{
  "ada.executablePath": "gnat",
  "ada.useLanguageServer": true,
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "editor.formatOnSave": true,
  "[ada]": {
    "editor.defaultFormatter": "Adacore.ada"
  }
}
```

---

## **6. Keybindings (Optional)**

You can set up custom keybindings for Ada development in `keybindings.json`:

1. Open **Keyboard Shortcuts** (`Ctrl+K Ctrl+S` / `Cmd+K Cmd+S`).
2. Click the **Open Keyboard Shortcuts (JSON)** button.
3. Add the following to bind a key to **Build Ada Project**:
  ```json
   {
     "key": "ctrl+shift+b",
     "command": "workbench.action.tasks.build"
   }
  ```

---

## **7. Troubleshooting**


| **Issue**                           | **Solution**                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| Ada syntax highlighting not working | Ensure the Ada extension is installed and the file has a `.adb` or `.ads` extension. |
| Debugging not starting              | Verify that CodeLLDB is installed and the `launch.json` is correctly configured.     |
| GNAT not found                      | Ensure GNAT is installed and the path is correctly set in VSCode settings.           |
| Language Server not starting        | Check that `Ada: Use Language Server` is enabled in settings.                        |
| Alire commands not working          | Ensure Alire is installed and added to your `PATH`.                                  |


---

## **8. Useful Resources**

- [**Ada Extension for VSCode**](https://marketplace.visualstudio.com/items?itemName=Adacore.ada): Official extension documentation.
- [**CodeLLDB GitHub**](https://github.com/vadimcn/vscode-lldb): Debugger extension repository.
- [**GNAT User’s Guide**](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn.html): Official GNAT documentation.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!