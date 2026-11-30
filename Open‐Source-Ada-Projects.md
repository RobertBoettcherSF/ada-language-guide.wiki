# Open-Source Ada Projects

The **Ada open-source ecosystem** is **rich and diverse**, with projects spanning **compilers, web frameworks, embedded systems, databases, GUI libraries, and more**. These projects demonstrate Ada’s **strengths in reliability, safety, and performance**, making them ideal for **mission-critical, real-time, and high-assurance applications**.

This guide provides a **curated list of open-source Ada projects**, categorized by their **purpose and domain**. Whether you're looking to **contribute, learn, or use Ada in your own projects**, this list will help you **discover and explore** the best of what the Ada community has to offer.

---

## **1. Why Open-Source Ada Projects Matter**

Open-source Ada projects offer several **unique advantages**:

- **Reliability**: Ada’s **strong typing, compile-time checks, and runtime protections** make open-source projects **highly reliable**.
- **Safety**: Ada is widely used in **safety-critical systems** (e.g., aviation, defense, medical devices), and open-source projects benefit from this focus on **correctness and robustness**.
- **Performance**: Ada’s **efficient execution** and **low-level control** make it ideal for **high-performance applications**.
- **Community**: Contributing to open-source Ada projects allows you to **collaborate with experts**, learn best practices, and **give back to the community**.
- **Transparency**: Open-source projects provide **full visibility** into the codebase, making them ideal for **education, auditing, and customization**.

---

## **2. Compilers and Toolchains**

These projects focus on **Ada compilers, toolchains, and related tools** for building and analyzing Ada code.


| **Project**                                                                  | **Description**                                            | **GitHub Repository**                                                                 | **License** | **Key Features**                                            | **Good for Beginners?** |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------- | ----------- | ----------------------------------------------------------- | ----------------------- |
| [**GNAT (GNU Ada Translator)**](https://github.com/AdaCore/gcc)              | The **GNU Ada compiler**, part of GCC.                     | [AdaCore/gcc](https://github.com/AdaCore/gcc)                                         | GPL         | Full Ada 2022 support, cross-compilation, embedded targets. | ❌ (Advanced)            |
| [**GNAT Community**](https://www.adacore.com/download)                       | **Community edition** of GNAT for open-source use.         | [Adacore Downloads](https://www.adacore.com/download)                                 | GPL         | Free for open-source, supports multiple platforms.          | ✅ (Easy to start)       |
| [**GNAT Embedded**](https://github.com/AdaCore/gcc)                          | **GNAT for embedded targets** (ARM, AVR, RISC-V, etc.).    | [AdaCore/gcc](https://github.com/AdaCore/gcc)                                         | GPL         | Ravenscar profile, zero-footprint runtime.                  | ❌ (Advanced)            |
| [**Libadalang**](https://github.com/AdaCore/libadalang)                      | **Ada source code analysis framework**.                    | [AdaCore/libadalang](https://github.com/AdaCore/libadalang)                           | GPL         | Parsing, semantic analysis, rewriting.                      | ⚠️ (Intermediate)       |
| [**GNAT Studio**](https://github.com/AdaCore/gnatstudio)                     | **IDE for Ada development** (formerly GPS).                | [AdaCore/gnatstudio](https://github.com/AdaCore/gnatstudio)                           | GPL         | Debugging, project management, code navigation.             | ✅ (Easy to start)       |
| [**Ada Language Server**](https://github.com/Componolit/ada_language_server) | **Language Server Protocol (LSP) implementation** for Ada. | [Componolit/ada\_language\_server](https://github.com/Componolit/ada_language_server) | MIT         | VSCode integration, autocompletion, diagnostics.            | ⚠️ (Intermediate)       |


---

## **3. Package Managers**

These projects help **manage dependencies and build Ada projects**.


| **Project**                                                     | **Description**                                                            | **GitHub Repository**                                                     | **License** | **Key Features**                                          | **Good for Beginners?** |
| --------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ----------- | --------------------------------------------------------- | ----------------------- |
| [**Alire**](https://github.com/alire-project/alire)             | **Ada package manager** for fetching, building, and managing dependencies. | [alire-project/alire](https://github.com/alire-project/alire)             | GPL         | Dependency resolution, toolchain management, crate index. | ✅ (Easy to start)       |
| [**Alire Index**](https://github.com/alire-project/alire-index) | **Index of Ada crates** for Alire.                                         | [alire-project/alire-index](https://github.com/alire-project/alire-index) | GPL         | Centralized crate repository, version management.         | ✅ (Easy to start)       |


---

## **4. Web Frameworks and Servers**

These projects enable **web development in Ada**, from **REST APIs to full-stack applications**.


| **Project**                                                               | **Description**                                                        | **GitHub Repository**                                                   | **License** | **Key Features**                               | **Good for Beginners?** |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------- | ---------------------------------------------- | ----------------------- |
| [**AWA (Ada Web Application)**](https://github.com/Componolit/AWA)        | **Modern web framework** for Ada, inspired by Ruby on Rails and Flask. | [Componolit/AWA](https://github.com/Componolit/AWA)                     | MIT         | Routing, middleware, JSON support, WebSockets. | ✅ (Easy to start)       |
| [**AWS (Ada Web Server)**](https://github.com/AdaCore/aws)                | **Mature web server framework** for Ada.                               | [AdaCore/aws](https://github.com/AdaCore/aws)                           | GPL         | Modular, supports CGI, FastCGI, REST, SOAP.    | ⚠️ (Intermediate)       |
| [**Ada Server Faces (ASF)**](https://github.com/Adacore/ada-server-faces) | **MVC framework** for Ada, similar to JavaServer Faces.                | [Adacore/ada-server-faces](https://github.com/Adacore/ada-server-faces) | GPL         | MVC architecture, templating, REST support.    | ⚠️ (Intermediate)       |
| [**EWWW**](https://github.com/Componolit/ewww)                            | **Embedded web server** for Ada.                                       | [Componolit/ewww](https://github.com/Componolit/ewww)                   | MIT         | Lightweight, suitable for embedded systems.    | ✅ (Easy to start)       |
| [**Ada REST**](https://github.com/BlakeMcBride/Ada_REST)                  | **Lightweight REST server** for Ada.                                   | [BlakeMcBride/Ada\_REST](https://github.com/BlakeMcBride/Ada_REST)      | MIT         | Simple, minimal dependencies.                  | ✅ (Easy to start)       |
| [**Swagger Ada**](https://github.com/Componolit/swagger-ada)              | **Swagger/OpenAPI bindings** for Ada.                                  | [Componolit/swagger-ada](https://github.com/Componolit/swagger-ada)     | MIT         | Generate Ada code from OpenAPI specs.          | ⚠️ (Intermediate)       |


---

## **5. Database Libraries**

These projects provide **database connectivity and ORM support** for Ada.


| **Project**                                                             | **Description**                              | **GitHub Repository**                                                     | **License** | **Key Features**                                             | **Good for Beginners?** |
| ----------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------ | ----------------------- |
| [**Ada-SQLite**](https://github.com/Componolit/Ada-SQLite)              | **SQLite bindings** for Ada.                 | [Componolit/Ada-SQLite](https://github.com/Componolit/Ada-SQLite)         | MIT         | Type-safe, easy-to-use, supports transactions.               | ✅ (Easy to start)       |
| [**PostgreSQL-Ada**](https://github.com/Componolit/PostgreSQL-Ada)      | **PostgreSQL bindings** for Ada.             | [Componolit/PostgreSQL-Ada](https://github.com/Componolit/PostgreSQL-Ada) | MIT         | Async queries, prepared statements, full PostgreSQL support. | ⚠️ (Intermediate)       |
| [**MySQL-Ada**](https://github.com/BlakeMcBride/MySQL-Ada)              | **MySQL bindings** for Ada.                  | [BlakeMcBride/MySQL-Ada](https://github.com/BlakeMcBride/MySQL-Ada)       | MIT         | Simple, direct MySQL access.                                 | ✅ (Easy to start)       |
| [**SQLite-Ada (Alternative)**](https://github.com/lukes1412/sqlite-ada) | **Alternative SQLite binding** for Ada.      | [lukes1412/sqlite-ada](https://github.com/lukes1412/sqlite-ada)           | MIT         | Lightweight, easy to integrate.                              | ✅ (Easy to start)       |
| [**Matreshka**](https://github.com/isp-ras/matreshka)                   | **Framework with ORM and database support**. | [isp-ras/matreshka](https://github.com/isp-ras/matreshka)                 | GPL         | ORM, web framework, FastCGI.                                 | ⚠️ (Intermediate)       |
| [**Ada ODBC**](https://github.com/SimonWright/odbc-ada)                 | **ODBC bindings** for Ada.                   | [SimonWright/odbc-ada](https://github.com/SimonWright/odbc-ada)           | GPL         | Generic ODBC support for any database.                       | ⚠️ (Intermediate)       |
| [**Ada Oracle**](https://github.com/SimonWright/oracle-ada)             | **Oracle Database bindings** for Ada.        | [SimonWright/oracle-ada](https://github.com/SimonWright/oracle-ada)       | GPL         | Oracle Database connectivity.                                | ⚠️ (Intermediate)       |


---

## **6. GUI Libraries**

These projects enable **graphical user interface (GUI) development** in Ada.


| **Project**                                                      | **Description**                              | **GitHub Repository**                                                 | **License** | **Key Features**                                | **Good for Beginners?** |
| ---------------------------------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------- | ----------- | ----------------------------------------------- | ----------------------- |
| [**GtkAda**](https://github.com/AdaCore/gtkada)                  | **GTK bindings** for Ada.                    | [AdaCore/gtkada](https://github.com/AdaCore/gtkada)                   | LGPL        | Full GTK3 support, Glade integration.           | ⚠️ (Intermediate)       |
| [**QtAda**](https://github.com/qtada/qtada)                      | **Qt bindings** for Ada.                     | [qtada/qtada](https://github.com/qtada/qtada)                         | LGPL        | Qt5 support, Qt Creator integration.            | ⚠️ (Intermediate)       |
| [**FLORIST**](https://github.com/AdaCore/florist)                | **OpenGL bindings** for Ada.                 | [AdaCore/florist](https://github.com/AdaCore/florist)                 | GPL         | OpenGL 1.1-4.6 support, GLU, GLUT.              | ❌ (Advanced)            |
| [**Ada Binding for SDL2**](https://github.com/Componolit/sdlada) | **SDL2 bindings** for Ada.                   | [Componolit/sdlada](https://github.com/Componolit/sdlada)             | MIT         | 2D graphics, audio, input handling.             | ⚠️ (Intermediate)       |
| [**Ada Ncurses**](https://github.com/SimonWright/ada-ncurses)    | **Ncurses bindings** for terminal-based UIs. | [SimonWright/ada-ncurses](https://github.com/SimonWright/ada-ncurses) | GPL         | Terminal-based UI development.                  | ✅ (Easy to start)       |
| [**AGL (Ada Graphics Library)**](https://github.com/AdaCore/agl) | **2D graphics library** for Ada.             | [AdaCore/agl](https://github.com/AdaCore/agl)                         | GPL         | Vector graphics, image loading, font rendering. | ⚠️ (Intermediate)       |


---

## **7. Embedded Systems and Real-Time**

These projects are designed for **embedded systems, real-time applications, and hardware interfacing**.


| **Project**                                                                 | **Description**                                           | **GitHub Repository**                                                           | **License** | **Key Features**                             | **Good for Beginners?** |
| --------------------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------- | -------------------------------------------- | ----------------------- |
| [**Ada\_Drivers\_Library**](https://github.com/AdaCore/Ada_Drivers_Library) | **Embedded drivers** for Ada (e.g., STM32, Raspberry Pi). | [AdaCore/Ada\_Drivers\_Library](https://github.com/AdaCore/Ada_Drivers_Library) | Apache 2.0  | GPIO, UART, SPI, I2C, ADC, PWM.              | ⚠️ (Intermediate)       |
| [**Ada for STM32**](https://github.com/Componolit/Ada_STM32)                | **STM32 microcontroller drivers** for Ada.                | [Componolit/Ada\_STM32](https://github.com/Componolit/Ada_STM32)                | MIT         | HAL for STM32, examples, Ravenscar support.  | ✅ (Easy to start)       |
| [**Ravenscar Kernel**](https://github.com/Componolit/ravenscar-kernel)      | **Ravenscar-compliant kernel** for embedded systems.      | [Componolit/ravenscar-kernel](https://github.com/Componolit/ravenscar-kernel)   | MIT         | Real-time, deterministic, minimal runtime.   | ❌ (Advanced)            |
| [**Ada on Bare Metal**](https://github.com/Componolit/ada-bare-metal)       | **Bare-metal Ada** for embedded targets.                  | [Componolit/ada-bare-metal](https://github.com/Componolit/ada-bare-metal)       | MIT         | No OS, direct hardware access.               | ❌ (Advanced)            |
| [**LEON Ada**](https://github.com/esa/leon-ada)                             | **Ada for LEON processors** (used in space applications). | [esa/leon-ada](https://github.com/esa/leon-ada)                                 | GPL         | SPARC/LEON support, space-grade reliability. | ❌ (Advanced)            |
| [**Ada on Arduino**](https://github.com/Componolit/ada-arduino)             | **Ada support for Arduino**.                              | [Componolit/ada-arduino](https://github.com/Componolit/ada-arduino)             | MIT         | Arduino Uno, Mega, and other boards.         | ✅ (Easy to start)       |
| [**Ada on ESP32**](https://github.com/Componolit/ada-esp32)                 | **Ada support for ESP32 microcontrollers**.               | [Componolit/ada-esp32](https://github.com/Componolit/ada-esp32)                 | MIT         | Wi-Fi, Bluetooth, GPIO, and more.            | ⚠️ (Intermediate)       |


---

## **8. Real-Time and Concurrency**

These projects focus on **real-time systems, concurrency, and parallelism** in Ada.


| **Project**                                                              | **Description**                                             | **GitHub Repository**                                                       | **License** | **Key Features**                           | **Good for Beginners?** |
| ------------------------------------------------------------------------ | ----------------------------------------------------------- | --------------------------------------------------------------------------- | ----------- | ------------------------------------------ | ----------------------- |
| [**PolyORB**](https://github.com/AdaCore/polyorb)                        | **High-assurance middleware** for distributed systems.      | [AdaCore/polyorb](https://github.com/AdaCore/polyorb)                       | GPL         | CORBA, DDS, real-time support.             | ❌ (Advanced)            |
| [**Ada Real-Time Extensions**](https://github.com/AdaCore/ada-real-time) | **Extensions for real-time Ada** (e.g., Ravenscar, Jorvik). | [AdaCore/ada-real-time](https://github.com/AdaCore/ada-real-time)           | GPL         | Real-time scheduling, priority management. | ❌ (Advanced)            |
| [**Concurrency in Ada**](https://github.com/Componolit/ada-concurrency)  | **Examples and utilities** for Ada concurrency.             | [Componolit/ada-concurrency](https://github.com/Componolit/ada-concurrency) | MIT         | Tasking, protected objects, rendezvous.    | ⚠️ (Intermediate)       |


---

## **9. Static Analysis and Formal Verification**

These projects focus on **static analysis, formal verification, and code quality** for Ada.


| **Project**                                              | **Description**                                          | **GitHub Repository**                                         | **License**                | **Key Features**                                    | **Good for Beginners?** |
| -------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------- | -------------------------- | --------------------------------------------------- | ----------------------- |
| [**SPARK**](https://github.com/AdaCore/spark)            | **Formally verifiable subset of Ada**.                   | [AdaCore/spark](https://github.com/AdaCore/spark)             | GPL                        | Formal proof, pre/post conditions, ghost code.      | ❌ (Advanced)            |
| [**CodePeer**](https://www.adacore.com/codepeer)         | **Static analysis tool** for Ada (free for open-source). | [Adacore CodePeer](https://www.adacore.com/codepeer)          | Proprietary (Free for OSS) | Runtime error detection, security analysis.         | ⚠️ (Intermediate)       |
| [**GNATcheck**](https://github.com/AdaCore/gnatcheck)    | **Coding standard enforcement** tool.                    | [AdaCore/gnatcheck](https://github.com/AdaCore/gnatcheck)     | GPL                        | MISRA Ada, custom rules, style checks.              | ⚠️ (Intermediate)       |
| [**AdaControl**](https://github.com/AdaCore/ada-control) | **Custom rule-based analysis** for Ada.                  | [AdaCore/ada-control](https://github.com/AdaCore/ada-control) | GPL                        | Flexible rule definitions, project-specific checks. | ⚠️ (Intermediate)       |
| [**GNATmetric**](https://github.com/AdaCore/gnatmetric)  | **Code metrics tool** for Ada.                           | [AdaCore/gnatmetric](https://github.com/AdaCore/gnatmetric)   | GPL                        | Complexity, LOC, maintainability metrics.           | ✅ (Easy to start)       |


---

## **10. Testing Frameworks**

These projects provide **testing tools and frameworks** for Ada.


| **Project**                                                                                 | **Description**                                    | **GitHub Repository**                                                                        | **License** | **Key Features**                      | **Good for Beginners?** |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------- | ------------------------------------- | ----------------------- |
| [**AUnit**](https://github.com/AdaCore/aunit)                                               | **Unit testing framework** for Ada.                | [AdaCore/aunit](https://github.com/AdaCore/aunit)                                            | GPL         | Test cases, assertions, test suites.  | ✅ (Easy to start)       |
| [**GNATtest**](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnattest.html) | **Testing tool** for Ada (included with GNAT Pro). | [GNATtest Docs](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnattest.html) | GPL         | Coverage analysis, test generation.   | ⚠️ (Intermediate)       |
| [**Ahven**](https://github.com/SimonWright/ahven)                                           | **Alternative unit testing framework** for Ada.    | [SimonWright/ahven](https://github.com/SimonWright/ahven)                                    | GPL         | Simple, lightweight, no dependencies. | ✅ (Easy to start)       |


---

## **11. HTTP and Networking**

These projects provide **HTTP, networking, and web-related functionality** for Ada.


| **Project**                                                      | **Description**                  | **GitHub Repository**                                                   | **License** | **Key Features**                              | **Good for Beginners?** |
| ---------------------------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------- | ----------- | --------------------------------------------- | ----------------------- |
| [**HAC (HTTP Ada Client)**](https://github.com/Componolit/HAC)   | **HTTP client library** for Ada. | [Componolit/HAC](https://github.com/Componolit/HAC)                     | MIT         | HTTP/1.1, chunked responses, easy-to-use API. | ✅ (Easy to start)       |
| [**Ada WebSocket**](https://github.com/Componolit/ada-websocket) | **WebSocket library** for Ada.   | [Componolit/ada-websocket](https://github.com/Componolit/ada-websocket) | MIT         | Client and server support, async I/O.         | ⚠️ (Intermediate)       |
| [**Ada SMTP**](https://github.com/Componolit/ada-smtp)           | **SMTP client library** for Ada. | [Componolit/ada-smtp](https://github.com/Componolit/ada-smtp)           | MIT         | Send emails, attachments, TLS support.        | ✅ (Easy to start)       |
| [**Ada DNS**](https://github.com/Componolit/ada-dns)             | **DNS client library** for Ada.  | [Componolit/ada-dns](https://github.com/Componolit/ada-dns)             | MIT         | DNS queries, async support.                   | ⚠️ (Intermediate)       |
| [**Ada SSH**](https://github.com/Componolit/ada-ssh)             | **SSH client library** for Ada.  | [Componolit/ada-ssh](https://github.com/Componolit/ada-ssh)             | MIT         | Secure shell, SFTP, port forwarding.          | ⚠️ (Intermediate)       |


---

## **12. JSON and Serialization**

These projects provide **JSON and serialization support** for Ada.


| **Project**                                                          | **Description**                  | **GitHub Repository**                                                       | **License** | **Key Features**                            | **Good for Beginners?** |
| -------------------------------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------- | ----------- | ------------------------------------------- | ----------------------- |
| [**JSON-Ada**](https://github.com/Componolit/JSON-Ada)               | **JSON library** for Ada.        | [Componolit/JSON-Ada](https://github.com/Componolit/JSON-Ada)               | MIT         | Parsing, serialization, type-safe bindings. | ✅ (Easy to start)       |
| [**YAML-Ada**](https://github.com/Componolit/yaml-ada)               | **YAML library** for Ada.        | [Componolit/yaml-ada](https://github.com/Componolit/yaml-ada)               | MIT         | Parsing, serialization, YAML 1.2 support.   | ⚠️ (Intermediate)       |
| [**MessagePack-Ada**](https://github.com/Componolit/MessagePack-Ada) | **MessagePack library** for Ada. | [Componolit/MessagePack-Ada](https://github.com/Componolit/MessagePack-Ada) | MIT         | Binary serialization, compact format.       | ⚠️ (Intermediate)       |
| [**TOML-Ada**](https://github.com/Componolit/toml-ada)               | **TOML library** for Ada.        | [Componolit/toml-ada](https://github.com/Componolit/toml-ada)               | MIT         | Parsing, serialization, TOML v1.0 support.  | ✅ (Easy to start)       |


---

## **13. Cryptography**

These projects provide **cryptographic functionality** for Ada.


| **Project**                                                              | **Description**                   | **GitHub Repository**                                                 | **License** | **Key Features**              | **Good for Beginners?** |
| ------------------------------------------------------------------------ | --------------------------------- | --------------------------------------------------------------------- | ----------- | ----------------------------- | ----------------------- |
| [**Ada Cryptography Library**](https://github.com/Componolit/ada-crypto) | **Cryptography library** for Ada. | [Componolit/ada-crypto](https://github.com/Componolit/ada-crypto)     | MIT         | AES, SHA, RSA, ECC, hashing.  | ⚠️ (Intermediate)       |
| [**Ada OpenSSL**](https://github.com/SimonWright/ada-openssl)            | **OpenSSL bindings** for Ada.     | [SimonWright/ada-openssl](https://github.com/SimonWright/ada-openssl) | GPL         | TLS/SSL, encryption, hashing. | ⚠️ (Intermediate)       |
| [**AdaLibreSSL**](https://github.com/Componolit/adalibressl)             | **LibreSSL bindings** for Ada.    | [Componolit/adalibressl](https://github.com/Componolit/adalibressl)   | MIT         | Lightweight, modern, secure.  | ⚠️ (Intermediate)       |


---

## **14. Game Development**

These projects enable **game development** in Ada.


| **Project**                                                          | **Description**              | **GitHub Repository**                                                       | **License** | **Key Features**                                       | **Good for Beginners?** |
| -------------------------------------------------------------------- | ---------------------------- | --------------------------------------------------------------------------- | ----------- | ------------------------------------------------------ | ----------------------- |
| [**Ada Game Engine**](https://github.com/Componolit/ada-game-engine) | **2D game engine** for Ada.  | [Componolit/ada-game-engine](https://github.com/Componolit/ada-game-engine) | MIT         | Sprite rendering, collision detection, input handling. | ⚠️ (Intermediate)       |
| [**Ada SDL2**](https://github.com/Componolit/sdlada)                 | **SDL2 bindings** for Ada.   | [Componolit/sdlada](https://github.com/Componolit/sdlada)                   | MIT         | 2D graphics, audio, input.                             | ⚠️ (Intermediate)       |
| [**Ada OpenGL**](https://github.com/AdaCore/florist)                 | **OpenGL bindings** for Ada. | [AdaCore/florist](https://github.com/AdaCore/florist)                       | GPL         | OpenGL 1.1-4.6, GLU, GLUT.                             | ❌ (Advanced)            |
| [**Ada Raylib**](https://github.com/Componolit/ada-raylib)           | **Raylib bindings** for Ada. | [Componolit/ada-raylib](https://github.com/Componolit/ada-raylib)           | MIT         | Easy-to-use, cross-platform, 2D/3D.                    | ✅ (Easy to start)       |


---

## **15. Scientific Computing and Mathematics**

These projects focus on **scientific computing, mathematics, and numerical analysis** in Ada.


| **Project**                                                             | **Description**                          | **GitHub Repository**                                                     | **License** | **Key Features**                             | **Good for Beginners?** |
| ----------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------- | ----------- | -------------------------------------------- | ----------------------- |
| [**Ada Numerical Library**](https://github.com/Componolit/ada-numerics) | **Numerical computing library** for Ada. | [Componolit/ada-numerics](https://github.com/Componolit/ada-numerics)     | MIT         | Linear algebra, interpolation, root finding. | ⚠️ (Intermediate)       |
| [**Ada Boost**](https://github.com/Componolit/ada-boost)                | **Port of Boost libraries** to Ada.      | [Componolit/ada-boost](https://github.com/Componolit/ada-boost)           | MIT         | Containers, algorithms, utilities.           | ⚠️ (Intermediate)       |
| [**Ada Statistics**](https://github.com/Componolit/ada-statistics)      | **Statistics library** for Ada.          | [Componolit/ada-statistics](https://github.com/Componolit/ada-statistics) | MIT         | Descriptive statistics, hypothesis testing.  | ⚠️ (Intermediate)       |
| [**Ada Plot**](https://github.com/Componolit/ada-plot)                  | **Plotting library** for Ada.            | [Componolit/ada-plot](https://github.com/Componolit/ada-plot)             | MIT         | 2D/3D plotting, export to PNG/SVG.           | ✅ (Easy to start)       |


---

## **16. Miscellaneous Projects**

These projects cover **a variety of other use cases** for Ada.


| **Project**                                                                         | **Description**                             | **GitHub Repository**                                                           | **License** | **Key Features**                                | **Good for Beginners?** |
| ----------------------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------- | ----------- | ----------------------------------------------- | ----------------------- |
| [**Ada Standard Library Extensions**](https://github.com/Componolit/ada-extensions) | **Extensions to the Ada standard library**. | [Componolit/ada-extensions](https://github.com/Componolit/ada-extensions)       | MIT         | Containers, algorithms, utilities.              | ✅ (Easy to start)       |
| [**Ada CLI**](https://github.com/Componolit/ada-cli)                                | **Command-line parsing library** for Ada.   | [Componolit/ada-cli](https://github.com/Componolit/ada-cli)                     | MIT         | Argument parsing, subcommands, help generation. | ✅ (Easy to start)       |
| [**Ada Logging**](https://github.com/Componolit/ada-logging)                        | **Logging library** for Ada.                | [Componolit/ada-logging](https://github.com/Componolit/ada-logging)             | MIT         | File/console logging, log levels, formatting.   | ✅ (Easy to start)       |
| [**Ada Configuration**](https://github.com/Componolit/ada-configuration)            | **Configuration file parsing** for Ada.     | [Componolit/ada-configuration](https://github.com/Componolit/ada-configuration) | MIT         | INI, JSON, TOML support.                        | ✅ (Easy to start)       |
| [**Ada Scripting**](https://github.com/Componolit/ada-scripting)                    | **Scripting support** for Ada.              | [Componolit/ada-scripting](https://github.com/Componolit/ada-scripting)         | MIT         | Shebang support, dynamic evaluation.            | ⚠️ (Intermediate)       |
| [**Ada Shell**](https://github.com/Componolit/ada-shell)                            | **Shell-like environment** for Ada.         | [Componolit/ada-shell](https://github.com/Componolit/ada-shell)                 | MIT         | REPL, command history, tab completion.          | ⚠️ (Intermediate)       |
| [**Ada Markdown**](https://github.com/Componolit/ada-markdown)                      | **Markdown parser** for Ada.                | [Componolit/ada-markdown](https://github.com/Componolit/ada-markdown)           | MIT         | Parsing, rendering, HTML output.                | ✅ (Easy to start)       |


---

## **17. How to Contribute to Open-Source Ada Projects**

### **A. Getting Started**

1. **Choose a Project**: Pick a project that **interests you** and aligns with your **skills and goals**.
2. **Fork the Repository**: Create a **fork** of the project on GitHub/GitLab.
3. **Clone the Repository**: Clone your fork locally and set up the **development environment**.
4. **Read the Documentation**: Check the project’s **README, CONTRIBUTING.md, and issue tracker**.
5. **Find an Issue**: Look for **beginner-friendly issues** (e.g., labeled `good first issue` or `help wanted`).

---

### **B. Making Your First Contribution**

1. **Create a Branch**: Create a **new branch** for your contribution.
  ```bash
   git checkout -b my-first-contribution
  ```
2. **Make Changes**: Implement your **feature, bug fix, or improvement**.
3. **Test Your Changes**: Run the project’s **test suite** to ensure everything works.
4. **Commit Your Changes**: Write **clear, descriptive commit messages**.
  ```bash
   git commit -m "Fix: Resolve issue with JSON parsing of empty arrays"
  ```
5. **Push Your Changes**: Push your branch to your fork.
  ```bash
   git push origin my-first-contribution
  ```
6. **Open a Pull Request (PR)**: Submit a **PR** to the original repository and **describe your changes**.

---

### **C. Best Practices for Contributing**

1. **Follow Coding Standards**: Adhere to the project’s **coding style and conventions**.
2. **Write Tests**: Include **unit tests** or **integration tests** for your changes.
3. **Update Documentation**: Update **READMEs, wikis, or comments** to reflect your changes.
4. **Respond to Feedback**: Be **responsive and open** to feedback from maintainers.
5. **Keep PRs Small**: Submit **small, focused PRs** rather than large, monolithic changes.
6. **Be Patient**: Maintainers may take time to **review and merge** your contributions.

---

## **18. Finding More Open-Source Ada Projects**

### **A. GitHub**

- [**Ada Topics**](https://github.com/topics/ada): List of **Ada repositories** sorted by stars.
- [**Ada Language Search**](https://github.com/search?q=language%3Aada&type=repositories): All **Ada repositories** on GitHub.
- [**Trending Ada Repositories**](https://github.com/trending?language=ada): **Trending Ada projects** on GitHub.

### **B. GitLab**

- [**Ada Projects on GitLab**](https://gitlab.com/explore/projects?search=ada): List of **Ada projects** on GitLab.

### **C. Other Platforms**

- [**SourceForge: Ada Projects**](https://sourceforge.net/directory/language:ada/): **Ada projects** on SourceForge.
- [**Bitbucket: Ada Projects**](https://bitbucket.org/repo/all?name=ada): **Ada projects** on Bitbucket.

---

## **19. Resources for Open-Source Ada Development**


| **Resource**                                                                                             | **Description**                                               | **Link**                                                                       |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [**AdaCore GitHub**](https://github.com/AdaCore)                                                         | **Official Adacore repositories** (GNAT, SPARK, Alire, etc.). | [github.com/AdaCore](https://github.com/AdaCore)                               |
| [**Alire Index**](https://alire.ada.dev/crates)                                                          | **Index of Ada crates** for Alire.                            | [alire.ada.dev/crates](https://alire.ada.dev/crates)                           |
| [**Ada Open-Source Directory**](https://www.adaic.org/resources/open-source/)                            | **Directory of open-source Ada projects**.                    | [AdaIC Open-Source](https://www.adaic.org/resources/open-source/)              |
| [**Ada Wiki: Open-Source Projects**](https://en.wikibooks.org/wiki/Ada_Programming/Open_Source_Projects) | **List of open-source Ada projects** on the Ada Wiki.         | [Ada Wiki](https://en.wikibooks.org/wiki/Ada_Programming/Open_Source_Projects) |
| [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide)               | **This guide!**                                               | [Ada Language Guide](https://github.com/RobertBoettcherSF/ada-language-guide)    |


---

## **20. Summary of Project Categories**


| **Category**                  | **Purpose**                                 | **Example Projects**                                    |
| ----------------------------- | ------------------------------------------- | ------------------------------------------------------- |
| **Compilers and Toolchains**  | Ada compilers, IDEs, and development tools. | GNAT, GNAT Studio, Libadalang.                          |
| **Package Managers**          | Dependency and build management.            | Alire, Alire Index.                                     |
| **Web Frameworks**            | Web development in Ada.                     | AWA, AWS, Ada Server Faces.                             |
| **Database Libraries**        | Database connectivity and ORM.              | Ada-SQLite, PostgreSQL-Ada, Matreshka.                  |
| **GUI Libraries**             | Graphical user interfaces.                  | GtkAda, QtAda, SDLada.                                  |
| **Embedded Systems**          | Embedded and real-time development.         | Ada\_Drivers\_Library, Ada for STM32, Ravenscar Kernel. |
| **Real-Time and Concurrency** | Real-time systems and concurrency.          | PolyORB, Ada Real-Time Extensions.                      |
| **Static Analysis**           | Code analysis and verification.             | SPARK, CodePeer, GNATcheck.                             |
| **Testing Frameworks**        | Unit testing and test automation.           | AUnit, GNATtest, Ahven.                                 |
| **HTTP and Networking**       | HTTP, WebSockets, and networking.           | HAC, Ada WebSocket, Ada SMTP.                           |
| **JSON and Serialization**    | JSON, YAML, TOML, and binary serialization. | JSON-Ada, YAML-Ada, MessagePack-Ada.                    |
| **Cryptography**              | Cryptographic libraries.                    | Ada Cryptography Library, Ada OpenSSL.                  |
| **Game Development**          | Game engines and libraries.                 | Ada Game Engine, Ada SDL2, Ada Raylib.                  |
| **Scientific Computing**      | Numerical analysis and mathematics.         | Ada Numerical Library, Ada Statistics.                  |
| **Miscellaneous**             | Utilities, CLI tools, and more.             | Ada CLI, Ada Logging, Ada Configuration.                |


---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? **Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide)** or open an issue! If you know of other open-source Ada projects not listed here, feel free to **add them to this list** or submit a PR.