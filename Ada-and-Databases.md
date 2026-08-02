# Ada and Databases

Ada provides **robust, type-safe, and efficient** ways to interact with databases, making it a strong choice for **enterprise applications, embedded systems, and safety-critical software**. This guide explores the **libraries, frameworks, and best practices** for working with databases in Ada, including **SQLite, PostgreSQL, MySQL, and ORM solutions**.

---

## **1. Overview of Database Options for Ada**

Ada supports a variety of **database systems** through specialized libraries and bindings. Below is a comparison of the most popular options:


| **Database**             | **Ada Library/Binding**                                         | **License** | **GitHub Repository**                                                     | **Key Features**                           |
| ------------------------ | --------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------- | ------------------------------------------ |
| **SQLite**               | [Ada-SQLite](https://github.com/Componolit/Ada-SQLite)          | MIT         | [Componolit/Ada-SQLite](https://github.com/Componolit/Ada-SQLite)         | Embedded, lightweight, zero-configuration. |
| **PostgreSQL**           | [PostgreSQL-Ada](https://github.com/Componolit/PostgreSQL-Ada)  | MIT         | [Componolit/PostgreSQL-Ada](https://github.com/Componolit/PostgreSQL-Ada) | Full PostgreSQL support, async queries.    |
| **PostgreSQL**           | [libpq Ada Binding](https://github.com/AdaCore/ada-libpq)       | GPL         | [Adacore/ada-libpq](https://github.com/AdaCore/ada-libpq)                 | Low-level PostgreSQL C API bindings.       |
| **MySQL**                | [MySQL-Ada](https://github.com/BlakeMcBride/MySQL-Ada)          | MIT         | [BlakeMcBride/MySQL-Ada](https://github.com/BlakeMcBride/MySQL-Ada)       | Simple MySQL binding.                      |
| **Oracle**               | [Ada Oracle Binding](https://github.com/SimonWright/oracle-ada) | GPL         | [SimonWright/oracle-ada](https://github.com/SimonWright/oracle-ada)       | Oracle Database bindings.                  |
| **ODBC**                 | [Ada ODBC Binding](https://github.com/SimonWright/odbc-ada)     | GPL         | [SimonWright/odbc-ada](https://github.com/SimonWright/odbc-ada)           | Generic ODBC support.                      |
| **SQLite (Alternative)** | [SQLite-Ada](https://github.com/lukes1412/sqlite-ada)           | MIT         | [lukes1412/sqlite-ada](https://github.com/lukes1412/sqlite-ada)           | Alternative SQLite binding.                |
| **ORM**                  | [Matreshka](https://github.com/isp-ras/matreshka)               | GPL         | [isp-ras/matreshka](https://github.com/isp-ras/matreshka)                 | ORM, web framework, and database support.  |


---

## **2. SQLite with Ada**

**SQLite** is a **lightweight, embedded, serverless** SQL database engine. It is ideal for **embedded systems, local storage, and small-to-medium applications**. The [**Ada-SQLite**](https://github.com/Componolit/Ada-SQLite) library provides a **type-safe, Ada-like interface** to SQLite.

---

### **A. Installing Ada-SQLite**

Use **Alire** to install Ada-SQLite:

```bash
alr with sqlite-ada
```

---

### **B. Basic SQLite Operations**

#### **1. Connecting to a Database**

```ada
with SQLite;

procedure Connect_Database is
   DB : SQLite.Database;
begin
   -- Open or create a database
   DB.Open ("my_database.db");

   -- Close the database when done
   DB.Close;
end Connect_Database;
```

---

#### **2. Executing SQL Queries**

```ada
with SQLite;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_Query is
   DB     : SQLite.Database;
   Query  : SQLite.Query;
   Result : SQLite.Result_Set;
begin
   DB.Open ("my_database.db");

   -- Create a table
   Query := DB.Prepare ("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)");
   Query.Execute;

   -- Insert data
   Query := DB.Prepare ("INSERT INTO users (name, age) VALUES (?, ?)");
   Query.Bind (1, "Alice");
   Query.Bind (2, 30);
   Query.Execute;

   -- Select data
   Query := DB.Prepare ("SELECT * FROM users");
   Result := Query.Execute;

   while Result.Has_Next loop
      Result.Next;
      Put_Line ("ID: " & Integer'Image (Result.Column_Int (0)) & 
               ", Name: " & Result.Column_Text (1) & 
               ", Age: " & Integer'Image (Result.Column_Int (2)));
   end loop;

   DB.Close;
end Execute_Query;
```

---

#### **3. Using Transactions**

```ada
with SQLite;

procedure Use_Transaction is
   DB : SQLite.Database;
begin
   DB.Open ("my_database.db");

   -- Start a transaction
   DB.Execute ("BEGIN TRANSACTION");

   begin
      -- Insert data
      DB.Execute ("INSERT INTO users (name, age) VALUES ('Bob', 25)");
      DB.Execute ("INSERT INTO users (name, age) VALUES ('Charlie', 35)");

      -- Commit the transaction
      DB.Execute ("COMMIT");
   exception
      when others =>
         -- Rollback on error
         DB.Execute ("ROLLBACK");
         raise;
   end;

   DB.Close;
end Use_Transaction;
```

---

#### **4. Prepared Statements with Parameters**

```ada
with SQLite;

procedure Prepared_Statements is
   DB     : SQLite.Database;
   Query  : SQLite.Query;
   User_ID : Integer;
   Name    : String(1..50);
   Age     : Integer;
begin
   DB.Open ("my_database.db");

   -- Insert with parameters
   Query := DB.Prepare ("INSERT INTO users (name, age) VALUES (?, ?)");
   Query.Bind (1, "David");
   Query.Bind (2, 40);
   Query.Execute;

   -- Select with parameters
   Query := DB.Prepare ("SELECT * FROM users WHERE age > ?");
   Query.Bind (1, 30);
   declare
      Result : SQLite.Result_Set := Query.Execute;
   begin
      while Result.Has_Next loop
         Result.Next;
         User_ID := Result.Column_Int (0);
         Name := Result.Column_Text (1);
         Age := Result.Column_Int (2);
         Put_Line ("ID: " & Integer'Image (User_ID) & 
                  ", Name: " & Name & 
                  ", Age: " & Integer'Image (Age));
      end loop;
   end;

   DB.Close;
end Prepared_Statements;
```

---

## **3. PostgreSQL with Ada**

**PostgreSQL** is a **powerful, open-source relational database** with advanced features like **transactions, triggers, and stored procedures**. Ada can interact with PostgreSQL using the [**PostgreSQL-Ada**](https://github.com/Componolit/PostgreSQL-Ada) library or the lower-level [**libpq Ada binding**](https://github.com/AdaCore/ada-libpq).

---

### **A. Installing PostgreSQL-Ada**

Use **Alire** to install PostgreSQL-Ada:

```bash
alr with postgres-ada
```

---

### **B. Connecting to PostgreSQL**

```ada
with PostgreSQL;

procedure Connect_PostgreSQL is
   DB : PostgreSQL.Database;
begin
   -- Connect to the database
   DB.Connect (
      Host     => "localhost",
      Port     => 5432,
      User     => "myuser",
      Password => "mypassword",
      Database => "mydatabase"
   );

   -- Close the connection when done
   DB.Disconnect;
end Connect_PostgreSQL;
```

---

### **C. Executing Queries**

```ada
with PostgreSQL;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_PostgreSQL_Query is
   DB     : PostgreSQL.Database;
   Result : PostgreSQL.Result;
begin
   DB.Connect (Host => "localhost", User => "myuser", Password => "mypassword", Database => "mydatabase");

   -- Create a table
   Result := DB.Query ("CREATE TABLE IF NOT EXISTS users (id SERIAL PRIMARY KEY, name TEXT, age INTEGER)");

   -- Insert data
   Result := DB.Query ("INSERT INTO users (name, age) VALUES ('Alice', 30)");

   -- Select data
   Result := DB.Query ("SELECT * FROM users");
   while Result.Has_Next loop
      Result.Next;
      Put_Line ("ID: " & Integer'Image (Result.Value_Int (0)) & 
               ", Name: " & Result.Value_Text (1) & 
               ", Age: " & Integer'Image (Result.Value_Int (2)));
   end loop;

   DB.Disconnect;
end Execute_PostgreSQL_Query;
```

---

### **D. Using Prepared Statements**

```ada
with PostgreSQL;

procedure Prepared_Statements_PostgreSQL is
   DB     : PostgreSQL.Database;
   Result : PostgreSQL.Result;
   Query  : PostgreSQL.Query;
begin
   DB.Connect (Host => "localhost", User => "myuser", Password => "mypassword", Database => "mydatabase");

   -- Insert with parameters
   Query := DB.Prepare ("INSERT INTO users (name, age) VALUES ($1, $2)");
   Query.Bind (1, "Bob");
   Query.Bind (2, 25);
   Result := Query.Execute;

   -- Select with parameters
   Query := DB.Prepare ("SELECT * FROM users WHERE age > $1");
   Query.Bind (1, 30);
   Result := Query.Execute;
   while Result.Has_Next loop
      Result.Next;
      Put_Line ("ID: " & Integer'Image (Result.Value_Int (0)) & 
               ", Name: " & Result.Value_Text (1));
   end loop;

   DB.Disconnect;
end Prepared_Statements_PostgreSQL;
```

---

## **4. MySQL with Ada**

**MySQL** is a popular **open-source relational database**. Ada can interact with MySQL using the [**MySQL-Ada**](https://github.com/BlakeMcBride/MySQL-Ada) library.

---

### **A. Installing MySQL-Ada**

Clone the repository and build it manually:

```bash
git clone https://github.com/BlakeMcBride/MySQL-Ada.git
cd MySQL-Ada
make
```

---

### **B. Connecting to MySQL**

```ada
with MySQL;

procedure Connect_MySQL is
   DB : MySQL.Database;
begin
   -- Connect to the database
   DB.Connect (
      Host     => "localhost",
      User     => "myuser",
      Password => "mypassword",
      Database => "mydatabase"
   );

   -- Close the connection when done
   DB.Disconnect;
end Connect_MySQL;
```

---

### **C. Executing Queries**

```ada
with MySQL;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_MySQL_Query is
   DB     : MySQL.Database;
   Result : MySQL.Result;
begin
   DB.Connect (Host => "localhost", User => "myuser", Password => "mypassword", Database => "mydatabase");

   -- Create a table
   Result := DB.Query ("CREATE TABLE IF NOT EXISTS users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), age INT)");

   -- Insert data
   Result := DB.Query ("INSERT INTO users (name, age) VALUES ('Alice', 30)");

   -- Select data
   Result := DB.Query ("SELECT * FROM users");
   while Result.Has_Next loop
      Result.Next;
      Put_Line ("ID: " & Integer'Image (Result.Value_Int (0)) & 
               ", Name: " & Result.Value_Text (1) & 
               ", Age: " & Integer'Image (Result.Value_Int (2)));
   end loop;

   DB.Disconnect;
end Execute_MySQL_Query;
```

---

## **5. Oracle with Ada**

**Oracle Database** is a **high-performance, enterprise-grade** relational database. Ada can interact with Oracle using the [**Ada Oracle Binding**](https://github.com/SimonWright/oracle-ada).

---

### **A. Installing Oracle-Ada**

Clone the repository and build it manually:

```bash
git clone https://github.com/SimonWright/oracle-ada.git
cd oracle-ada
make
```

---

### **B. Connecting to Oracle**

```ada
with Oracle;

procedure Connect_Oracle is
   DB : Oracle.Database;
begin
   -- Connect to the database
   DB.Connect (
      User     => "myuser",
      Password => "mypassword",
      Database => "//localhost:1521/orcl"
   );

   -- Close the connection when done
   DB.Disconnect;
end Connect_Oracle;
```

---

### **C. Executing Queries**

```ada
with Oracle;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_Oracle_Query is
   DB     : Oracle.Database;
   Result : Oracle.Result;
begin
   DB.Connect (User => "myuser", Password => "mypassword", Database => "//localhost:1521/orcl");

   -- Create a table
   Result := DB.Execute ("CREATE TABLE users (id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name VARCHAR2(50), age NUMBER)");

   -- Insert data
   Result := DB.Execute ("INSERT INTO users (name, age) VALUES ('Alice', 30)");

   -- Select data
   Result := DB.Query ("SELECT * FROM users");
   while Result.Has_Next loop
      Result.Next;
      Put_Line ("ID: " & Integer'Image (Result.Value_Int (1)) & 
               ", Name: " & Result.Value_Text (2) & 
               ", Age: " & Integer'Image (Result.Value_Int (3)));
   end loop;

   DB.Disconnect;
end Execute_Oracle_Query;
```

---

## **6. ODBC with Ada**

**ODBC (Open Database Connectivity)** is a **standard API** for accessing database management systems (DBMS). Ada can interact with ODBC using the [**Ada ODBC Binding**](https://github.com/SimonWright/odbc-ada).

---

### **A. Installing ODBC-Ada**

Clone the repository and build it manually:

```bash
git clone https://github.com/SimonWright/odbc-ada.git
cd odbc-ada
make
```

---

### **B. Connecting to a Database via ODBC**

```ada
with ODBC;

procedure Connect_ODBC is
   DB : ODBC.Database;
begin
   -- Connect to the database using a DSN (Data Source Name)
   DB.Connect ("my_dsn", "myuser", "mypassword");

   -- Close the connection when done
   DB.Disconnect;
end Connect_ODBC;
```

---

### **C. Executing Queries via ODBC**

```ada
with ODBC;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_ODBC_Query is
   DB     : ODBC.Database;
   Result : ODBC.Result;
begin
   DB.Connect ("my_dsn", "myuser", "mypassword");

   -- Create a table
   Result := DB.Execute ("CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), age INT)");

   -- Insert data
   Result := DB.Execute ("INSERT INTO users (id, name, age) VALUES (1, 'Alice', 30)");

   -- Select data
   Result := DB.Query ("SELECT * FROM users");
   while Result.Has_Next loop
      Result.Next;
      Put_Line ("ID: " & Integer'Image (Result.Value_Int (1)) & 
               ", Name: " & Result.Value_Text (2) & 
               ", Age: " & Integer'Image (Result.Value_Int (3)));
   end loop;

   DB.Disconnect;
end Execute_ODBC_Query;
```

---

## **7. ORM (Object-Relational Mapping) in Ada**

ORM (Object-Relational Mapping) libraries **map database tables to Ada objects**, simplifying database interactions. The [**Matreshka**](https://github.com/isp-ras/matreshka) framework provides **ORM support** for Ada.

---

### **A. Installing Matreshka**

Use **Alire** to install Matreshka:

```bash
alr with matreshka
```

---

### **B. Defining a Model**

```ada
with Matreshka.Ini;
with Matreshka.SQL.Postgres;

procedure ORM_Example is
   -- Define a model for the 'users' table
   type User_Record is new Matreshka.SQL.Postgres.Record_Type with record
      ID      : Matreshka.SQL.Postgres.Integer_Field ("id");
      Name    : Matreshka.SQL.Postgres.String_Field ("name");
      Age     : Matreshka.SQL.Postgres.Integer_Field ("age");
   end record;

   -- Register the model
   User_Model : Matreshka.SQL.Postgres.Model;
begin
   Matreshka.Ini.Initialize;
   User_Model.Set_Table ("users");
   User_Model.Register_Field (User_Model.ID'Access);
   User_Model.Register_Field (User_Model.Name'Access);
   User_Model.Register_Field (User_Model.Age'Access);
end ORM_Example;
```

---

### **C. Querying with ORM**

```ada
with Matreshka.SQL.Postgres;

procedure ORM_Query_Example is
   -- Assume User_Model is defined as above
   User_Model : Matreshka.SQL.Postgres.Model;
   Users      : Matreshka.SQL.Postgres.Record_List;
begin
   -- Query all users
   Users := User_Model.All;

   -- Iterate over the results
   for User of Users loop
      Put_Line ("ID: " & Integer'Image (User.ID.Value) & 
               ", Name: " & User.Name.Value & 
               ", Age: " & Integer'Image (User.Age.Value));
   end loop;

   -- Query users older than 30
   Users := User_Model.Filter ("age > 30");
end ORM_Query_Example;
```

---

## **8. Connection Pooling**

**Connection pooling** improves performance by **reusing database connections** instead of creating and closing them for every query. Below is an example of a **simple connection pool** for SQLite:

```ada
with SQLite;
with Ada.Containers.Doubly_Linked_Lists;

package Connection_Pool is
   type Connection is access SQLite.Database;
   package Connection_Lists is new Ada.Containers.Doubly_Linked_Lists (Connection);
   use Connection_Lists;

   Pool : List;
   Max_Pool_Size : constant := 10;

   -- Get a connection from the pool
   function Get_Connection (Database_Name : String) return Connection;

   -- Return a connection to the pool
   procedure Return_Connection (Conn : Connection);
end Connection_Pool;

package body Connection_Pool is
   -- Get a connection from the pool
   function Get_Connection (Database_Name : String) return Connection is
      Conn : Connection;
   begin
      if Pool.Length > 0 then
         Conn := Pool.First_Element;
         Pool.Delete_First;
      else
         Conn := new SQLite.Database;
         Conn.Open (Database_Name);
      end if;
      return Conn;
   end Get_Connection;

   -- Return a connection to the pool
   procedure Return_Connection (Conn : Connection) is
   begin
      if Pool.Length < Max_Pool_Size then
         Pool.Prepend (Conn);
      else
         Conn.Close;
         Free (Conn);
      end if;
   end Return_Connection;
end Connection_Pool;
```

---

## **9. Transactions and Error Handling**

### **A. Using Transactions**

Transactions ensure **atomicity, consistency, isolation, and durability (ACID)** for database operations. Below is an example of using transactions with **SQLite**:

```ada
with SQLite;

procedure Transaction_Example is
   DB : SQLite.Database;
begin
   DB.Open ("my_database.db");

   -- Start a transaction
   DB.Execute ("BEGIN TRANSACTION");

   begin
      -- Insert data
      DB.Execute ("INSERT INTO users (name, age) VALUES ('Alice', 30)");
      DB.Execute ("INSERT INTO users (name, age) VALUES ('Bob', 25)");

      -- Commit the transaction
      DB.Execute ("COMMIT");
   exception
      when others =>
         -- Rollback on error
         DB.Execute ("ROLLBACK");
         raise;
   end;

   DB.Close;
end Transaction_Example;
```

---

### **B. Error Handling**

Handle database errors gracefully using **exceptions**:

```ada
with SQLite;
with Ada.Text_IO; use Ada.Text_IO;

procedure Error_Handling_Example is
   DB     : SQLite.Database;
   Query  : SQLite.Query;
   Result : SQLite.Result_Set;
begin
   DB.Open ("my_database.db");

   begin
      Query := DB.Prepare ("SELECT * FROM nonexistent_table");
      Result := Query.Execute;
   exception
      when SQLite.Error =>
         Put_Line ("SQLite error: " & SQLite.Get_Error_Message (DB));
      when others =>
         Put_Line ("Unknown error.");
   end;

   DB.Close;
end Error_Handling_Example;
```

---

## **10. Best Practices for Database Access in Ada**

1. **Use Prepared Statements**: Prevents **SQL injection** and improves performance by reusing query plans.
2. **Manage Connections Efficiently**: Use **connection pooling** to avoid the overhead of opening/closing connections repeatedly.
3. **Use Transactions**: Ensure **data integrity** by grouping related operations into transactions.
4. **Handle Exceptions**: Always handle **database errors** gracefully to avoid crashes.
5. **Close Resources**: Always **close database connections, queries, and result sets** to free resources.
6. **Use ORM for Complex Applications**: ORM libraries like **Matreshka** can simplify database interactions for large applications.
7. **Validate Inputs**: Sanitize and validate **user inputs** before using them in queries.
8. **Use Parameterized Queries**: Avoid **string concatenation** for queries to prevent SQL injection.
9. **Optimize Queries**: Use **indexes**, **query planning**, and **batch operations** to improve performance.
10. **Log Database Operations**: Log **queries, errors, and performance metrics** for debugging and optimization.

---

## **11. Example: Complete Todo Application with SQLite**

Below is a **complete example** of a **Todo application** using **SQLite and Ada-SQLite**:

### **A. Project Structure**

```plaintext
todo_app/
├── alire.toml
├── src/
│   ├── main.adb
│   ├── todo.adb
│   └── todo.ads
└── todo.db
```

### **B. `alire.toml`**

```toml
name = "todo_app"
description = "A Todo application with SQLite"
version = "0.1.0-dev"
authors = ["Your Name"]

[[depends-on]]
sqlite-ada = "~1.0"
```

---

### **C. `src/todo.ads` (Todo Type Definition)**

```ada
package Todo is
   type Todo_Item is record
      ID          : Integer;
      Title       : String(1..100);
      Description : String(1..500);
      Completed   : Boolean;
   end record;

   -- Database operations
   procedure Initialize_Database;
   procedure Add_Todo (Item : Todo_Item);
   procedure Get_Todos;
   procedure Update_Todo (ID : Integer; Item : Todo_Item);
   procedure Delete_Todo (ID : Integer);
end Todo;
```

---

### **D. `src/todo.adb` (Todo Implementation)**

```ada
with SQLite;
with Ada.Text_IO; use Ada.Text_IO;

package body Todo is
   DB : SQLite.Database;

   -- Initialize the database
   procedure Initialize_Database is
   begin
      DB.Open ("todo.db");
      DB.Execute ("CREATE TABLE IF NOT EXISTS todos (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    title TEXT NOT NULL,
                    description TEXT,
                    completed BOOLEAN DEFAULT FALSE)");
   end Initialize_Database;

   -- Add a todo item
   procedure Add_Todo (Item : Todo_Item) is
      Query : SQLite.Query;
   begin
      Query := DB.Prepare ("INSERT INTO todos (title, description, completed) VALUES (?, ?, ?)");
      Query.Bind (1, Item.Title);
      Query.Bind (2, Item.Description);
      Query.Bind (3, Item.Completed);
      Query.Execute;
   end Add_Todo;

   -- Get all todos
   procedure Get_Todos is
      Query   : SQLite.Query;
      Result  : SQLite.Result_Set;
   begin
      Query := DB.Prepare ("SELECT * FROM todos");
      Result := Query.Execute;

      Put_Line ("Todo List:");
      while Result.Has_Next loop
         Result.Next;
         Put_Line ("ID: " & Integer'Image (Result.Column_Int (0)) & 
                  ", Title: " & Result.Column_Text (1) & 
                  ", Description: " & Result.Column_Text (2) & 
                  ", Completed: " & Boolean'Image (Result.Column_Bool (3)));
      end loop;
   end Get_Todos;

   -- Update a todo
   procedure Update_Todo (ID : Integer; Item : Todo_Item) is
      Query : SQLite.Query;
   begin
      Query := DB.Prepare ("UPDATE todos SET title = ?, description = ?, completed = ? WHERE id = ?");
      Query.Bind (1, Item.Title);
      Query.Bind (2, Item.Description);
      Query.Bind (3, Item.Completed);
      Query.Bind (4, ID);
      Query.Execute;
   end Update_Todo;

   -- Delete a todo
   procedure Delete_Todo (ID : Integer) is
      Query : SQLite.Query;
   begin
      Query := DB.Prepare ("DELETE FROM todos WHERE id = ?");
      Query.Bind (1, ID);
      Query.Execute;
   end Delete_Todo;
end Todo;
```

---

### **E. `src/main.adb` (Main Program)**

```ada
with Todo;
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   Todo1 : Todo.Todo_Item := (
      ID => 1,
      Title => "Learn Ada",
      Description => "Study Ada programming language",
      Completed => False
   );

   Todo2 : Todo.Todo_Item := (
      ID => 2,
      Title => "Build a Todo App",
      Description => "Create a Todo application with SQLite",
      Completed => False
   );
begin
   -- Initialize the database
   Todo.Initialize_Database;

   -- Add todos
   Todo.Add_Todo (Todo1);
   Todo.Add_Todo (Todo2);

   -- Get and print all todos
   Todo.Get_Todos;

   -- Update a todo
   Todo1.Completed := True;
   Todo.Update_Todo (1, Todo1);

   -- Delete a todo
   Todo.Delete_Todo (2);

   -- Print todos again
   Todo.Get_Todos;
end Main;
```

---

## **12. Example: Todo Application with PostgreSQL**

Below is a **Todo application** using **PostgreSQL and PostgreSQL-Ada**:

### **A. `src/main.adb` (PostgreSQL Version)**

```ada
with PostgreSQL;
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   DB     : PostgreSQL.Database;
   Result : PostgreSQL.Result;
begin
   -- Connect to PostgreSQL
   DB.Connect (Host => "localhost", User => "myuser", Password => "mypassword", Database => "mydatabase");

   -- Create the todos table
   Result := DB.Query ("CREATE TABLE IF NOT EXISTS todos (
                        id SERIAL PRIMARY KEY,
                        title TEXT NOT NULL,
                        description TEXT,
                        completed BOOLEAN DEFAULT FALSE)");

   -- Insert a todo
   Result := DB.Query ("INSERT INTO todos (title, description, completed) VALUES ('Learn Ada', 'Study Ada programming language', FALSE)");

   -- Select all todos
   Result := DB.Query ("SELECT * FROM todos");
   Put_Line ("Todo List:");
   while Result.Has_Next loop
      Result.Next;
      Put_Line ("ID: " & Integer'Image (Result.Value_Int (0)) & 
               ", Title: " & Result.Value_Text (1) & 
               ", Description: " & Result.Value_Text (2) & 
               ", Completed: " & Boolean'Image (Result.Value_Bool (3)));
   end loop;

   -- Update a todo
   Result := DB.Query ("UPDATE todos SET completed = TRUE WHERE id = 1");

   -- Delete a todo
   Result := DB.Query ("DELETE FROM todos WHERE id = 1");

   DB.Disconnect;
end Main;
```

---

## **13. Troubleshooting**


| **Issue**                        | **Solution**                                                                           |
| -------------------------------- | -------------------------------------------------------------------------------------- |
| `SQLite database locked`         | Ensure only one connection is writing to the database at a time.                       |
| `PostgreSQL connection refused`  | Check if PostgreSQL is running and the connection parameters are correct.              |
| `MySQL access denied`            | Verify the username, password, and database permissions.                               |
| `Oracle TNS error`               | Check the TNS configuration and ensure the Oracle service is running.                  |
| `ODBC DSN not found`             | Verify the DSN is configured in the ODBC administrator.                                |
| `SQL syntax error`               | Check the SQL query for syntax errors and ensure it is compatible with the database.   |
| `Memory leak in connection pool` | Ensure connections are properly returned to the pool and closed when the pool is full. |


---

## **14. Useful Resources**

- [**Ada-SQLite Documentation**](https://github.com/Componolit/Ada-SQLite): Official documentation for Ada-SQLite.
- [**PostgreSQL-Ada Documentation**](https://github.com/Componolit/PostgreSQL-Ada): Official documentation for PostgreSQL-Ada.
- [**MySQL-Ada Documentation**](https://github.com/BlakeMcBride/MySQL-Ada): Official documentation for MySQL-Ada.
- [**Oracle-Ada Documentation**](https://github.com/SimonWright/oracle-ada): Official documentation for Oracle-Ada.
- [**ODBC-Ada Documentation**](https://github.com/SimonWright/odbc-ada): Official documentation for ODBC-Ada.
- [**Matreshka Documentation**](https://github.com/isp-ras/matreshka): Official documentation for Matreshka ORM.
- [**SQLite Official Documentation**](https://www.sqlite.org/docs.html): SQLite documentation.
- [**PostgreSQL Official Documentation**](https://www.postgresql.org/docs/): PostgreSQL documentation.
- [**MySQL Official Documentation**](https://dev.mysql.com/doc/): MySQL documentation.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcher/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcher/ada-language-guide) or open an issue!