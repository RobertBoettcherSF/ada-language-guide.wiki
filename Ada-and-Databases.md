# Ada and Databases

Ada provides **robust, type-safe, and efficient** ways to interact with databases, making it a strong choice for **enterprise applications, embedded systems, and safety-critical software**. This guide explores the **libraries, frameworks, and best practices** for working with databases in Ada, including **SQLite, PostgreSQL, MySQL, and ORM solutions**.

---

## **1. Overview of Database Options for Ada**

Ada supports a variety of **database systems** through specialized libraries and bindings. Below is a comparison of the most popular options:


| **Database**             | **Ada Library/Binding**                                         | **License** | **Repository**                                                            | **Key Features**                           |
| ------------------------ | --------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------- | ------------------------------------------ |
| **SQLite**               | GNATCOLL.SQL (`gnatcoll_sqlite`)                                | GPL-3.0 + runtime exception | [AdaCore/gnatcoll-db](https://github.com/AdaCore/gnatcoll-db) | Embedded, lightweight, zero-configuration. |
| **PostgreSQL**           | GNATCOLL.SQL (`gnatcoll_postgres`)                              | GPL-3.0 + runtime exception | [AdaCore/gnatcoll-db](https://github.com/AdaCore/gnatcoll-db) | Same API as the SQLite backend.            |
| **MySQL / MariaDB**      | Ada Database Objects (`ado_mysql`)                              | Apache-2.0  | [stcarrez/ada-ado](https://github.com/stcarrez/ada-ado)                   | Also supports SQLite and PostgreSQL.       |
| **Oracle**               | Matreshka SQL (`matreshka_sql_oracle`)                          | BSD-3-Clause | [reznikmm/matreshka](https://github.com/reznikmm/matreshka)              | Driver over the Oracle Call Interface.     |
| **ODBC**                 | No published binding: bind the C API with `Interfaces.C`        | —           | [unixODBC](https://www.unixodbc.org/)                                     | Generic access through any ODBC driver.    |
| **ORM**                  | Ada Database Objects + Dynamo code generator                    | Apache-2.0  | [stcarrez/ada-ado](https://github.com/stcarrez/ada-ado)                   | Hibernate-style mapping of tables to Ada.  |


---

## **2. SQLite with Ada**

**SQLite** is a **lightweight, embedded, serverless** SQL database engine. It is ideal for **embedded systems, local storage, and small-to-medium applications**. AdaCore's **GNATCOLL.SQL** library ([gnatcoll-db](https://github.com/AdaCore/gnatcoll-db)) provides an Ada interface to SQLite (and, with the same API, to PostgreSQL).

---

### **A. Installing GNATCOLL SQLite**

Use **Alire** to add the SQLite backend of GNATCOLL:

```bash
alr with gnatcoll_sqlite
```

---

### **B. Basic SQLite Operations**

#### **1. Connecting to a Database**

```ada
with GNATCOLL.SQL.Exec;   use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;

procedure Connect_Database is
   -- Describe the database (the file is created if it does not exist)
   Descr : constant Database_Description :=
     GNATCOLL.SQL.Sqlite.Setup ("my_database.db");
   DB    : Database_Connection := Descr.Build_Connection;
begin
   -- The connection is opened lazily, on the first query

   -- Close the connection when done
   Free (DB);  -- closes the connection
end Connect_Database;
```

---

#### **2. Executing SQL Queries**

```ada
with GNATCOLL.SQL.Exec;   use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_Query is
   DB : Database_Connection :=
     GNATCOLL.SQL.Sqlite.Setup ("my_database.db").Build_Connection;
   R  : Forward_Cursor;
begin
   -- Create a table
   Execute (DB, "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)");

   -- Insert data (? placeholders, values passed as parameters)
   Execute (DB, "INSERT INTO users (name, age) VALUES (?, ?)",
            Params => (1 => +"Alice", 2 => +30));
   Commit (DB);

   -- Select data
   R.Fetch (DB, "SELECT id, name, age FROM users");

   while R.Has_Row loop
      Put_Line ("ID: " & Integer'Image (R.Integer_Value (0)) &
               ", Name: " & R.Value (1) &
               ", Age: " & Integer'Image (R.Integer_Value (2)));
      R.Next;
   end loop;

   Free (DB);  -- closes the connection
end Execute_Query;
```

---

#### **3. Using Transactions**

```ada
with GNATCOLL.SQL.Exec;   use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;

procedure Use_Transaction is
   DB : Database_Connection :=
     GNATCOLL.SQL.Sqlite.Setup ("my_database.db").Build_Connection;
   Started : Boolean;
begin
   -- Start a transaction (GNATCOLL also starts one automatically
   -- on the first statement that modifies the database)
   Started := Start_Transaction (DB);

   -- Insert data
   Execute (DB, "INSERT INTO users (name, age) VALUES ('Bob', 25)");
   Execute (DB, "INSERT INTO users (name, age) VALUES ('Charlie', 35)");

   -- GNATCOLL does not raise exceptions for SQL errors: it records them.
   -- Commit_Or_Rollback commits if every statement succeeded,
   -- and rolls back otherwise.
   Commit_Or_Rollback (DB);

   Free (DB);  -- closes the connection
end Use_Transaction;
```

---

#### **4. Prepared Statements with Parameters**

```ada
with GNATCOLL.SQL.Exec;   use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;
with Ada.Text_IO; use Ada.Text_IO;

procedure Prepared_Statements is
   DB : Database_Connection :=
     GNATCOLL.SQL.Sqlite.Setup ("my_database.db").Build_Connection;

   -- Prepare once, execute many times
   Insert_User : constant Prepared_Statement :=
     Prepare ("INSERT INTO users (name, age) VALUES (?, ?)");
   Older_Than  : constant Prepared_Statement :=
     Prepare ("SELECT id, name, age FROM users WHERE age > ?");
   R : Forward_Cursor;
begin
   -- Insert with parameters
   Execute (DB, Insert_User, Params => (1 => +"David", 2 => +40));
   Commit (DB);

   -- Select with parameters
   R.Fetch (DB, Older_Than, Params => (1 => +30));
   while R.Has_Row loop
      Put_Line ("ID: " & Integer'Image (R.Integer_Value (0)) &
               ", Name: " & R.Value (1) &
               ", Age: " & Integer'Image (R.Integer_Value (2)));
      R.Next;
   end loop;

   Free (DB);  -- closes the connection
end Prepared_Statements;
```

---

## **3. PostgreSQL with Ada**

**PostgreSQL** is a **powerful, open-source relational database** with advanced features like **transactions, triggers, and stored procedures**. Ada can interact with PostgreSQL using the PostgreSQL backend of **GNATCOLL.SQL** (a binding to libpq), with the same API as for SQLite.

---

### **A. Installing GNATCOLL PostgreSQL**

Use **Alire** to add the PostgreSQL backend of GNATCOLL:

```bash
alr with gnatcoll_postgres
```

---

### **B. Connecting to PostgreSQL**

```ada
with GNATCOLL.SQL.Exec;     use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Postgres;

procedure Connect_PostgreSQL is
   -- Describe the connection
   Descr : constant Database_Description :=
     GNATCOLL.SQL.Postgres.Setup (
        Database => "mydatabase",
        User     => "myuser",
        Host     => "localhost",
        Password => "mypassword",
        Port     => 5432);
   DB : Database_Connection := Descr.Build_Connection;
begin
   -- The connection is opened lazily, on the first query

   -- Close the connection when done
   Free (DB);  -- closes the connection
end Connect_PostgreSQL;
```

---

### **C. Executing Queries**

```ada
with GNATCOLL.SQL.Exec;     use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Postgres;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_PostgreSQL_Query is
   DB : Database_Connection :=
     GNATCOLL.SQL.Postgres.Setup (Database => "mydatabase", User => "myuser",
                                  Host => "localhost", Password => "mypassword").Build_Connection;
   R  : Forward_Cursor;
begin
   -- Create a table
   Execute (DB, "CREATE TABLE IF NOT EXISTS users (id SERIAL PRIMARY KEY, name TEXT, age INTEGER)");

   -- Insert data
   Execute (DB, "INSERT INTO users (name, age) VALUES ('Alice', 30)");
   Commit (DB);

   -- Select data
   R.Fetch (DB, "SELECT id, name, age FROM users");
   while R.Has_Row loop
      Put_Line ("ID: " & Integer'Image (R.Integer_Value (0)) &
               ", Name: " & R.Value (1) &
               ", Age: " & Integer'Image (R.Integer_Value (2)));
      R.Next;
   end loop;

   Free (DB);  -- closes the connection
end Execute_PostgreSQL_Query;
```

---

### **D. Using Prepared Statements**

```ada
with GNATCOLL.SQL.Exec;     use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Postgres;
with Ada.Text_IO; use Ada.Text_IO;

procedure Prepared_Statements_PostgreSQL is
   DB : Database_Connection :=
     GNATCOLL.SQL.Postgres.Setup (Database => "mydatabase", User => "myuser",
                                  Host => "localhost", Password => "mypassword").Build_Connection;

   -- PostgreSQL uses $1, $2... as placeholders in raw SQL strings
   Insert_User : constant Prepared_Statement :=
     Prepare ("INSERT INTO users (name, age) VALUES ($1, $2)", On_Server => True);
   Older_Than  : constant Prepared_Statement :=
     Prepare ("SELECT id, name FROM users WHERE age > $1", On_Server => True);
   R : Forward_Cursor;
begin
   -- Insert with parameters
   Execute (DB, Insert_User, Params => (1 => +"Bob", 2 => +25));
   Commit (DB);

   -- Select with parameters
   R.Fetch (DB, Older_Than, Params => (1 => +30));
   while R.Has_Row loop
      Put_Line ("ID: " & Integer'Image (R.Integer_Value (0)) &
               ", Name: " & R.Value (1));
      R.Next;
   end loop;

   Free (DB);  -- closes the connection
end Prepared_Statements_PostgreSQL;
```

---

## **4. MySQL with Ada**

**MySQL** is a popular **open-source relational database**. Ada can interact with MySQL (and MariaDB) using **Ada Database Objects** ([ADO](https://github.com/stcarrez/ada-ado)).

---

### **A. Installing ADO for MySQL**

Use **Alire** to add ADO with its MySQL driver:

```bash
alr with ado_mysql
```

---

### **B. Connecting to MySQL**

```ada
with ADO.Mysql;
with ADO.Sessions;
with ADO.Sessions.Factory;

procedure Connect_MySQL is
   Factory : ADO.Sessions.Factory.Session_Factory;
begin
   ADO.Mysql.Initialize;  -- register the MySQL driver

   -- Connection parameters are given as a URI
   Factory.Create ("mysql://localhost:3306/mydatabase?user=myuser&password=mypassword");

   declare
      DB : constant ADO.Sessions.Master_Session := Factory.Get_Master_Session;
   begin
      null;  -- use DB here; the connection is released when DB goes out of scope
   end;
end Connect_MySQL;
```

---

### **C. Executing Queries**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with ADO.Mysql;
with ADO.Sessions;
with ADO.Sessions.Factory;
with ADO.Statements;

procedure Execute_MySQL_Query is
   Factory : ADO.Sessions.Factory.Session_Factory;
begin
   ADO.Mysql.Initialize;  -- register the MySQL driver
   Factory.Create ("mysql://localhost:3306/mydatabase?user=myuser&password=mypassword");

   declare
      DB : ADO.Sessions.Master_Session := Factory.Get_Master_Session;
   begin
      DB.Begin_Transaction;

      -- Create a table
      DB.Execute ("CREATE TABLE IF NOT EXISTS users (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), age INT)");

      -- Insert data
      DB.Execute ("INSERT INTO users (name, age) VALUES ('Alice', 30)");
      DB.Commit;

      -- Select data
      declare
         Stmt : ADO.Statements.Query_Statement :=
           DB.Create_Statement ("SELECT id, name, age FROM users");
      begin
         Stmt.Execute;
         while Stmt.Has_Elements loop
            Put_Line ("ID: " & Integer'Image (Stmt.Get_Integer (0)) &
                     ", Name: " & Stmt.Get_String (1) &
                     ", Age: " & Integer'Image (Stmt.Get_Integer (2)));
            Stmt.Next;
         end loop;
      end;
   end;
end Execute_MySQL_Query;
```

---

## **5. Oracle with Ada**

**Oracle Database** is a **high-performance, enterprise-grade** relational database. Ada can interact with Oracle using the Oracle driver of **Matreshka**'s SQL library ([reznikmm/matreshka](https://github.com/reznikmm/matreshka)).

---

### **A. Installing Matreshka SQL for Oracle**

Use **Alire** to add Matreshka's Oracle driver:

```bash
alr with matreshka_sql_oracle   # needs the Oracle client library (OCI) installed
```

---

### **B. Connecting to Oracle**

```ada
with League.Strings;
with SQL.Databases;
with SQL.Options;
with Matreshka.Internals.SQL_Drivers.Oracle.Factory;  -- registers the "ORACLE" driver

procedure Connect_Oracle is
   function "+" (Item : Wide_Wide_String) return League.Strings.Universal_String
     renames League.Strings.To_Universal_String;

   Options : SQL.Options.SQL_Options;
begin
   Options.Set (+"user", +"myuser");
   Options.Set (+"password", +"mypassword");
   Options.Set (+"database", +"//localhost:1521/orcl");

   declare
      DB : SQL.Databases.SQL_Database := SQL.Databases.Create (+"ORACLE", Options);
   begin
      -- Connect to the database
      DB.Open;

      -- Close the connection when done
      DB.Close;
   end;
end Connect_Oracle;
```

---

### **C. Executing Queries**

```ada
with Ada.Wide_Wide_Text_IO; use Ada.Wide_Wide_Text_IO;
with League.Holders;
with League.Holders.Integers;
with League.Strings;
with SQL.Databases;
with SQL.Options;
with SQL.Queries;
with Matreshka.Internals.SQL_Drivers.Oracle.Factory;

procedure Execute_Oracle_Query is
   function "+" (Item : Wide_Wide_String) return League.Strings.Universal_String
     renames League.Strings.To_Universal_String;

   Options : SQL.Options.SQL_Options;
begin
   Options.Set (+"user", +"myuser");
   Options.Set (+"password", +"mypassword");
   Options.Set (+"database", +"//localhost:1521/orcl");

   declare
      DB : SQL.Databases.SQL_Database := SQL.Databases.Create (+"ORACLE", Options);
   begin
      DB.Open;

      declare
         Q : SQL.Queries.SQL_Query := DB.Query;
      begin
         -- Create a table
         Q.Prepare (+"CREATE TABLE users (id NUMBER(10) GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name VARCHAR2(50), age NUMBER(3))");
         Q.Execute;

         -- Insert data
         Q.Prepare (+"INSERT INTO users (name, age) VALUES ('Alice', 30)");
         Q.Execute;
         DB.Commit;

         -- Select data (column indexes start at 1)
         Q.Prepare (+"SELECT id, name, age FROM users");
         Q.Execute;
         while Q.Next loop
            Put_Line ("ID: " & Integer'Wide_Wide_Image (League.Holders.Integers.Element (Q.Value (1))) &
                     ", Name: " & League.Holders.Element (Q.Value (2)).To_Wide_Wide_String &
                     ", Age: " & Integer'Wide_Wide_Image (League.Holders.Integers.Element (Q.Value (3))));
         end loop;
      end;

      DB.Close;
   end;
end Execute_Oracle_Query;
```

---

## **6. ODBC with Ada**

**ODBC (Open Database Connectivity)** is a **standard API** for accessing database management systems (DBMS). No ODBC binding is published in the Alire index, but ODBC is a plain C API, so Ada can call it directly through `Interfaces.C` (see [Interfacing Ada with C/C++](Interfacing-Ada-with-C-C--)).

---

### **A. Installing an ODBC Driver Manager**

Install unixODBC (plus the ODBC driver for your database):

```bash
sudo apt install unixodbc-dev    # Debian/Ubuntu: ODBC driver manager and headers
```

---

### **B. Connecting to a Database via ODBC**

```ada
-- No ODBC binding is published in the Alire index, but a thin binding
-- to the ODBC C API (unixODBC on Linux, odbc32 on Windows) is short:
with Interfaces.C; use Interfaces.C;
with System;

package ODBC_Thin is
   pragma Linker_Options ("-lodbc");

   subtype SQLHANDLE is System.Address;
   subtype SQLRETURN is short;

   SQL_HANDLE_ENV        : constant short := 1;
   SQL_HANDLE_DBC        : constant short := 2;
   SQL_HANDLE_STMT       : constant short := 3;
   SQL_ATTR_ODBC_VERSION : constant int   := 200;
   SQL_NTS               : constant       := -3;  -- "null-terminated string"
   SQL_C_CHAR            : constant short := 1;
   SQL_C_SLONG           : constant short := -16;

   function SQLAllocHandle (Handle_Type : short; Input : SQLHANDLE;
                            Output : out SQLHANDLE) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLAllocHandle";
   function SQLSetEnvAttr (Env : SQLHANDLE; Attribute : int;
                           Value : System.Address; Length : int) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLSetEnvAttr";
   function SQLConnect (Dbc : SQLHANDLE;
                        DSN  : char_array; DSN_Len  : short;
                        User : char_array; User_Len : short;
                        Pwd  : char_array; Pwd_Len  : short) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLConnect";
   function SQLExecDirect (Stmt : SQLHANDLE; Text : char_array;
                           Length : int) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLExecDirect";
   function SQLFetch (Stmt : SQLHANDLE) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLFetch";
   function SQLGetData (Stmt : SQLHANDLE; Column : unsigned_short;
                        Target_Type : short; Target : System.Address;
                        Buffer_Length : long; Indicator : out long) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLGetData";
   function SQLDisconnect (Dbc : SQLHANDLE) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLDisconnect";
   function SQLFreeHandle (Handle_Type : short; Handle : SQLHANDLE) return SQLRETURN
     with Import, Convention => C, External_Name => "SQLFreeHandle";

   function Succeeded (R : SQLRETURN) return Boolean is (R in 0 | 1);
   -- SQL_SUCCESS or SQL_SUCCESS_WITH_INFO
end ODBC_Thin;

with ODBC_Thin; use ODBC_Thin;
with Interfaces.C; use Interfaces.C;
with System.Storage_Elements;

procedure Connect_ODBC is
   Env, Dbc : SQLHANDLE;
   R        : SQLRETURN;
begin
   R := SQLAllocHandle (SQL_HANDLE_ENV, System.Null_Address, Env);
   R := SQLSetEnvAttr (Env, SQL_ATTR_ODBC_VERSION,
                       System.Storage_Elements.To_Address (3), 0);  -- ODBC 3
   R := SQLAllocHandle (SQL_HANDLE_DBC, Env, Dbc);

   -- Connect to the database using a DSN (Data Source Name)
   R := SQLConnect (Dbc, To_C ("my_dsn"), SQL_NTS, To_C ("myuser"), SQL_NTS,
                    To_C ("mypassword"), SQL_NTS);
   if not Succeeded (R) then
      raise Program_Error with "ODBC connection failed";
   end if;

   -- Close the connection when done
   R := SQLDisconnect (Dbc);
   R := SQLFreeHandle (SQL_HANDLE_DBC, Dbc);
   R := SQLFreeHandle (SQL_HANDLE_ENV, Env);
end Connect_ODBC;
```

---

### **C. Executing Queries via ODBC**

```ada
with ODBC_Thin; use ODBC_Thin;  -- the thin binding from above
with Interfaces.C; use Interfaces.C;
with System.Storage_Elements;
with Ada.Text_IO; use Ada.Text_IO;

procedure Execute_ODBC_Query is
   Env, Dbc, Stmt : SQLHANDLE;
   R              : SQLRETURN;

   procedure Exec (SQL : String) is
   begin
      R := SQLExecDirect (Stmt, To_C (SQL), SQL_NTS);
   end Exec;
begin
   R := SQLAllocHandle (SQL_HANDLE_ENV, System.Null_Address, Env);
   R := SQLSetEnvAttr (Env, SQL_ATTR_ODBC_VERSION,
                       System.Storage_Elements.To_Address (3), 0);
   R := SQLAllocHandle (SQL_HANDLE_DBC, Env, Dbc);
   R := SQLConnect (Dbc, To_C ("my_dsn"), SQL_NTS, To_C ("myuser"), SQL_NTS,
                    To_C ("mypassword"), SQL_NTS);
   R := SQLAllocHandle (SQL_HANDLE_STMT, Dbc, Stmt);

   -- Create a table
   Exec ("CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50), age INT)");

   -- Insert data
   Exec ("INSERT INTO users (id, name, age) VALUES (1, 'Alice', 30)");

   -- Select data (column numbers start at 1)
   Exec ("SELECT id, name, age FROM users");
   while Succeeded (SQLFetch (Stmt)) loop
      declare
         ID, Age : aliased int;
         Name    : aliased char_array (1 .. 51);
         Ind     : long;
      begin
         R := SQLGetData (Stmt, 1, SQL_C_SLONG, ID'Address, 0, Ind);
         R := SQLGetData (Stmt, 2, SQL_C_CHAR, Name'Address, Name'Length, Ind);
         R := SQLGetData (Stmt, 3, SQL_C_SLONG, Age'Address, 0, Ind);
         Put_Line ("ID: " & int'Image (ID) &
                  ", Name: " & To_Ada (Name) &
                  ", Age: " & int'Image (Age));
      end;
   end loop;

   R := SQLFreeHandle (SQL_HANDLE_STMT, Stmt);
   R := SQLDisconnect (Dbc);
   R := SQLFreeHandle (SQL_HANDLE_DBC, Dbc);
   R := SQLFreeHandle (SQL_HANDLE_ENV, Env);
end Execute_ODBC_Query;
```

---

## **7. ORM (Object-Relational Mapping) in Ada**

ORM (Object-Relational Mapping) libraries **map database tables to Ada objects**, simplifying database interactions. **Ada Database Objects** ([ADO](https://github.com/stcarrez/ada-ado)) provides **ORM support** for Ada: you describe the tables in an XML/YAML/UML model and the **Dynamo** generator produces the Ada types.

---

### **A. Installing ADO**

Use **Alire** to install ADO:

```bash
alr with ado_sqlite   # or ado_mysql / ado_postgresql
# The Dynamo code generator is installed separately
```

---

### **B. Defining a Model**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- db/user.hbm.xml: mapping for the 'user' table.
     Dynamo generates the Ada package Samples.User.Model from it. -->
<hibernate-mapping default-cascade="none">
    <class name="Samples.User.Model.User" table="user">
        <id name="id" type="ADO.Identifier" unsaved-value="0">
            <column name="id" not-null="true" unique="true" sql-type="BIGINT"/>
            <generator class="sequence"/>
        </id>
        <version name="version" type="int" column="object_version" not-null="true"/>
        <property name="name" type="String">
            <column name="name" not-null="true" sql-type="VARCHAR(256)"/>
        </property>
        <property name="email" type="String">
            <column name="email" not-null="true" unique="true" sql-type="VARCHAR(256)"/>
        </property>
        <property name="status" type="Integer">
            <column name="status" not-null="true" sql-type="Integer"/>
        </property>
    </class>
</hibernate-mapping>
```

---

### **C. Querying with ORM**

```ada
with Ada.Text_IO; use Ada.Text_IO;
with ADO;
with ADO.SQL;
with ADO.Sessions;
with ADO.Sessions.Factory;
with ADO.Sqlite;
with Samples.User.Model;  -- generated by Dynamo from the mapping above

procedure ORM_Query_Example is
   use Samples.User.Model;
   Factory : ADO.Sessions.Factory.Session_Factory;
begin
   ADO.Sqlite.Initialize;  -- register the SQLite driver
   Factory.Create ("sqlite:my_database.db");

   declare
      DB    : ADO.Sessions.Session := Factory.Get_Session;
      Users : User_Vector;
      Query : ADO.SQL.Query;
   begin
      -- Query all users
      List (Users, DB, Query);

      -- Iterate over the results
      for User of Users loop
         Put_Line ("ID: " & ADO.Identifier'Image (User.Get_Id) &
                  ", Name: " & String'(User.Get_Name) &
                  ", Email: " & String'(User.Get_Email));
      end loop;

      -- Query users with a filter
      Query.Set_Filter ("status = :status");
      Query.Bind_Param ("status", Integer'(1));
      List (Users, DB, Query);
   end;
end ORM_Query_Example;
```

---

## **8. Connection Pooling**

**Connection pooling** improves performance by **reusing database connections** instead of creating and closing them for every query. GNATCOLL provides a ready-made pool in `GNATCOLL.SQL.Sessions`:

```ada
with GNATCOLL.SQL.Exec;     use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sessions; use GNATCOLL.SQL.Sessions;
with GNATCOLL.SQL.Sqlite;

procedure Connection_Pool_Example is
begin
   -- GNATCOLL.SQL.Sessions provides a ready-made pool:
   -- at most 10 connections are kept open and reused
   GNATCOLL.SQL.Sessions.Setup
     (Descr        => GNATCOLL.SQL.Sqlite.Setup ("my_database.db"),
      Max_Sessions => 10);

   declare
      -- Take a connection from the pool ...
      Session : constant Session_Type := Get_New_Session;
   begin
      Execute (Session.DB, "INSERT INTO users (name, age) VALUES ('Eve', 28)");
      Commit (Session.DB);
   end;  -- ... it goes back to the pool when Session goes out of scope

   GNATCOLL.SQL.Sessions.Free;  -- close all pooled connections
end Connection_Pool_Example;
```

---

## **9. Transactions and Error Handling**

### **A. Using Transactions**

Transactions ensure **atomicity, consistency, isolation, and durability (ACID)** for database operations. Below is an example of using transactions with **SQLite**:

```ada
with GNATCOLL.SQL.Exec;   use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;

procedure Transaction_Example is
   DB : Database_Connection :=
     GNATCOLL.SQL.Sqlite.Setup ("my_database.db").Build_Connection;
   Started : Boolean;
begin
   -- Start a transaction
   Started := Start_Transaction (DB);

   -- Insert data
   Execute (DB, "INSERT INTO users (name, age) VALUES ('Alice', 30)");
   Execute (DB, "INSERT INTO users (name, age) VALUES ('Bob', 25)");

   -- Commit if all statements succeeded, otherwise roll back
   if Success (DB) then
      Commit (DB);
   else
      Rollback (DB);
   end if;

   Free (DB);  -- closes the connection
end Transaction_Example;
```

---

### **B. Error Handling**

GNATCOLL does **not** raise exceptions for SQL errors; check `Success` and read `Last_Error_Message` instead:

```ada
with GNATCOLL.SQL.Exec;   use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;
with Ada.Text_IO; use Ada.Text_IO;

procedure Error_Handling_Example is
   DB : Database_Connection :=
     GNATCOLL.SQL.Sqlite.Setup ("my_database.db").Build_Connection;
   R  : Forward_Cursor;
begin
   R.Fetch (DB, "SELECT * FROM nonexistent_table");

   -- GNATCOLL reports SQL errors through the connection, not by raising
   if not Success (DB) then
      Put_Line ("SQLite error: " & Last_Error_Message (DB));
      Rollback (DB);
   end if;

   Free (DB);  -- closes the connection
end Error_Handling_Example;
```

---

## **10. Best Practices for Database Access in Ada**

1. **Use Prepared Statements**: Prevents **SQL injection** and improves performance by reusing query plans.
2. **Manage Connections Efficiently**: Use **connection pooling** to avoid the overhead of opening/closing connections repeatedly.
3. **Use Transactions**: Ensure **data integrity** by grouping related operations into transactions.
4. **Handle Errors**: Always check for **database errors** (status results or exceptions, depending on the library) to avoid silent failures.
5. **Close Resources**: Always **close database connections, queries, and result sets** to free resources.
6. **Use ORM for Complex Applications**: ORM libraries like **ADO** can simplify database interactions for large applications.
7. **Validate Inputs**: Sanitize and validate **user inputs** before using them in queries.
8. **Use Parameterized Queries**: Avoid **string concatenation** for queries to prevent SQL injection.
9. **Optimize Queries**: Use **indexes**, **query planning**, and **batch operations** to improve performance.
10. **Log Database Operations**: Log **queries, errors, and performance metrics** for debugging and optimization.

---

## **11. Example: Complete Todo Application with SQLite**

Below is a **complete example** of a **Todo application** using **SQLite and GNATCOLL.SQL**:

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
gnatcoll_sqlite = "*"
```

---

### **C. `src/todo.ads` (Todo Type Definition)**

```ada
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;

package Todo is
   type Todo_Item is record
      ID          : Integer;
      Title       : Unbounded_String;
      Description : Unbounded_String;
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
with GNATCOLL.SQL.Exec;   use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;
with Ada.Text_IO; use Ada.Text_IO;

package body Todo is
   DB : Database_Connection;

   -- Initialize the database
   procedure Initialize_Database is
   begin
      DB := GNATCOLL.SQL.Sqlite.Setup ("todo.db").Build_Connection;
      Execute (DB, "CREATE TABLE IF NOT EXISTS todos ("
                 & " id INTEGER PRIMARY KEY AUTOINCREMENT,"
                 & " title TEXT NOT NULL,"
                 & " description TEXT,"
                 & " completed BOOLEAN DEFAULT FALSE)");
      Commit (DB);
   end Initialize_Database;

   -- Add a todo item
   procedure Add_Todo (Item : Todo_Item) is
   begin
      Execute (DB, "INSERT INTO todos (title, description, completed) VALUES (?, ?, ?)",
               Params => (1 => +Item.Title,
                          2 => +Item.Description,
                          3 => +Item.Completed));
      Commit (DB);
   end Add_Todo;

   -- Get all todos
   procedure Get_Todos is
      R : Forward_Cursor;
   begin
      R.Fetch (DB, "SELECT id, title, description, completed FROM todos");

      Put_Line ("Todo List:");
      while R.Has_Row loop
         Put_Line ("ID: " & Integer'Image (R.Integer_Value (0)) &
                  ", Title: " & R.Value (1) &
                  ", Description: " & R.Value (2) &
                  ", Completed: " & Boolean'Image (R.Boolean_Value (3)));
         R.Next;
      end loop;
   end Get_Todos;

   -- Update a todo
   procedure Update_Todo (ID : Integer; Item : Todo_Item) is
   begin
      Execute (DB, "UPDATE todos SET title = ?, description = ?, completed = ? WHERE id = ?",
               Params => (1 => +Item.Title,
                          2 => +Item.Description,
                          3 => +Item.Completed,
                          4 => +ID));
      Commit (DB);
   end Update_Todo;

   -- Delete a todo
   procedure Delete_Todo (ID : Integer) is
   begin
      Execute (DB, "DELETE FROM todos WHERE id = ?", Params => (1 => +ID));
      Commit (DB);
   end Delete_Todo;
end Todo;
```

---

### **E. `src/main.adb` (Main Program)**

```ada
with Todo;
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;

procedure Main is
   Todo1 : Todo.Todo_Item := (
      ID => 1,
      Title => To_Unbounded_String ("Learn Ada"),
      Description => To_Unbounded_String ("Study Ada programming language"),
      Completed => False
   );

   Todo2 : Todo.Todo_Item := (
      ID => 2,
      Title => To_Unbounded_String ("Build a Todo App"),
      Description => To_Unbounded_String ("Create a Todo application with SQLite"),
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

Below is a **Todo application** using **PostgreSQL and GNATCOLL.SQL**:

### **A. `src/main.adb` (PostgreSQL Version)**

```ada
with GNATCOLL.SQL.Exec;     use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Postgres;
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is
   -- Connect to PostgreSQL
   DB : Database_Connection :=
     GNATCOLL.SQL.Postgres.Setup (Database => "mydatabase", User => "myuser",
                                  Host => "localhost", Password => "mypassword").Build_Connection;
   R  : Forward_Cursor;
begin
   -- Create the todos table
   Execute (DB, "CREATE TABLE IF NOT EXISTS todos ("
              & " id SERIAL PRIMARY KEY,"
              & " title TEXT NOT NULL,"
              & " description TEXT,"
              & " completed BOOLEAN DEFAULT FALSE)");

   -- Insert a todo
   Execute (DB, "INSERT INTO todos (title, description, completed) VALUES ('Learn Ada', 'Study Ada programming language', FALSE)");
   Commit (DB);

   -- Select all todos
   R.Fetch (DB, "SELECT id, title, description, completed FROM todos");
   Put_Line ("Todo List:");
   while R.Has_Row loop
      Put_Line ("ID: " & Integer'Image (R.Integer_Value (0)) &
               ", Title: " & R.Value (1) &
               ", Description: " & R.Value (2) &
               ", Completed: " & Boolean'Image (R.Boolean_Value (3)));
      R.Next;
   end loop;

   -- Update a todo
   Execute (DB, "UPDATE todos SET completed = TRUE WHERE id = 1");

   -- Delete a todo
   Execute (DB, "DELETE FROM todos WHERE id = 1");
   Commit (DB);

   Free (DB);  -- closes the connection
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

- [**GNATCOLL.SQL (gnatcoll-db)**](https://github.com/AdaCore/gnatcoll-db): SQLite and PostgreSQL access from Ada.
- [**Ada Database Objects (ADO)**](https://github.com/stcarrez/ada-ado): MySQL/MariaDB, SQLite, PostgreSQL and ORM.
- [**Matreshka**](https://github.com/reznikmm/matreshka): includes SQL drivers (Oracle, PostgreSQL, MySQL, SQLite, Firebird).
- [**unixODBC**](https://www.unixodbc.org/): ODBC driver manager for Unix-like systems.
- [**SQLite Official Documentation**](https://www.sqlite.org/docs.html): SQLite documentation.
- [**PostgreSQL Official Documentation**](https://www.postgresql.org/docs/): PostgreSQL documentation.
- [**MySQL Official Documentation**](https://dev.mysql.com/doc/): MySQL documentation.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!