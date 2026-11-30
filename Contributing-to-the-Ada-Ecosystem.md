# Contributing to the Ada Ecosystem

The **Ada ecosystem** thrives on **community contributions**, whether through **code, documentation, testing, advocacy, or education**. Ada’s strength in **safety-critical, embedded, and high-assurance systems** makes it a valuable language for industries like **aviation, defense, and space exploration**. By contributing, you help **grow the language, improve its tools, and expand its adoption**.

This guide outlines **how you can contribute** to the Ada ecosystem, regardless of your experience level.

---

## **1. Why Contribute to Ada?**

Contributing to Ada offers **unique benefits**:

- **Impact**: Ada is used in **mission-critical systems** (e.g., avionics, medical devices, defense). Your contributions can have a **real-world impact** on safety and reliability.
- **Learning**: Deepen your understanding of **Ada, software engineering, and formal methods** (e.g., SPARK).
- **Career Growth**: Gain experience in **high-assurance, embedded, and real-time systems**, which are in demand in industries like **aerospace and defense**.
- **Community**: Join a **welcoming, passionate community** of developers, researchers, and engineers.
- **Open Source**: Many Ada tools and libraries are **open-source**, giving you the opportunity to work on **meaningful projects**.

---

## **2. Ways to Contribute**

There are **many ways** to contribute to the Ada ecosystem, depending on your **skills, interests, and available time**. Below is a breakdown of the most common contributions:


| **Type of Contribution**   | **Description**                                                    | **Examples**                         | **Skills Required**                       |
| -------------------------- | ------------------------------------------------------------------ | ------------------------------------ | ----------------------------------------- |
| **Code Contributions**     | Write or improve **Ada libraries, tools, or compilers**.           | GNAT, Alire, AWA, SPARK.             | Ada programming, Git, testing.            |
| **Bug Reporting**          | Report **bugs, issues, or inconsistencies** in Ada tools.          | GitHub issues, bug trackers.         | Ability to reproduce and describe issues. |
| **Documentation**          | Improve or write **documentation, tutorials, or guides**.          | Wiki pages, READMEs, manuals.        | Technical writing, Ada knowledge.         |
| **Testing**                | Write **unit tests, integration tests, or benchmarks**.            | AUnit, GNATtest.                     | Ada programming, testing frameworks.      |
| **Community Support**      | Help others by **answering questions** or moderating discussions.  | Stack Overflow, Reddit, forums.      | Ada knowledge, communication skills.      |
| **Teaching and Mentoring** | Create **tutorials, courses, or mentorship programs**.             | YouTube, blogs, workshops.           | Teaching, Ada expertise.                  |
| **Advocacy**               | Promote Ada through **talks, articles, or social media**.          | Conferences, blogs, podcasts.        | Communication, passion for Ada.           |
| **Translation**            | Translate **Ada documentation or resources** into other languages. | Wiki pages, books.                   | Multilingual, technical writing.          |
| **Tooling**                | Develop **new tools** (e.g., linters, IDE plugins, debuggers).     | VSCode extensions, GNAT plugins.     | Ada, tool development.                    |
| **Research**               | Contribute to **academic research** or formal methods.             | SPARK, Ravenscar, real-time systems. | Research, formal verification.            |


---

## **3. Getting Started with Open Source Contributions**

### **A. Prerequisites**

Before contributing, ensure you have:

1. **A GitHub account** (or GitLab/Bitbucket, depending on the project).
2. **Git** installed on your system.
3. **Ada development environment** (e.g., [GNAT](Setting-Up-Ada-with-GNAT), [Alire](Using-Alire:-Ada%E2%80%99s-Package-Manager)).
4. **Basic knowledge of Ada** (see [Ada Learning Resources](Ada-Learning-Resources) for learning materials).

---

### **B. Finding Projects to Contribute To**

Here are some **popular Ada projects** that welcome contributions:


| **Project**                                                        | **Description**                                  | **GitHub Repository**                                                     | **Good First Issues**                                                        | **Contact**                                                                            |
| ------------------------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [**GNAT**](https://github.com/AdaCore/gcc)                         | The **GNU Ada compiler**.                        | [AdaCore/gcc](https://github.com/AdaCore/gcc)                             | [GNAT Issues](https://github.com/AdaCore/gcc/issues)                         | [AdaCore Forums](https://forums.adacore.com/)                                          |
| [**Alire**](https://github.com/alire-project/alire)                | **Ada package manager**.                         | [alire-project/alire](https://github.com/alire-project/alire)             | [Alire Issues](https://github.com/alire-project/alire/issues)                | [Alire Discussions](https://github.com/alire-project/alire/discussions)                |
| [**AWA**](https://github.com/Componolit/AWA)                       | **Web framework** for Ada.                       | [Componolit/AWA](https://github.com/Componolit/AWA)                       | [AWA Issues](https://github.com/Componolit/AWA/issues)                       | [AWA Discussions](https://github.com/Componolit/AWA/discussions)                       |
| [**SPARK**](https://github.com/AdaCore/spark)                      | **Formal verification tool** for Ada.            | [AdaCore/spark](https://github.com/AdaCore/spark)                         | [SPARK Issues](https://github.com/AdaCore/spark/issues)                      | [SPARK Forums](https://forums.adacore.com/c/spark)                                     |
| [**Ada Web Server (AWS)**](https://github.com/AdaCore/aws)         | **Web server framework** for Ada.                | [AdaCore/aws](https://github.com/AdaCore/aws)                             | [AWS Issues](https://github.com/AdaCore/aws/issues)                          | [AWS Forums](https://forums.adacore.com/c/aws)                                         |
| [**Matreshka**](https://github.com/isp-ras/matreshka)              | **Framework** for web, database, and ORM in Ada. | [isp-ras/matreshka](https://github.com/isp-ras/matreshka)                 | [Matreshka Issues](https://github.com/isp-ras/matreshka/issues)              | [Matreshka Discussions](https://github.com/isp-ras/matreshka/discussions)              |
| [**Ada-SQLite**](https://github.com/Componolit/Ada-SQLite)         | **SQLite bindings** for Ada.                     | [Componolit/Ada-SQLite](https://github.com/Componolit/Ada-SQLite)         | [Ada-SQLite Issues](https://github.com/Componolit/Ada-SQLite/issues)         | [Ada-SQLite Discussions](https://github.com/Componolit/Ada-SQLite/discussions)         |
| [**PostgreSQL-Ada**](https://github.com/Componolit/PostgreSQL-Ada) | **PostgreSQL bindings** for Ada.                 | [Componolit/PostgreSQL-Ada](https://github.com/Componolit/PostgreSQL-Ada) | [PostgreSQL-Ada Issues](https://github.com/Componolit/PostgreSQL-Ada/issues) | [PostgreSQL-Ada Discussions](https://github.com/Componolit/PostgreSQL-Ada/discussions) |
| [**Ada Control**](https://github.com/AdaCore/ada-control)          | **Coding standard enforcement** tool.            | [AdaCore/ada-control](https://github.com/AdaCore/ada-control)             | [Ada Control Issues](https://github.com/AdaCore/ada-control/issues)          | [AdaCore Forums](https://forums.adacore.com/)                                          |
| [**Libadalang**](https://github.com/AdaCore/libadalang)            | **Ada source code analysis** framework.          | [AdaCore/libadalang](https://github.com/AdaCore/libadalang)               | [Libadalang Issues](https://github.com/AdaCore/libadalang/issues)            | [Libadalang Discussions](https://github.com/AdaCore/libadalang/discussions)            |
| [**AUnit**](https://github.com/AdaCore/aunit)                      | **Unit testing framework** for Ada.              | [AdaCore/aunit](https://github.com/AdaCore/aunit)                         | [AUnit Issues](https://github.com/AdaCore/aunit/issues)                      | [AdaCore Forums](https://forums.adacore.com/)                                          |
| [**GNAT Studio**](https://github.com/AdaCore/gnatstudio)           | **IDE for Ada development**.                     | [AdaCore/gnatstudio](https://github.com/AdaCore/gnatstudio)               | [GNAT Studio Issues](https://github.com/AdaCore/gnatstudio/issues)           | [AdaCore Forums](https://forums.adacore.com/)                                          |


---

### **C. Step-by-Step Guide to Contributing Code**

#### **1. Fork the Repository**

- Navigate to the project’s **GitHub repository** (e.g., [Alire](https://github.com/alire-project/alire)).
- Click the **Fork** button to create a **copy of the repository** under your GitHub account.

#### **2. Clone the Repository Locally**

```bash
git clone https://github.com/your_username/alire.git
cd alire
```

#### **3. Set Up the Development Environment**

- Follow the project’s **README** or **CONTRIBUTING.md** file to set up dependencies.
- For Ada projects, this typically involves installing [**GNAT**](Setting-Up-Ada-with-GNAT) and [**Alire**](Using-Alire:-Ada%E2%80%99s-Package-Manager).

#### **4. Create a Branch for Your Contribution**

```bash
git checkout -b my-feature-branch
```

#### **5. Make Your Changes**

- Implement your **feature, bug fix, or improvement**.
- Follow the project’s **coding standards** (e.g., naming conventions, formatting).
- Write **tests** to ensure your changes work correctly.

#### **6. Test Your Changes**

- Run the project’s **test suite** to ensure nothing is broken.
- For Ada projects, use **AUnit** or **GNATtest** for unit testing.

#### **7. Commit Your Changes**

```bash
git add .
git commit -m "Add feature: my awesome contribution"
```

- Write **clear, descriptive commit messages** that explain the **what** and **why** of your changes.

#### **8. Push Your Changes to GitHub**

```bash
git push origin my-feature-branch
```

#### **9. Open a Pull Request (PR)**

- Navigate to the **original repository** on GitHub.
- Click **Pull Requests** &gt; **New Pull Request**.
- Select your **fork and branch** as the **compare branch**.
- Provide a **clear title and description** for your PR, explaining the changes and their purpose.
- Link to any **relevant issues** (e.g., "Fixes #123").

#### **10. Respond to Feedback**

- Maintainers may request **changes or clarifications**. Be responsive and **update your PR** accordingly.
- Once approved, your changes will be **merged into the main branch**!

---

## **4. Contributing to Specific Projects**

### **A. Contributing to GNAT (GNU Ada Compiler)**

**GNAT** is the **most widely used Ada compiler**, and contributions are welcome for **bug fixes, optimizations, and new features**.

#### **1. Getting Started**

- **Repository**: [AdaCore/gcc](https://github.com/AdaCore/gcc)
- **Documentation**: [GNAT User’s Guide](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn.html)
- **Bug Tracker**: [GNAT Bugzilla](https://gcc.gnu.org/bugzilla/)

#### **2. How to Contribute**

- **Report Bugs**: Use the [GNAT Bugzilla](https://gcc.gnu.org/bugzilla/) to report bugs.
- **Fix Bugs**: Browse the [GNAT issue tracker](https://github.com/AdaCore/gcc/issues) for open issues.
- **Improve Documentation**: Contribute to the [GNAT documentation](https://docs.adacore.com/).
- **Optimize the Compiler**: Work on performance improvements or new optimizations.

#### **3. Example: Fixing a GNAT Bug**

1. **Find an issue** in the [GNAT issue tracker](https://github.com/AdaCore/gcc/issues).
2. **Reproduce the bug** locally.
3. **Identify the root cause** in the compiler code.
4. **Implement a fix** and test it.
5. **Submit a PR** to the GNAT repository.

---

### **B. Contributing to Alire (Ada Package Manager)**

**Alire** is Ada’s **package manager**, and contributions help **improve its functionality and usability**.

#### **1. Getting Started**

- **Repository**: [alire-project/alire](https://github.com/alire-project/alire)
- **Documentation**: [Alire Docs](https://alire.ada.dev/docs)
- **Issue Tracker**: [Alire Issues](https://github.com/alire-project/alire/issues)

#### **2. How to Contribute**

- **Report Bugs**: Open issues for **bugs or feature requests**.
- **Fix Bugs**: Work on open issues in the [Alire issue tracker](https://github.com/alire-project/alire/issues).
- **Add New Crates**: Contribute **new Ada libraries** to the Alire index.
- **Improve Documentation**: Help improve the [Alire documentation](https://alire.ada.dev/docs).

#### **3. Example: Adding a New Crate to Alire**

1. **Create a new Ada library** and publish it on GitHub.
2. **Create a `alire.toml` file** for your library.
3. **Submit a PR** to the [Alire index](https://github.com/alire-project/alire-index) to add your library.

---

### **C. Contributing to AWA (Ada Web Application Framework)**

**AWA** is a **modern web framework** for Ada, and contributions help **expand its capabilities**.

#### **1. Getting Started**

- **Repository**: [Componolit/AWA](https://github.com/Componolit/AWA)
- **Documentation**: [AWA Docs](https://github.com/Componolit/AWA)
- **Issue Tracker**: [AWA Issues](https://github.com/Componolit/AWA/issues)

#### **2. How to Contribute**

- **Report Bugs**: Open issues for **bugs or feature requests**.
- **Fix Bugs**: Work on open issues in the [AWA issue tracker](https://github.com/Componolit/AWA/issues).
- **Add New Features**: Implement **new middleware, routing, or JSON support**.
- **Improve Documentation**: Help improve the [AWA documentation](https://github.com/Componolit/AWA).

#### **3. Example: Adding a New Middleware to AWA**

1. **Identify a missing feature** (e.g., logging middleware).
2. **Implement the middleware** in Ada.
3. **Write tests** to ensure it works correctly.
4. **Submit a PR** to the AWA repository.

---

### **D. Contributing to SPARK (Formal Verification Tool)**

**SPARK** is a **formally verifiable subset of Ada**, and contributions help **improve its correctness and usability**.

#### **1. Getting Started**

- **Repository**: [AdaCore/spark](https://github.com/AdaCore/spark)
- **Documentation**: [SPARK User’s Guide](https://docs.adacore.com/spark2014-docs/html/lrm/SPARK_Users_Guide.html)
- **Issue Tracker**: [SPARK Issues](https://github.com/AdaCore/spark/issues)

#### **2. How to Contribute**

- **Report Bugs**: Open issues for **bugs or feature requests**.
- **Fix Bugs**: Work on open issues in the [SPARK issue tracker](https://github.com/AdaCore/spark/issues).
- **Improve Proof Techniques**: Help **enhance SPARK’s formal verification capabilities**.
- **Write Examples**: Contribute **examples or tutorials** for SPARK.

#### **3. Example: Fixing a SPARK Proof Issue**

1. **Find an issue** in the [SPARK issue tracker](https://github.com/AdaCore/spark/issues).
2. **Reproduce the issue** with a minimal example.
3. **Identify the root cause** in the SPARK toolchain.
4. **Implement a fix** and test it.
5. **Submit a PR** to the SPARK repository.

---

## **5. Code Contribution Guidelines**

### **A. Coding Standards**

Most Ada projects follow **similar coding standards**. Here are some general guidelines:

1. **Naming Conventions**:
  - Use **`Lowercase_With_Underscores`** for variable and function names.
  - Use **`PascalCase`** for type names.
  - Use **`ALL_CAPS`** for constants.
2. **Indentation and Formatting**:
  - Use **3 spaces** for indentation (common in Ada).
  - Align **`:`** in declarations for readability.
  - Limit lines to **80 characters** where possible.
3. **Comments**:
  - Use **`--`** for single-line comments.
  - Use **`--`**   (double dash + space) for comments that align with code.
  - Avoid **redundant comments** (e.g., don’t comment what the code obviously does).
4. **Error Handling**:
  - Use **exceptions** for error handling (e.g., `raise Constraint_Error`).
  - Provide **meaningful error messages**.
5. **Modularity**:
  - Use **packages** to organize code logically.
  - Keep **specs (`*.ads`)** and **bodies (`*.adb`)** separate.

---

### **B. Testing**

Testing is **critical** for ensuring the reliability of Ada code. Follow these best practices:

1. **Write Unit Tests**: Use [**AUnit**](https://github.com/AdaCore/aunit) or [**GNATtest**](https://docs.adacore.com/gnat_ugn-docs/html/gnat_ugn/gnat_ugn/gnattest.html).
2. **Test Edge Cases**: Ensure your code handles **boundary conditions, invalid inputs, and errors**.
3. **Automate Testing**: Use **CI/CD pipelines** (e.g., GitHub Actions) to run tests automatically.
4. **Example: Writing an AUnit Test**
  ```ada
  -- simple_tests.ads
  with AUnit;            use AUnit;
  with AUnit.Test_Cases; use AUnit.Test_Cases;

  package Simple_Tests is
     type Simple_Test is new Test_Case with null record;
     overriding procedure Register_Tests (Test : in out Simple_Test);
     overriding function Name (Test : Simple_Test) return Message_String;
  end Simple_Tests;

  -- simple_tests.adb
  with AUnit.Assertions; use AUnit.Assertions;

  package body Simple_Tests is
     procedure Test_Procedure (Test : in out Test_Case'Class) is
        pragma Unreferenced (Test);
     begin
        -- Test logic here
        Assert (1 + 1 = 2, "1 + 1 should equal 2");
     end Test_Procedure;

     overriding procedure Register_Tests (Test : in out Simple_Test) is
        use AUnit.Test_Cases.Registration;
     begin
        Register_Routine (Test, Test_Procedure'Access, "Test description");
     end Register_Tests;

     overriding function Name (Test : Simple_Test) return Message_String is
       (Format ("Simple_Test"));
  end Simple_Tests;

  -- test_example.adb
  with AUnit.Reporter.Text;
  with AUnit.Run;
  with AUnit.Test_Suites; use AUnit.Test_Suites;
  with Simple_Tests;

  procedure Test_Example is
     function Suite return Access_Test_Suite is
        S : constant Access_Test_Suite := new Test_Suite;
     begin
        S.Add_Test (new Simple_Tests.Simple_Test);
        return S;
     end Suite;

     procedure Run is new AUnit.Run.Test_Runner (Suite);
     Reporter : AUnit.Reporter.Text.Text_Reporter;
  begin
     Run (Reporter);
  end Test_Example;
  ```

---

### **C. Documentation**

Good documentation is **essential** for open-source projects. Follow these guidelines:

1. **Write Clear READMEs**: Explain the **purpose, installation, and usage** of your project.
2. **Document APIs**: Use **comments in the code** to explain public interfaces.
3. **Provide Examples**: Include **code examples** to demonstrate how to use your library.
4. **Update Documentation**: Keep documentation **up-to-date** with code changes.

---

### **D. Commit Messages**

Write **clear, descriptive commit messages** that explain:

- **What** was changed.
- **Why** the change was made.
- **How** the change addresses an issue or improves the project.

**Example of a Good Commit Message:**

```
Fix: Incorrect handling of null pointers in JSON parser

The JSON parser was not properly handling null pointers, which could
lead to a Constraint_Error. This fix adds a check for null pointers
before accessing the data.

Fixes #123
```

**Example of a Bad Commit Message:**

```
Fixed bug
```

---

## **6. Reporting Bugs**

### **A. How to Report a Bug**

1. **Reproduce the Bug**: Ensure the bug is **reproducible** with a **minimal example**.
2. **Check for Existing Issues**: Search the project’s **issue tracker** to avoid duplicates.
3. **Provide Details**: Include the following in your bug report:
  - **Steps to reproduce** the bug.
  - **Expected behavior** vs. **actual behavior**.
  - **Environment** (e.g., OS, compiler version, library version).
  - **Error messages** or **stack traces** (if applicable).
  - **Code snippets** or **example projects** that demonstrate the bug.

---

### **B. Example Bug Report**

**Title:** `Constraint_Error when parsing empty JSON array`

**Description:**  
When parsing an empty JSON array using `JSON_Ada.Parse`, a `Constraint_Error` is raised. This should not happen, as empty arrays are valid JSON.

**Steps to Reproduce:**

1. Create a JSON string: `"[]"`.
2. Call `JSON_Ada.Parse` on the string.
3. Observe the `Constraint_Error`.

**Expected Behavior:**  
The parser should return a valid `JSON_Value` representing an empty array.

**Actual Behavior:**  
A `Constraint_Error` is raised.

**Environment:**

- OS: Ubuntu 22.04
- GNAT: 12.2
- JSON-Ada: 2.0.0

**Code Snippet:**

```ada
with JSON_Ada; use JSON_Ada;

procedure Test_Empty_Array is
   JSON : JSON_Value;
begin
   JSON := Parse ("[]"); -- Raises Constraint_Error
end Test_Empty_Array;
```

---

## **7. Improving Documentation**

### **A. Writing Documentation**

1. **Start with the Basics**: Explain the **purpose and usage** of the project.
2. **Include Examples**: Provide **code examples** to illustrate how to use the library.
3. **Document APIs**: Use **comments in the code** to explain public interfaces.
4. **Use Markdown**: Most projects use **Markdown** for documentation (e.g., README.md).

---

### **B. Translating Documentation**

If you are **multilingual**, consider translating Ada documentation into other languages. This helps **expand Ada’s global reach**.

---

### **C. Reviewing Documentation**

- **Proofread** existing documentation for **clarity and accuracy**.
- **Suggest improvements** via pull requests or issues.
- **Update outdated** documentation to reflect recent changes.

---

## **8. Community Contributions**

### **A. Answering Questions**

Help others by answering questions on:

- [**Stack Overflow**](https://stackoverflow.com/questions/tagged/ada)
- [**comp.lang.ada**](https://groups.google.com/g/comp.lang.ada)
- [**AdaCore Forums**](https://forums.adacore.com/)
- [**Reddit (r/ada)**](https://www.reddit.com/r/ada/)

**Tips for Answering Questions:**

- Be **clear and concise**.
- Provide **code examples** where possible.
- Link to **relevant documentation** or resources.
- Be **patient and respectful**.

---

### **B. Writing Blog Posts or Articles**

Share your **knowledge and experiences** with Ada by writing:

- **Tutorials** (e.g., "Getting Started with Ada and SQLite").
- **Case Studies** (e.g., "Using Ada in a Real-World Embedded Project").
- **Opinion Pieces** (e.g., "Why Ada is the Best Language for Safety-Critical Systems").

**Platforms for Publishing:**

- [**Dev.to**](https://dev.to/)
- [**Medium**](https://medium.com/)
- [**Personal Blog**](https://github.com/your_username/your_username.github.io) (GitHub Pages)
- [**AdaCore Blog**](https://blog.adacore.com/) (Guest posts may be accepted)

---

### **C. Organizing or Participating in Events**

- **Attend Conferences**: Participate in **Ada-related conferences** (e.g., [Ada Europe](https://www.ada-europe.org/conferences.html)).
- **Host Meetups**: Organize **local or virtual Ada meetups**.
- **Give Talks**: Present on Ada at **conferences, meetups, or webinars**.
- **Participate in Hackathons**: Join or organize **Ada-focused hackathons**.

---

## **9. Teaching Ada**

### **A. Creating Tutorials**

- **Write step-by-step guides** for beginners (e.g., "Setting Up Ada with GNAT").
- **Record video tutorials** (e.g., YouTube, [AdaCore University](https://university.adacore.com/)).
- **Create interactive tutorials** (e.g., using [Learn Ada](https://learn.adacore.com/)).

---

### **B. Mentoring**

- **Mentor beginners** on platforms like [Exercism](https://exercism.org/tracks/ada).
- **Offer guidance** to students or new contributors in the Ada community.
- **Provide code reviews** for open-source Ada projects.

---

### **C. Giving Talks or Workshops**

- **Introduce Ada** to local **programming groups or universities**.
- **Host workshops** on specific Ada topics (e.g., "Concurrency in Ada").
- **Present at conferences** (e.g., Ada Europe, FOSDEM).

---

## **10. Advocacy**

### **A. Promoting Ada**

- **Share Ada success stories** on social media or blogs.
- **Highlight Ada’s strengths** (e.g., safety, reliability, concurrency) in discussions.
- **Encourage adoption** in industries where Ada excels (e.g., aviation, defense, embedded systems).

---

### **B. Case Studies and Success Stories**

- **Document real-world uses** of Ada (e.g., "How Ada is Used in the F-35").
- **Share testimonials** from companies or developers using Ada.
- **Write articles** about Ada’s role in **mission-critical systems**.

---

### **C. Social Media**

- **Follow and share** Ada-related content on **Twitter, LinkedIn, or Reddit**.
- **Use hashtags** like **#AdaLanguage**, **#AdaProgramming**, or **#MadeWithAda**.
- **Engage with the community** by liking, commenting, and sharing posts.

---

## **11. Best Practices for Contributing**

1. **Start Small**: Begin with **small contributions** (e.g., fixing typos, improving documentation) before tackling larger tasks.
2. **Be Responsive**: Respond to **feedback and questions** from maintainers and other contributors.
3. **Follow Project Guidelines**: Adhere to the **coding standards, testing, and documentation** guidelines of the project.
4. **Test Thoroughly**: Ensure your changes **do not break existing functionality**.
5. **Communicate Clearly**: Use **clear, descriptive language** in issues, PRs, and discussions.
6. **Respect Others**: Be **respectful and inclusive** in all interactions.
7. **Give Credit**: Acknowledge the **work of others** and give credit where it’s due.
8. **Stay Updated**: Keep up with **project updates and discussions**.

---

## **12. Resources for Contributors**


| **Resource**                                                                               | **Description**                                          | **Link**                                                                           |
| ------------------------------------------------------------------------------------------ | -------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [**AdaCore Contributing Guide**](https://docs.adacore.com/)                                | General guidelines for contributing to Adacore projects. | [Adacore Docs](https://docs.adacore.com/)                                          |
| [**GitHub Guides**](https://guides.github.com/)                                            | Guides for using GitHub effectively.                     | [GitHub Guides](https://guides.github.com/)                                        |
| [**Open Source Guide**](https://opensource.guide/)                                         | Best practices for open-source contributions.            | [Open Source Guide](https://opensource.guide/)                                     |
| [**Ada Style Guide**](https://www.adacore.com/uploads/tech-papers/Ada-Style-Guide.pdf)     | Coding standards for Ada.                                | [Ada Style Guide](https://www.adacore.com/uploads/tech-papers/Ada-Style-Guide.pdf) |
| [**Ada Wiki**](https://en.wikibooks.org/wiki/Ada_Programming)                              | Community-driven wiki for Ada.                           | [Ada Wiki](https://en.wikibooks.org/wiki/Ada_Programming)                          |
| [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide) | Contribute to this guide!                                | [Ada Language Guide](https://github.com/RobertBoettcherSF/ada-language-guide)        |


---

## **13. Recognition and Rewards**

Contributing to the Ada ecosystem can lead to **recognition and rewards**, such as:

- **Acknowledgments** in project documentation or release notes.
- **Invitations** to speak at conferences or events.
- **Job opportunities** in industries that use Ada (e.g., aviation, defense).
- **Networking** with other Ada developers and experts.
- **Personal satisfaction** from helping grow a language you care about.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue! If you’re new to contributing, start small—every bit of help counts!