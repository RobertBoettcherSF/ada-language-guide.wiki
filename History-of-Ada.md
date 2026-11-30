# History of Ada

> *Ada’s history is a story of innovation, collaboration, and a relentless pursuit of reliability in software engineering. From its origins in the U.S. Department of Defense to its modern use in critical systems worldwide, Ada has evolved to meet the demands of safety-critical and high-assurance applications. This page explores the milestones, people, and ideas that shaped Ada into the language it is today.*

---

## 🌍 **Origins: The Need for a Reliable Language**

### **The Software Crisis of the 1970s**

In the **1970s**, the U.S. Department of Defense (DoD) faced a growing **software crisis**:

- **Rising Costs:** Software development costs were skyrocketing, often exceeding hardware costs.
- **Unreliability:** Bugs and failures in software led to **catastrophic consequences** in defense systems.
- **Lack of Standardization:** Hundreds of programming languages were in use, leading to **fragmentation and inefficiency**.
- **Maintenance Nightmares:** Existing systems were difficult to maintain, extend, or reuse.

The DoD recognized that **software reliability** was critical for national security and began searching for a solution.

---

### **The Steelman Requirements (1975)**

In **1975**, the DoD published the **"Steelman" requirements** (named after its author, **Colonel William A. Whitaker**), a document outlining the need for a **common, high-level programming language** for embedded computer systems. The requirements included:

- **Readability:** Code should be easy to read, understand, and maintain.
- **Reliability:** The language should **prevent errors** at compile-time and runtime.
- **Modularity:** Support for **separate compilation** and modular design.
- **Efficiency:** Generated code should be **as efficient as hand-written assembly**.
- **Portability:** Programs should run on **multiple hardware platforms** with minimal changes.
- **Concurrency:** Support for **parallel processing** and real-time systems.
- **Exception Handling:** Robust mechanisms for **error detection and recovery**.

These requirements laid the foundation for what would become **Ada**.

---

## 🚀 **The Birth of Ada (1977–1983)**

### **The Language Design Competition**

In **1977**, the DoD announced a **competition** to design a new programming language based on the Steelman requirements. Four teams were selected to develop proposals:


| **Team**   | **Lead**        | **Affiliation**             |
| ---------- | --------------- | --------------------------- |
| **Red**    | Jean Ichbiah    | CII Honeywell Bull (France) |
| **Green**  | John Goodenough | SofTech, Inc. (USA)         |
| **Blue**   | Andrew Singer   | IBM Federal Systems (USA)   |
| **Yellow** | John Buxton     | Intermetrics, Inc. (USA)    |


After a rigorous evaluation, the **Red team**, led by **Jean Ichbiah**, was selected as the winner in **1979**. Their design was chosen for its **clarity, simplicity, and completeness**.

---

### **Jean Ichbiah and the Red Team**

- **Jean Ichbiah** (1940–2007), a French computer scientist, was the **principal designer** of Ada.
- The Red team included experts from **France, Germany, the UK, and the USA**, reflecting Ada’s international roots.
- The language was named **"Ada"** in honor of **Ada Lovelace** (1815–1852), the world’s first programmer and daughter of poet Lord Byron.

---

### **Development and Standardization**

- **1979–1980:** The Red team refined the language design, resulting in **Ada 80** (the initial version).
- **1980:** The DoD **mandated** the use of Ada for all new defense software projects.
- **1983:** The **ANSI/MIL-STD-1815A** standard was published, officially defining **Ada 83** (the first standardized version).

---

## 📜 **Ada 83: The First Standard**

### **Key Features of Ada 83**

Ada 83 introduced many of the **core features** that define the language today:

- **Strong Typing:** Every variable and expression has a **defined type**, and type mismatches are caught at compile-time.
- **Packages:** Modularization through **separate specification (`.ads`)** and **implementation (`.adb`)** files.
- **Tasks:** Built-in support for **concurrency** via tasks and rendezvous.
- **Exceptions:** Structured **error handling** with `exception` blocks.
- **Generics:** **Parameterized types and subprograms** for reusable code.
- **Separate Compilation:** Modules can be **compiled independently** and linked later.

### **Early Adoption**

- The DoD **required** Ada for all new mission-critical systems, leading to its adoption in:
  - **Avionics:** Boeing 777, Airbus A340, and other aircraft systems.
  - **Defense:** Radar systems, missile guidance, and command-and-control systems.
  - **Space:** Satellite and space shuttle software.

### **Challenges**

- **Compiler Maturity:** Early Ada compilers were **slow and buggy**, leading to resistance from developers.
- **Training:** Engineers needed to **learn a new language**, which was a significant investment.
- **Tooling:** Limited IDE and debugging support in the early years.

---

## 🔄 **Ada 95: The First Revision (1995)**

### **Motivation for Revision**

By the **early 1990s**, the limitations of Ada 83 became apparent:

- **Lack of OOP:** Object-Oriented Programming (OOP) was gaining popularity, but Ada 83 lacked native support.
- **Verbosity:** Some constructs were **too verbose** for practical use.
- **Library Support:** The standard library was **limited** compared to modern languages.
- **Interoperability:** Difficulties in **integrating with C and other languages**.

### **Key Improvements in Ada 95**

Ada 95 (standardized as **ISO-8652:1995**) introduced major enhancements:


| **Feature**                  | **Description**                                                              |
| ---------------------------- | ---------------------------------------------------------------------------- |
| **Hierarchical Libraries**   | **Child packages** allowed for better modularization (e.g., `Parent.Child`). |
| **Object-Oriented Features** | **Tagged types** and **class-wide operations** enabled OOP patterns.         |
| **Access Types**             | More flexible **pointer-like types** with better memory management.          |
| **Protected Objects**        | **Thread-safe data structures** for concurrent programming.                  |
| **Requeue Statements**       | Allowed **requeueing** of entries in tasks for better synchronization.       |
| **Extended Generics**        | **Formal packages** and **formal subprograms** for more flexible generics.   |
| **Pragmas**                  | **Compiler directives** for optimization and control.                        |
| **Standard Library**         | Expanded **containers, strings, and I/O** support.                           |


### **Impact of Ada 95**

- **Modernization:** Ada 95 made the language **more competitive** with C++ and Java.
- **Industry Adoption:** Used in **commercial aviation** (e.g., Airbus A380) and **automotive systems**.
- **Tooling:** Better compiler support (e.g., **GNAT** from AdaCore).

---

## 🆕 **Ada 2005: The Big Update (2007)**

### **Motivation for Revision**

By the **2000s**, Ada needed to evolve to stay relevant:

- **Modern Syntax:** Some constructs were **outdated** compared to newer languages.
- **Standard Library:** Needed **containers, iterators, and better I/O**.
- **Interoperability:** Better support for **C, C++, and Java** integration.
- **Real-Time Systems:** Enhanced support for **real-time and embedded systems**.

### **Key Improvements in Ada 2005**

Ada 2005 (standardized as **ISO/IEC 8652:2007**) was a **major revision** with groundbreaking features:


| **Feature**                | **Description**                                                                                     |
| -------------------------- | --------------------------------------------------------------------------------------------------- |
| **Interfaces**             | **Multiple inheritance** for types via interfaces (similar to Java).                                |
| **Anonymous Access Types** | **Simplified syntax** for access types (e.g., `access Integer` without explicit type declarations). |
| **Extended Aggregates**    | **More flexible initialization** of arrays and records.                                             |
| **`use type` Clause**      | **Selective visibility** for types (e.g., `use type Integer`).                                      |
| **`use all` Clause**       | **Import all operations** for a type (e.g., `use all type Integer`).                                |
| **Containers**             | **Standard library containers** (e.g., `Vectors`, `Lists`, `Maps`).                                 |
| **Iterators**              | **Loop over containers** with `for Item of Container`.                                              |
| **Real-Time Features**     | **Enhanced support** for real-time systems (e.g., `Ravenscar Profile`).                             |
| **Standard Library**       | **Expanded I/O, strings, and numeric packages**.                                                    |


### **Impact of Ada 2005**

- **Modernization:** Ada 2005 brought the language **into the 21st century**.
- **Containers:** **Generic containers** (e.g., `Ada.Containers.Vectors`) made Ada more practical for modern applications.
- **Real-Time Systems:** The **Ravenscar Profile** (a subset of Ada 2005) became the **standard for real-time systems** in aviation and defense.

---

## 🔧 **Ada 2012: Refining the Language (2012)**

### **Motivation for Revision**

Ada 2005 was a **huge success**, but some features needed refinement:

- **Contracts:** **Preconditions and postconditions** were added to improve reliability.
- **Expression Functions** | **Single-expression functions** for simpler syntax.
- **Extended Aggregates** | **Even more flexible initialization** (e.g., `others =>` in aggregates).
- **Parallelism:** Better support for **multicore processing**.

### **Key Improvements in Ada 2012**

Ada 2012 (standardized as **ISO/IEC 8652:2012**) focused on **refinement and usability**:


| **Feature**              | **Description**                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------- |
| **Contracts**            | **Preconditions, postconditions, and invariants** for functions and types.                        |
| **Expression Functions** | **Single-expression functions** (e.g., `function Square(X: Integer) return Integer is (X * X);`). |
| **Extended Aggregates**  | **`others =>` in aggregates** for default values.                                                 |
| **Parallelism**          | **`parallel` loops** for multicore processing.                                                    |
| **Tasking Improvements** | **Better support for multicore systems**.                                                         |
| **Standard Library**     | **More containers and utilities** (e.g., `Ada.Containers.Multiway_Trees`).                        |


### **Impact of Ada 2012**

- **Reliability:** **Contracts** made Ada even more **suitable for high-assurance systems**.
- **Modern Syntax:** **Expression functions** and **extended aggregates** reduced boilerplate.
- **Parallelism:** Ada became **better suited for multicore systems**.

---

## 🚀 **Ada 2022: The Latest Standard (2023)**

### **Motivation for Revision**

Ada 2022 (standardized as **ISO/IEC 8652:2023**) is the **latest version** of the language, focusing on:

- **Modernization:** Aligning with **modern programming practices**.
- **Simplification:** Reducing **verbosity** and improving **readability**.
- **Performance:** Better support for **high-performance computing**.
- **Interoperability:** Improved **C and C++ interoperability**.

### **Key Improvements in Ada 2022**


| **Feature**                | **Description**                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------- |
| **User-Defined Literals**  | **Custom literals** for types (e.g., `type Color is (Red, Green, Blue); C: Color := Red;`). |
| **Parallel Loops**         | **`parallel` keyword** for parallel execution of loops.                                     |
| **Improved Aggregates**    | **More flexible aggregate syntax** (e.g., `Delta_Aggregates`).                              |
| **C Interoperability**     | **Better support for C compatibility** (e.g., `Import` and `Export` pragmas).               |
| **Standard Library**       | **New packages for JSON, containers, and concurrency**.                                     |
| **Syntax Simplifications** | **Reduced boilerplate** (e.g., `if` and `case` expressions).                                |


### **Impact of Ada 2022**

- **Modernization:** Ada 2022 keeps the language **relevant for modern applications**.
- **Performance:** **Parallel loops** and **better C interoperability** make Ada more versatile.
- **Usability:** **Simplified syntax** reduces boilerplate and improves readability.

---

## 📅 **Timeline of Ada’s Evolution**


| **Year** | **Event**                                                  |
| -------- | ---------------------------------------------------------- |
| 1975     | Steelman requirements published by the U.S. DoD.           |
| 1977     | DoD announces competition to design a new language.        |
| 1979     | Red team (led by Jean Ichbiah) wins the competition.       |
| 1980     | DoD mandates Ada for all new defense software projects.    |
| 1983     | **Ada 83** standardized as ANSI/MIL-STD-1815A.             |
| 1987     | First **Ada Compiler Validation Capability (ACVC)** tests. |
| 1995     | **Ada 95** standardized as ISO-8652:1995.                  |
| 1998     | **GNAT** (GNU Ada Translator) released as part of GCC.     |
| 2007     | **Ada 2005** standardized as ISO/IEC 8652:2007.            |
| 2012     | **Ada 2012** standardized as ISO/IEC 8652:2012.            |
| 2023     | **Ada 2022** standardized as ISO/IEC 8652:2023.            |


---

## 🌍 **Adoption and Impact**

### **Industries Using Ada**

Ada’s **reliability and safety** have made it the language of choice for **mission-critical systems**:


| **Industry**       | **Examples**                                                                             |
| ------------------ | ---------------------------------------------------------------------------------------- |
| **Aviation**       | Airbus A380, Boeing 777, Eurofighter Typhoon, F-35 Lightning II, Space Shuttle software. |
| **Defense**        | U.S. Department of Defense systems, radar, missile guidance, and command-and-control.    |
| **Space**          | European Space Agency (ESA) missions, NASA projects, satellite systems.                  |
| **Healthcare**     | Medical devices (e.g., radiation therapy machines).                                      |
| **Transportation** | Railway signaling systems, automotive control systems.                                   |
| **Finance**        | High-frequency trading systems, banking software.                                        |


### **Notable Projects**

- **Airbus A380:** The world’s largest passenger airliner uses Ada for its **avionics software**.
- **Boeing 777:** Ada is used in the **flight management system** and other critical components.
- **Eurofighter Typhoon:** Ada powers the **mission systems** of this multirole fighter jet.
- **F-35 Lightning II:** Ada is used in the **avionics and mission systems** of this stealth fighter.
- **Ariane 5 Rocket:** Ada controls the **launch and flight software** of Europe’s heavy-lift rocket.
- **International Space Station:** Ada is used in **life-support and control systems**.
- **Therac-25:** A **radiation therapy machine** (though its software failures highlighted the need for better testing).

---

## 🧠 **Key People in Ada’s History**


| **Person**                      | **Role**                            | **Contribution**                                                                         |
| ------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------- |
| **Jean Ichbiah**                | Principal designer of Ada           | Led the Red team to victory in the DoD competition. Designed the core language features. |
| **Colonel William A. Whitaker** | Author of the Steelman requirements | Defined the requirements that shaped Ada’s design goals.                                 |
| **Edsger Dijkstra**             | Influential computer scientist      | Advocated for structured programming and reliability, influencing Ada’s design.          |
| **Tony Hoare**                  | Computer scientist                  | Contributed to Ada’s **tasking model** and concurrency features.                         |
| **Robert Dewar**                | Ada compiler developer              | Created **GNAT**, the GNU Ada Translator, and founded AdaCore.                           |
| **Tucker Taft**                 | Ada language designer               | Key contributor to **Ada 95, Ada 2005, and Ada 2012**.                                   |


---

## 💡 **Ada’s Influence on Other Languages**

Ada’s innovative features have **inspired many modern languages**:


| **Ada Feature**                     | **Influenced Languages**                          | **Example**                                           |
| ----------------------------------- | ------------------------------------------------- | ----------------------------------------------------- |
| **Strong Typing**                   | Rust, Java, C#                                    | Type safety and compile-time checks.                  |
| **Contracts (Pre/Post Conditions)** | Rust, Java (via libraries), C#                    | Ensures functions behave as expected.                 |
| **Tasking Model**                   | Go, Rust (async/await)                            | Concurrent programming with built-in synchronization. |
| **Protected Objects**               | Java (`synchronized` blocks), C# (`lock`)         | Thread-safe shared data.                              |
| **Generics**                        | C++ (templates), Rust (generics), Java (generics) | Reusable, type-safe code.                             |
| **Packages/Modules**                | Java (packages), C# (namespaces), Rust (modules)  | Modular code organization.                            |
| **Exception Handling**              | Java, C++, C#                                     | Structured error handling.                            |
| **Separate Compilation**            | C++, Java, Rust                                   | Compile modules independently.                        |


---

## 📚 **Ada Standards and Documents**


| **Standard** | **Year** | **Description**                                                                               | **Document**                                                                                        |
| ------------ | -------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Ada 83**   | 1983     | First standardized version of Ada.                                                            | [ANSI/MIL-STD-1815A](https://www.adaic.org/resources/add_content/standards/83lrm/html/lrm-toc.html) |
| **Ada 95**   | 1995     | First major revision, adding OOP and hierarchical libraries.                                  | [ISO-8652:1995](https://www.adaic.org/resources/add_content/standards/95lrm/html/RM-TOC.html)       |
| **Ada 2005** | 2007     | Added containers, iterators, and protected objects.                                           | [ISO/IEC 8652:2007](https://www.adaic.org/resources/add_content/standards/05rm/html/RM-TOC.html)    |
| **Ada 2012** | 2012     | Added contracts, expression functions, and parallelism.                                       | [ISO/IEC 8652:2012](https://www.adaic.org/resources/add_content/standards/12rm/html/RM-TOC.html)    |
| **Ada 2022** | 2023     | Latest standard, with user-defined literals, parallel loops, and improved C interoperability. | [ISO/IEC 8652:2023](https://www.adaic.org/resources/add_content/standards/22rm/html/RM-TOC.html)    |


---

## 🎓 **Ada in Education**

Ada has been used in **academia** to teach:

- **Software Engineering:** Emphasizes **correctness, reliability, and maintainability**.
- **Real-Time Systems:** Used in courses on **embedded systems and concurrency**.
- **Formal Methods:** Ada’s **strong typing and contracts** make it ideal for teaching formal verification.

### **Notable Universities**

- **Massachusetts Institute of Technology (MIT):** Used Ada in **real-time systems courses**.
- **Stanford University:** Taught Ada for **safety-critical software development**.
- **University of York (UK):** Research in **Ada and formal methods**.
- **Polytechnic University of Madrid:** Ada used in **aerospace engineering programs**.

---

## 🔮 **The Future of Ada**

Ada continues to evolve to meet modern challenges:

### **Current Trends**

- **Open Source:** The **Alire** package manager and **GNAT** compiler are **open-source**, fostering community growth.
- **Modern Tooling:** Integration with **VS Code, GitHub Actions, and CI/CD pipelines**.
- **Web and Cloud:** Ada is being used in **web backends** (e.g., [AWA](https://github.com/Componolit/AWA)) and **cloud services**.
- **Embedded Systems:** Ada is gaining traction in **IoT and embedded Linux** applications.
- **Formal Verification:** Tools like **SPARK Ada** enable **mathematical proof of correctness**.

### **Challenges**

- **Community Size:** Ada’s community is **smaller** than languages like Python, Java, or C++.
- **Learning Curve:** Ada’s **strict syntax** can be daunting for beginners.
- **Perception:** Ada is often seen as a **"legacy" language**, despite its modern features.

### **Opportunities**

- **Safety-Critical Systems:** Ada’s **reliability** makes it ideal for **autonomous vehicles, drones, and AI safety**.
- **Education:** Ada’s **clarity and structure** make it a great language for teaching **software engineering principles**.
- **Open Source Growth:** Projects like **Alire, GNAT, and SPARK** are driving **community engagement**.
- **Industry 4.0:** Ada’s **determinism and real-time support** are valuable for **Industrial IoT and smart manufacturing**.

---

## 📖 **Further Reading**

- [**Ada Information Clearinghouse**](https://www.adaic.org/) – Official resources, standards, and news.
- [**AdaCore**](https://www.adacore.com/) – Developers of the GNAT compiler and GPS IDE.
- [**Wikipedia: Ada (Programming Language)**](https://en.wikipedia.org/wiki/Ada_(programming_language)) – Comprehensive history and overview.
- [**History of Ada**](https://www.adaic.org/history/) – Detailed timeline and key events.
- [**Jean Ichbiah’s Obituary**](https://www.adaic.org/adaic/ichbiah.html) – Honoring the father of Ada.
- [**SPARK Ada**](https://www.spark-ada.com/) – Formal verification for Ada.

---

## 🤝 **Contributing**

Found a mistake or have additional historical insights? [Edit this page](https://github.com/RobertBoettcherSF/ada-language-guide/wiki/_edit) or open a [Pull Request](https://github.com/RobertBoettcherSF/ada-language-guide/pulls) to share your knowledge!