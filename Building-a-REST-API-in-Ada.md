# Building a REST API in Ada

Ada is not only a language for **safety-critical and embedded systems** but also a **powerful and reliable** choice for **building REST APIs**. Its **strong typing, concurrency support, and robust error handling** make it ideal for creating **scalable, maintainable, and secure** web services. This guide will walk you through the process of building a **REST API in Ada** using modern libraries and frameworks.

---

## **1. Why Build a REST API in Ada?**

Ada offers several advantages for building REST APIs:

- **Safety and Reliability**: Strong typing and compile-time checks reduce runtime errors.
- **Concurrency**: Built-in support for **tasks** and **synchronization** enables efficient handling of multiple requests.
- **Maintainability**: Ada’s **readable syntax** and **modular design** make it easier to maintain and extend APIs over time.
- **Performance**: Ada’s **efficient execution** and **low-level control** ensure high performance.
- **Security**: Strong typing and **controlled access** to data help prevent common vulnerabilities (e.g., SQL injection, buffer overflows).

---

## **2. Available Libraries and Frameworks**

Ada has several libraries and frameworks for building REST APIs. Below is a comparison of the most popular options:


| **Library/Framework**                                                     | **Description**                                                                     | **License** | **GitHub Repository**                                                   | **Key Features**                                      |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------- | ----------------------------------------------------------------------- | ----------------------------------------------------- |
| [**AWA (Ada Web Application)**](https://github.com/stcarrez/ada-awa) | Full web application framework (users, permissions, ORM) built on AWS, ASF and ADO. | Apache-2.0 | [stcarrez/ada-awa](https://github.com/stcarrez/ada-awa) | Large framework; more than a plain REST API needs. |
| [**Ada Server Faces (ASF)**](https://github.com/stcarrez/ada-asf) | **Model-View-Controller (MVC)** framework for Ada, similar to **JavaServer Faces**. | Apache-2.0 | [stcarrez/ada-asf](https://github.com/stcarrez/ada-asf) | MVC architecture, templating, REST support. |
| [**AWS (Ada Web Server)**](https://github.com/AdaCore/aws)                | **Mature web server framework** with support for REST, SOAP, and dynamic content.   | GPL         | [Adacore/aws](https://github.com/AdaCore/aws)                           | Modular, extensible, supports CGI, FastCGI, and REST. |
| **AWS.Client** (part of AWS) | **HTTP client** included in AWS, useful for testing APIs. | GPL-3.0 + runtime exception | [AdaCore/aws](https://github.com/AdaCore/aws) | GET/POST/PUT/DELETE, HTTPS. |


---

## **3. Setting Up Your Environment**

### **A. Prerequisites**

Before you begin, ensure you have the following installed:

1. [**GNAT**](Setting-Up-Ada-with-GNAT) (Ada compiler).
2. [**Alire**](Using-Alire:-Ada%E2%80%99s-Package-Manager) (Ada package manager).
3. **A text editor or IDE** (e.g., VSCode with the [Ada extension](Ada-in-VSCode:-Extensions-and-Setup), GNAT Studio).

### **B. Installing AWS (Recommended for REST APIs)**

AWS (Ada Web Server) is a **mature, widely used** web server library for Ada. Install it using **Alire**:

```bash
alr with aws
```

This will fetch AWS and its dependencies.

---

## **4. Creating a Simple REST API with AWS**

### **A. Project Setup**

1. **Create a new Alire project:**
  ```bash
   alr new ada_rest_api --bin
   cd ada_rest_api
  ```
2. **Add AWS as a dependency:**
  ```bash
  alr with aws
  ```
3. **Check your `alire.toml` file**; `alr with` added the dependency:
  ```toml
  name = "ada_rest_api"
  description = "A simple REST API in Ada"
  version = "0.1.0-dev"
  authors = ["Your Name"]

  [[depends-on]]
  aws = "*"
  ```

---

### **B. Basic AWS Server**

Create a file named `src/server.adb` with the following content to start a **basic HTTP server**:

```ada
with AWS.Response;
with AWS.Status;

package Handlers is
   -- AWS calls one callback for every request
   function Router (Request : AWS.Status.Data) return AWS.Response.Data;
end Handlers;

with AWS.MIME;
with AWS.Messages;

package body Handlers is
   use type AWS.Status.Request_Method;

   -- Handler for the root route
   function Root_Handler return AWS.Response.Data is
     (AWS.Response.Build (AWS.MIME.Text_Plain, "Hello from Ada REST API!"));

   -- Handler for a GET request
   function Get_Handler return AWS.Response.Data is
     (AWS.Response.Build (AWS.MIME.Text_Plain, "This is a GET request."));

   -- Handler for a POST request
   function Post_Handler return AWS.Response.Data is
     (AWS.Response.Build (AWS.MIME.Text_Plain, "This is a POST request."));

   -- Map routes to handlers
   function Router (Request : AWS.Status.Data) return AWS.Response.Data is
      URI    : constant String := AWS.Status.URI (Request);
      Method : constant AWS.Status.Request_Method := AWS.Status.Method (Request);
   begin
      if URI = "/" then
         return Root_Handler;
      elsif URI = "/get" and then Method = AWS.Status.GET then
         return Get_Handler;
      elsif URI = "/post" and then Method = AWS.Status.POST then
         return Post_Handler;
      else
         return AWS.Response.Acknowledge (AWS.Messages.S404, "Not found");
      end if;
   end Router;
end Handlers;

with AWS.Server;
with Handlers;

procedure Server is
   Web_Server : AWS.Server.HTTP;
begin
   -- Start the server on port 8080
   AWS.Server.Start (Web_Server,
                     Name     => "Ada REST API",
                     Callback => Handlers.Router'Access,
                     Port     => 8080);

   -- Serve until the process is stopped (Ctrl+C)
   AWS.Server.Wait (AWS.Server.Forever);
end Server;
```

---

### **C. Build and Run the Server**

1. **Build the project:**
  ```bash
   alr build
  ```
2. **Run the server:**
  ```bash
   alr run
  ```
3. **Test the API:**
  - Open a browser or use `curl` to test the endpoints:

---

## **5. Handling HTTP Methods**

AWS hands every request to your callback; `AWS.Status.Method` tells you the **HTTP method** (GET, POST, PUT, DELETE, etc.). Below are examples of handlers for each method.

### **A. GET Request**

```ada
function Get_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
begin
   return AWS.Response.Build (AWS.MIME.Text_Plain, "GET request received.");
end Get_Handler;
```

### **B. POST Request**

```ada
function Post_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
   -- ("body" is a reserved word in Ada, so it cannot be a variable name)
   Payload : constant String :=
     Ada.Strings.Unbounded.To_String (AWS.Status.Binary_Data (Request));
begin
   return AWS.Response.Build (AWS.MIME.Text_Plain, "POST request received. Body: " & Payload);
end Post_Handler;
```

### **C. PUT Request**

```ada
function Put_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
begin
   return AWS.Response.Build (AWS.MIME.Text_Plain, "PUT request received.");
end Put_Handler;
```

### **D. DELETE Request**

```ada
function Delete_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
begin
   return AWS.Response.Build (AWS.MIME.Text_Plain, "DELETE request received.");
end Delete_Handler;
```

### **E. Mapping Methods to Routes**

```ada
-- AWS has no per-method route table: dispatch on the method in the callback
case AWS.Status.Method (Request) is
   when AWS.Status.GET    => return Get_Handler (Request);
   when AWS.Status.POST   => return Post_Handler (Request);
   when AWS.Status.PUT    => return Put_Handler (Request);
   when AWS.Status.DELETE => return Delete_Handler (Request);
   when others            => return AWS.Response.Acknowledge (AWS.Messages.S405);
end case;
```

---

## **6. Working with JSON**

**GNATCOLL.JSON** (part of AdaCore's GNATCOLL) provides **JSON serialization and deserialization**.

### **A. Add GNATCOLL to Your Project**

```bash
alr with gnatcoll
```

### **B. JSON Serialization**

Define a type and serialize it to JSON:

```ada
with AWS.Response;
with AWS.Status;

package User_API is
   function User_Handler (Request : AWS.Status.Data) return AWS.Response.Data;
end User_API;

with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with AWS.MIME;
with GNATCOLL.JSON;         use GNATCOLL.JSON;

package body User_API is

   -- Define a record to represent a user
   type User is record
      ID    : Integer;
      Name  : Unbounded_String;
      Email : Unbounded_String;
   end record;

   -- Serialize a User to JSON
   function To_JSON (U : User) return JSON_Value is
      Obj : constant JSON_Value := Create_Object;
   begin
      Obj.Set_Field ("id", U.ID);
      Obj.Set_Field ("name", U.Name);
      Obj.Set_Field ("email", U.Email);
      return Obj;
   end To_JSON;

   function User_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
      pragma Unreferenced (Request);
      My_User : constant User :=
        (ID    => 1,
         Name  => To_Unbounded_String ("Alice"),
         Email => To_Unbounded_String ("alice@example.com"));
   begin
      return AWS.Response.Build (AWS.MIME.Application_JSON, String'(Write (To_JSON (My_User))));
   end User_Handler;
end User_API;
```

### **C. JSON Deserialization**

Parse a JSON payload from a POST request:

```ada
function Create_User_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
   use GNATCOLL.JSON;
   JSON : constant JSON_Value :=
     Read (Ada.Strings.Unbounded.To_String (AWS.Status.Binary_Data (Request)));
   Name : constant String := Get (JSON, "name");
begin
   -- Process the user (e.g., save to a database)
   return AWS.Response.Build (AWS.MIME.Text_Plain, "User created: " & Name);
end Create_User_Handler;
```

---

## **7. Routing and Middleware**

### **A. Dynamic Routing**

AWS has no route templates such as `/users/<id>`; read the parameter from the URI and use `AWS.Services.Dispatchers.URI` to route by prefix or regular expression:

```ada
-- AWS passes the whole URI; extract the path parameter yourself
function User_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
   URI     : constant String := AWS.Status.URI (Request);  -- e.g. "/users/42"
   Prefix  : constant String := "/users/";
   User_ID : constant String := URI (URI'First + Prefix'Length .. URI'Last);
begin
   return AWS.Response.Build (AWS.MIME.Text_Plain, "User ID: " & User_ID);
end User_Handler;

-- Route every URI below /users/ to this handler (AWS.Services.Dispatchers.URI)
AWS.Services.Dispatchers.URI.Register_Regexp (Dispatcher, "^/users/[^/]+$", User_Handler'Access);
```

### **B. Middleware**

AWS has no middleware chain, but a callback that wraps another callback can **intercept and process requests** before they reach your handlers. For example, a **logging wrapper**:

```ada
-- AWS has no middleware chain: wrap the real callback in another one
function Logging_Middleware (Request : AWS.Status.Data) return AWS.Response.Data is
begin
   -- Log the request
   Put_Line ("Request: " & AWS.Status.Method (Request) & " " & AWS.Status.URI (Request));

   -- Call the next handler
   return Handlers.Router (Request);
end Logging_Middleware;

-- Use the wrapper as the server callback
AWS.Server.Start (Web_Server, "Ada REST API", Logging_Middleware'Access, Port => 8080);
```

---

## **8. Database Integration**

Ada has several libraries for **database access**. Below are examples of integrating **SQLite** and **PostgreSQL** with your REST API.

### **A. SQLite with Ada**

Use **GNATCOLL.SQL** with its SQLite backend to interact with SQLite databases.

1. **Add SQLite to your project:**
  ```bash
  alr with gnatcoll_sqlite
  ```
2. **Example: SQLite Database Handler**
  ```ada
  with GNATCOLL.SQL.Exec; use GNATCOLL.SQL.Exec;
  with GNATCOLL.SQL.Sqlite;
  with Ada.Text_IO;       use Ada.Text_IO;
  with AWS.MIME;
  with AWS.Response;
  with AWS.Status;

  function Get_Users_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
     pragma Unreferenced (Request);
     -- Open the database
     DB : Database_Connection :=
       GNATCOLL.SQL.Sqlite.Setup ("/path/to/database.db").Build_Connection;
     R  : Forward_Cursor;
  begin
     -- Execute a query
     R.Fetch (DB, "SELECT id FROM users");

     -- Process the results
     while R.Has_Row loop
        Put_Line ("User ID: " & Integer'Image (R.Integer_Value (0)));
        R.Next;
     end loop;

     -- Close the database
     Free (DB);

     return AWS.Response.Build (AWS.MIME.Text_Plain, "Users retrieved.");
  end Get_Users_Handler;
  ```

### **B. PostgreSQL with Ada**

Use **GNATCOLL.SQL** with its PostgreSQL backend to interact with PostgreSQL databases.

1. **Add PostgreSQL to your project:**
  ```bash
  alr with gnatcoll_postgres
  ```
2. **Example: PostgreSQL Database Handler**
  ```ada
  with GNATCOLL.SQL.Exec; use GNATCOLL.SQL.Exec;
  with GNATCOLL.SQL.Postgres;
  with Ada.Text_IO;       use Ada.Text_IO;
  with AWS.MIME;
  with AWS.Response;
  with AWS.Status;

  function Get_Users_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
     pragma Unreferenced (Request);
     -- Connect to the database
     DB : Database_Connection :=
       GNATCOLL.SQL.Postgres.Setup (Database => "mydb", User => "myuser",
                                    Host => "localhost", Password => "mypassword").Build_Connection;
     R  : Forward_Cursor;
  begin
     -- Execute a query
     R.Fetch (DB, "SELECT id FROM users");

     -- Process the results
     while R.Has_Row loop
        Put_Line ("User ID: " & Integer'Image (R.Integer_Value (0)));
        R.Next;
     end loop;

     -- Close the connection
     Free (DB);

     return AWS.Response.Build (AWS.MIME.Text_Plain, "Users retrieved.");
  end Get_Users_Handler;
  ```

---

## **9. Authentication and Authorization**

### **A. Basic Authentication**

Use **HTTP Basic Authentication** to secure your API endpoints:

```ada
-- Wrap the real callback: only authenticated requests get through
function Auth_Middleware (Request : AWS.Status.Data) return AWS.Response.Data is
begin
   -- AWS decodes the "Authorization: Basic ..." header for you
   if AWS.Status.Authorization_Name (Request) = "username"
     and then AWS.Status.Authorization_Password (Request) = "password"
   then
      return Handlers.Router (Request);
   else
      return AWS.Response.Authenticate ("My API", AWS.Response.Basic);  -- 401
   end if;
end Auth_Middleware;

-- Use the wrapper as the server callback
AWS.Server.Start (Web_Server, "Ada REST API", Auth_Middleware'Access, Port => 8080);
```

### **B. JWT Authentication**

For **JWT (JSON Web Token) authentication**, use the [**jwt**](https://github.com/reznikmm/jwt) crate (HS256/RS256, based on Matreshka).

1. **Add JWT to your project:**
  ```bash
  alr with jwt
  ```
2. **Example: JWT Authentication Middleware**
  ```ada
  with Ada.Streams;
  with League.Strings;
  with JWS;  -- from the "jwt" crate
  with AWS.Messages;
  with AWS.Response;
  with AWS.Status;
  with Handlers;

  function JWT_Middleware (Request : AWS.Status.Data) return AWS.Response.Data is
     Header : constant String := AWS.Status.Header (Request).Get ("Authorization");
     Prefix : constant String := "Bearer ";
     Secret : constant Ada.Streams.Stream_Element_Array := (6, 5, 4, 3, 2, 1);
     --  (use a long random secret in real code)
     Signature : JWS.JSON_Web_Signature;
     Valid     : Boolean;
  begin
     if Header'Length <= Prefix'Length
       or else Header (Header'First .. Header'First + Prefix'Length - 1) /= Prefix
     then
        return AWS.Response.Acknowledge (AWS.Messages.S401, "Token required.");
     end if;

     -- Verify the token (HS256)
     Signature.Validate_Compact_Serialization
       (Value  => League.Strings.From_UTF_8_String
                    (Header (Header'First + Prefix'Length .. Header'Last)),
        Secret => Secret,
        Valid  => Valid);

     if Valid then
        return Handlers.Router (Request);
     else
        return AWS.Response.Acknowledge (AWS.Messages.S401, "Invalid token.");
     end if;
  end JWT_Middleware;
  ```

---

## **10. Testing Your REST API**

### **A. Manual Testing with `curl`**

Use `curl` to test your API endpoints:

```bash
# GET request
curl http://localhost:8080/users

# POST request with JSON body
curl -X POST http://localhost:8080/users -H "Content-Type: application/json" -d '{"name": "Alice", "email": "alice@example.com"}'

# PUT request
curl -X PUT http://localhost:8080/users/1 -H "Content-Type: application/json" -d '{"name": "Bob"}'

# DELETE request
curl -X DELETE http://localhost:8080/users/1
```

### **B. Automated Testing with AWS.Client**

Use **AWS.Client** to write **automated tests** for your API.

1. **No extra dependency is needed:**
  ```bash
  # AWS.Client is part of AWS itself: nothing extra to add
  ```
2. **Example: Automated Test for GET Endpoint**
  ```ada
  with Ada.Text_IO; use Ada.Text_IO;
  with AWS.Client;
  with AWS.Messages;
  with AWS.Response;

  procedure Test_API is
     use type AWS.Messages.Status_Code;
     Response : AWS.Response.Data;
  begin
     -- Send a GET request
     Response := AWS.Client.Get (URL => "http://localhost:8080/users");

     -- Check the response
     if AWS.Response.Status_Code (Response) = AWS.Messages.S200 then
        Put_Line ("Test passed: " & AWS.Response.Message_Body (Response));
     else
        Put_Line ("Test failed: " & AWS.Messages.Image (AWS.Response.Status_Code (Response)));
     end if;
  end Test_API;
  ```

---

## **11. Deploying Your REST API**

### **A. Dockerizing Your Ada REST API**

1. **Create a `Dockerfile`:**
  ```dockerfile
  # Debian ships GNAT, gprbuild and Alire (there is no official "alire/alire" image)
  FROM debian:trixie
  RUN apt-get update && apt-get install -y --no-install-recommends \
        alire gnat gprbuild git ca-certificates && rm -rf /var/lib/apt/lists/*

  # Copy the project files
  COPY . /app
  WORKDIR /app

  # Build the project
  RUN alr --non-interactive build

  # Expose the port
  EXPOSE 8080

  # Run the server
  CMD ["alr", "--non-interactive", "run"]
  ```
2. **Build and run the Docker image:**
  ```bash
   docker build -t ada-rest-api .
   docker run -p 8080:8080 ada-rest-api
  ```

### **B. Deploying to a Cloud Provider**

#### **1. AWS Elastic Beanstalk**

1. **Install the AWS CLI** and configure it.
2. **Create an `ebextensions` directory** with a configuration file to install Alire and dependencies.
3. **Deploy using the AWS CLI:**
  ```bash
   eb init -p docker ada-rest-api
   eb create ada-rest-api-env
   eb deploy
  ```

#### **2. Heroku**

1. **Install the Heroku CLI**.
2. **Create a `heroku.yml` file:**
  ```yaml
   build:
     docker:
       web: Dockerfile
   run:
     web: alr run
  ```
3. **Deploy to Heroku:**
  ```bash
   heroku container:login
   heroku create
   heroku container:push web
   heroku container:release web
  ```

### **C. Using Nginx as a Reverse Proxy**

1. **Install Nginx:**
  ```bash
   sudo apt install nginx  # Linux (Debian/Ubuntu)
  ```
2. **Configure Nginx as a reverse proxy:**
  ```nginx
   server {
       listen 80;
       server_name yourdomain.com;
  
       location / {
           proxy_pass http://localhost:8080;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
  ```
3. **Restart Nginx:**
  ```bash
   sudo systemctl restart nginx
  ```

---

## **12. Complete Example: REST API for a Todo Application**

Below is a **complete example** of a **Todo REST API** built with AWS, GNATCOLL.SQL (SQLite) and GNATCOLL.JSON.

### **A. Project Structure**

```plaintext
ada_todo_api/
├── alire.toml
├── src/
│   ├── server.adb
│   ├── todo.adb
│   └── todo.ads
└── database.db
```

### **B. `alire.toml`**

```toml
name = "ada_todo_api"
description = "A Todo REST API in Ada"
version = "0.1.0-dev"
authors = ["Your Name"]

[[depends-on]]
aws = "*"
gnatcoll = "*"
gnatcoll_sqlite = "*"
```

### **C. `src/todo.ads` (Todo Type Definition)**

```ada
with Ada.Containers.Vectors;
with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with GNATCOLL.JSON;         use GNATCOLL.JSON;

package Todo is
   type Todo_Item is record
      ID          : Integer := 0;
      Title       : Unbounded_String;
      Description : Unbounded_String;
      Completed   : Boolean := False;
   end record;

   package Todo_Vectors is new Ada.Containers.Vectors (Positive, Todo_Item);
   subtype Todo_List is Todo_Vectors.Vector;

   -- JSON serialization/deserialization
   function To_JSON (Item : Todo_Item) return JSON_Value;
   function From_JSON (JSON : JSON_Value) return Todo_Item;

   -- Database operations
   procedure Initialize_Database;
   procedure Add_Todo (Item : Todo_Item);
   function Get_Todos return Todo_List;
   function Get_Todo (ID : Integer; Found : out Boolean) return Todo_Item;
   procedure Update_Todo (ID : Integer; Item : Todo_Item);
   procedure Delete_Todo (ID : Integer);
end Todo;
```

### **D. `src/todo.adb` (Todo Implementation)**

```ada
with GNATCOLL.SQL.Exec; use GNATCOLL.SQL.Exec;
with GNATCOLL.SQL.Sqlite;

package body Todo is

   DB : Database_Connection;

   function Row_To_Item (R : Forward_Cursor) return Todo_Item is
     (ID          => R.Integer_Value (0),
      Title       => To_Unbounded_String (R.Value (1)),
      Description => To_Unbounded_String (R.Value (2)),
      Completed   => R.Boolean_Value (3));

   -- Initialize the database
   procedure Initialize_Database is
   begin
      DB := GNATCOLL.SQL.Sqlite.Setup ("database.db").Build_Connection;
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
   function Get_Todos return Todo_List is
      R     : Forward_Cursor;
      Todos : Todo_List;
   begin
      R.Fetch (DB, "SELECT id, title, description, completed FROM todos");
      while R.Has_Row loop
         Todos.Append (Row_To_Item (R));
         R.Next;
      end loop;
      return Todos;
   end Get_Todos;

   -- Get one todo
   function Get_Todo (ID : Integer; Found : out Boolean) return Todo_Item is
      R : Forward_Cursor;
   begin
      R.Fetch (DB, "SELECT id, title, description, completed FROM todos WHERE id = ?",
               Params => (1 => +ID));
      Found := R.Has_Row;
      return (if Found then Row_To_Item (R) else (others => <>));
   end Get_Todo;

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

   -- JSON serialization
   function To_JSON (Item : Todo_Item) return JSON_Value is
      JSON : constant JSON_Value := Create_Object;
   begin
      JSON.Set_Field ("id", Item.ID);
      JSON.Set_Field ("title", Item.Title);
      JSON.Set_Field ("description", Item.Description);
      JSON.Set_Field ("completed", Item.Completed);
      return JSON;
   end To_JSON;

   -- JSON deserialization (missing fields get default values)
   function From_JSON (JSON : JSON_Value) return Todo_Item is
      Item : Todo_Item;
   begin
      if JSON.Has_Field ("id") then
         Item.ID := JSON.Get ("id");
      end if;
      if JSON.Has_Field ("title") then
         Item.Title := JSON.Get ("title");
      end if;
      if JSON.Has_Field ("description") then
         Item.Description := JSON.Get ("description");
      end if;
      if JSON.Has_Field ("completed") then
         Item.Completed := JSON.Get ("completed");
      end if;
      return Item;
   end From_JSON;
end Todo;
```

### **E. `src/server.adb` (REST API Server)**

```ada
with AWS.Response;
with AWS.Status;

package Todo_API is
   function Router (Request : AWS.Status.Data) return AWS.Response.Data;
end Todo_API;

with Ada.Strings.Unbounded; use Ada.Strings.Unbounded;
with AWS.MIME;
with AWS.Messages;
with GNATCOLL.JSON;         use GNATCOLL.JSON;
with Todo;                  use Todo;

package body Todo_API is
   use type AWS.Status.Request_Method;

   function JSON_Response
     (Value : JSON_Value; Status : AWS.Messages.Status_Code := AWS.Messages.S200)
      return AWS.Response.Data
   is (AWS.Response.Build (AWS.MIME.Application_JSON, String'(Write (Value)), Status));

   function Request_JSON (Request : AWS.Status.Data) return JSON_Value is
     (Read (To_String (AWS.Status.Binary_Data (Request))));

   -- Handler for GET /todos
   function Get_Todos_Handler return AWS.Response.Data is
      Arr : JSON_Array;
   begin
      for Item of Get_Todos loop
         Append (Arr, To_JSON (Item));
      end loop;
      return JSON_Response (Create (Arr));
   end Get_Todos_Handler;

   -- Handler for POST /todos
   function Create_Todo_Handler (Request : AWS.Status.Data) return AWS.Response.Data is
      Item : constant Todo_Item := From_JSON (Request_JSON (Request));
   begin
      Add_Todo (Item);
      return JSON_Response (To_JSON (Item), AWS.Messages.S201);
   end Create_Todo_Handler;

   -- Handler for GET /todos/<id>
   function Get_Todo_Handler (ID : Integer) return AWS.Response.Data is
      Found : Boolean;
      Item  : constant Todo_Item := Get_Todo (ID, Found);
   begin
      if Found then
         return JSON_Response (To_JSON (Item));
      else
         return AWS.Response.Acknowledge (AWS.Messages.S404, "Todo not found.");
      end if;
   end Get_Todo_Handler;

   -- Handler for PUT /todos/<id>
   function Update_Todo_Handler
     (Request : AWS.Status.Data; ID : Integer) return AWS.Response.Data
   is
      Item : constant Todo_Item := From_JSON (Request_JSON (Request));
   begin
      Update_Todo (ID, Item);
      return JSON_Response (To_JSON (Item));
   end Update_Todo_Handler;

   -- Handler for DELETE /todos/<id>
   function Delete_Todo_Handler (ID : Integer) return AWS.Response.Data is
   begin
      Delete_Todo (ID);
      return AWS.Response.Build (AWS.MIME.Text_Plain, "Todo deleted.");
   end Delete_Todo_Handler;

   -- Map routes
   function Router (Request : AWS.Status.Data) return AWS.Response.Data is
      URI    : constant String := AWS.Status.URI (Request);
      Method : constant AWS.Status.Request_Method := AWS.Status.Method (Request);
      Prefix : constant String := "/todos/";
   begin
      if URI = "/todos" then
         case Method is
            when AWS.Status.GET  => return Get_Todos_Handler;
            when AWS.Status.POST => return Create_Todo_Handler (Request);
            when others          => return AWS.Response.Acknowledge (AWS.Messages.S405);
         end case;

      elsif URI'Length > Prefix'Length
        and then URI (URI'First .. URI'First + Prefix'Length - 1) = Prefix
      then
         declare
            ID : constant Integer :=
              Integer'Value (URI (URI'First + Prefix'Length .. URI'Last));
         begin
            case Method is
               when AWS.Status.GET    => return Get_Todo_Handler (ID);
               when AWS.Status.PUT    => return Update_Todo_Handler (Request, ID);
               when AWS.Status.DELETE => return Delete_Todo_Handler (ID);
               when others            => return AWS.Response.Acknowledge (AWS.Messages.S405);
            end case;
         end;
      end if;

      return AWS.Response.Acknowledge (AWS.Messages.S404, "Not found.");
   exception
      when Constraint_Error | Invalid_JSON_Stream =>
         return AWS.Response.Acknowledge (AWS.Messages.S400, "Bad request.");
   end Router;
end Todo_API;

with AWS.Server;
with Todo;
with Todo_API;

procedure Server is
   Web_Server : AWS.Server.HTTP;
begin
   -- Initialize the database
   Todo.Initialize_Database;

   -- Start the server on port 8080
   AWS.Server.Start (Web_Server, "Todo API", Todo_API.Router'Access, Port => 8080);
   -- Serve until the process is stopped (Ctrl+C)
   AWS.Server.Wait (AWS.Server.Forever);
end Server;
```

---

## **13. Troubleshooting**


| **Issue**                   | **Solution**                                                                       |
| --------------------------- | ---------------------------------------------------------------------------------- |
| `Alire cannot find package` | Run `alr update` and ensure the package name is correct.                           |
| `AWS server fails to start` | Check for port conflicts or missing dependencies.                                  |
| `JSON parsing fails`        | Ensure the JSON payload is valid and matches the expected structure.               |
| `SQLite database not found` | Verify the database file path and permissions.                                     |
| `CORS issues`               | Add CORS headers to your responses with `AWS.Response.Set.Add_Header`.                            |
| `Docker build fails`        | Ensure the `Dockerfile` is correctly configured and all dependencies are included. |


---

## **14. Useful Resources**

- [**AWS (Ada Web Server)**](https://github.com/AdaCore/aws): web server and HTTP client library.
- [**GNATCOLL**](https://github.com/AdaCore/gnatcoll-core): includes GNATCOLL.JSON.
- [**gnatcoll-db**](https://github.com/AdaCore/gnatcoll-db): GNATCOLL.SQL for SQLite and PostgreSQL.
- [**jwt**](https://github.com/reznikmm/jwt): JSON Web Tokens for Ada.
- [**Alire**](https://alire.ada.dev/): Ada package manager.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcherSF/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcherSF/ada-language-guide) or open an issue!