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
| [**AWA (Ada Web Application)**](https://github.com/Componolit/AWA)        | Modern web framework for Ada, inspired by **Ruby on Rails** and **Python Flask**.   | MIT         | [Componolit/AWA](https://github.com/Componolit/AWA)                     | Routing, middleware, JSON support, WebSockets.        |
| [**Ada Server Faces (ASF)**](https://github.com/Adacore/ada-server-faces) | **Model-View-Controller (MVC)** framework for Ada, similar to **JavaServer Faces**. | GPL         | [Adacore/ada-server-faces](https://github.com/Adacore/ada-server-faces) | MVC architecture, templating, REST support.           |
| [**AWS (Ada Web Server)**](https://github.com/AdaCore/aws)                | **Mature web server framework** with support for REST, SOAP, and dynamic content.   | GPL         | [Adacore/aws](https://github.com/AdaCore/aws)                           | Modular, extensible, supports CGI, FastCGI, and REST. |
| [**HAC (HTTP Ada Client)**](https://github.com/Componolit/HAC)            | **HTTP client library** for Ada, useful for testing APIs.                           | MIT         | [Componolit/HAC](https://github.com/Componolit/HAC)                     | Easy-to-use, supports HTTP/1.1, chunked responses.    |
| [**Ada REST**](https://github.com/BlakeMcBride/Ada_REST)                  | Lightweight **REST server** library.                                                | MIT         | [BlakeMcBride/Ada\_REST](https://github.com/BlakeMcBride/Ada_REST)      | Simple, minimal dependencies.                         |
| [**Alire: EWWW**](https://alire.ada.dev/crates/ewww)                      | **Embedded web server** for Ada.                                                    | MIT         | [Alire: EWWW](https://alire.ada.dev/crates/ewww)                        | Lightweight, suitable for embedded REST APIs.         |


---

## **3. Setting Up Your Environment**

### **A. Prerequisites**

Before you begin, ensure you have the following installed:

1. [**GNAT**](Setting-Up-Ada-with-GNAT) (Ada compiler).
2. [**Alire**](Using-Alire:-Ada%E2%80%99s-Package-Manager) (Ada package manager).
3. **A text editor or IDE** (e.g., VSCode with the [Ada extension](Ada-in-VSCode:-Extensions-and-Setup), GNAT Studio).

### **B. Installing AWA (Recommended for REST APIs)**

AWA is a **modern, easy-to-use** framework for building REST APIs in Ada. Install it using **Alire**:

```bash
alr with awa
```

This will fetch AWA and its dependencies.

---

## **4. Creating a Simple REST API with AWA**

### **A. Project Setup**

1. **Create a new Alire project:**
  ```bash
   alr new ada_rest_api --bin
   cd ada_rest_api
  ```
2. **Add AWA as a dependency:**
  ```bash
   alr with awa
  ```
3. **Update your `alire.toml` file** to include AWA:
  ```toml
   name = "ada_rest_api"
   description = "A simple REST API in Ada"
   version = "0.1.0-dev"
   authors = ["Your Name"]
  
   [[depends-on]]
   awa = "~2.0"
  ```

---

### **B. Basic AWA Server**

Create a file named `src/server.adb` with the following content to start a **basic HTTP server**:

```ada
with AWA.App;
with AWA.Responses;

procedure Server is
   use AWA;
   use AWA.Responses;

   -- Define a simple handler for the root route
   function Root_Handler (Request : Request'Class) return Response'Class is
   begin
      return OK ("Hello from Ada REST API!");
   end Root_Handler;

   -- Define a handler for a GET request
   function Get_Handler (Request : Request'Class) return Response'Class is
   begin
      return OK ("This is a GET request.");
   end Get_Handler;

   -- Define a handler for a POST request
   function Post_Handler (Request : Request'Class) return Response'Class is
   begin
      return OK ("This is a POST request.");
   end Post_Handler;

   -- Create the AWA application
   App : AWA.App.Application;
begin
   -- Map routes to handlers
   App.Map ("/", Root_Handler'Access);
   App.Map ("/get", Get_Handler'Access, Methods => (GET));
   App.Map ("/post", Post_Handler'Access, Methods => (POST));

   -- Start the server on port 8080
   App.Start (Port => 8080);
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

AWA supports all **HTTP methods** (GET, POST, PUT, DELETE, etc.). Below are examples of how to handle each method.

### **A. GET Request**

```ada
function Get_Handler (Request : Request'Class) return Response'Class is
begin
   return OK ("GET request received.");
end Get_Handler;
```

### **B. POST Request**

```ada
function Post_Handler (Request : Request'Class) return Response'Class is
   Body : constant String := Request.Body;
begin
   return OK ("POST request received. Body: " & Body);
end Post_Handler;
```

### **C. PUT Request**

```ada
function Put_Handler (Request : Request'Class) return Response'Class is
begin
   return OK ("PUT request received.");
end Put_Handler;
```

### **D. DELETE Request**

```ada
function Delete_Handler (Request : Request'Class) return Response'Class is
begin
   return OK ("DELETE request received.");
end Delete_Handler;
```

### **E. Mapping Methods to Routes**

```ada
App.Map ("/get", Get_Handler'Access, Methods => (GET));
App.Map ("/post", Post_Handler'Access, Methods => (POST));
App.Map ("/put", Put_Handler'Access, Methods => (PUT));
App.Map ("/delete", Delete_Handler'Access, Methods => (DELETE));
```

---

## **6. Working with JSON**

AWA includes built-in support for **JSON serialization and deserialization** using the [**JSON-Ada**](https://github.com/Componolit/JSON-Ada) library.

### **A. Add JSON-Ada to Your Project**

```bash
alr with json-ada
```

### **B. JSON Serialization**

Define a type and serialize it to JSON:

```ada
with JSON_Ada;
with AWA.Responses;

procedure Server is
   use JSON_Ada;
   use AWA.Responses;

   -- Define a record to represent a user
   type User is record
      ID      : Integer;
      Name    : String(1..50);
      Email   : String(1..100);
   end record;

   -- Serialize a User to JSON
   function User_Handler (Request : Request'Class) return Response'Class is
      My_User : User := (ID => 1, Name => "Alice", Email => "alice@example.com");
      JSON    : JSON_Value := To_JSON (My_User);
   begin
      return OK (JSON.Write);
   end User_Handler;

   App : AWA.App.Application;
begin
   App.Map ("/user", User_Handler'Access);
   App.Start (Port => 8080);
end Server;
```

### **C. JSON Deserialization**

Parse a JSON payload from a POST request:

```ada
function Create_User_Handler (Request : Request'Class) return Response'Class is
   use JSON_Ada;
   JSON : JSON_Value := Parse (Request.Body);
   User : User := From_JSON (JSON);
begin
   -- Process the user (e.g., save to a database)
   return OK ("User created: " & User.Name);
end Create_User_Handler;
```

---

## **7. Routing and Middleware**

### **A. Dynamic Routing**

AWA supports **dynamic routes** with path parameters:

```ada
function User_Handler (Request : Request'Class) return Response'Class is
   User_ID : constant String := Request.Path_Parameters.Get ("id");
begin
   return OK ("User ID: " & User_ID);
end User_Handler;

-- Map the dynamic route
App.Map ("/users/<id>", User_Handler'Access);
```

### **B. Middleware**

Middleware functions can **intercept and process requests** before they reach your handlers. For example, you can create a **logging middleware**:

```ada
function Logging_Middleware (Request : Request'Class; Next : Middleware Next) return Response'Class is
begin
   -- Log the request
   Put_Line ("Request: " & Request.Method & " " & Request.Path);
   
   -- Call the next middleware or handler
   return Next (Request);
end Logging_Middleware;

-- Add the middleware to the app
App.Use (Logging_Middleware'Access);
```

---

## **8. Database Integration**

Ada has several libraries for **database access**. Below are examples of integrating **SQLite** and **PostgreSQL** with your REST API.

### **A. SQLite with Ada**

Use the [**Ada SQLite**](https://github.com/Componolit/Ada-SQLite) library to interact with SQLite databases.

1. **Add SQLite to your project:**
  ```bash
   alr with sqlite-ada
  ```
2. **Example: SQLite Database Handler**
  ```ada
   with SQLite;
   with AWA.Responses;
  
   function Get_Users_Handler (Request : Request'Class) return Response'Class is
      DB     : SQLite.Database;
      Query  : SQLite.Query;
      Result : SQLite.Result_Set;
   begin
      -- Open the database
      DB.Open ("/path/to/database.db");
  
      -- Execute a query
      Query := DB.Prepare ("SELECT * FROM users");
      Result := Query.Execute;
  
      -- Process the results
      while Result.Has_Next loop
         Result.Next;
         -- Extract data from the result set
         Put_Line ("User ID: " & Integer'Image (Result.Column_Int (0)));
      end loop;
  
      -- Close the database
      DB.Close;
  
      return OK ("Users retrieved.");
   end Get_Users_Handler;
  ```

### **B. PostgreSQL with Ada**

Use the [**PostgreSQL Ada**](https://github.com/Componolit/PostgreSQL-Ada) library to interact with PostgreSQL databases.

1. **Add PostgreSQL to your project:**
  ```bash
   alr with postgres-ada
  ```
2. **Example: PostgreSQL Database Handler**
  ```ada
   with PostgreSQL;
   with AWA.Responses;
  
   function Get_Users_Handler (Request : Request'Class) return Response'Class is
      DB     : PostgreSQL.Database;
      Result : PostgreSQL.Result;
   begin
      -- Connect to the database
      DB.Connect (Host => "localhost", User => "myuser", Password => "mypassword", Database => "mydb");
  
      -- Execute a query
      Result := DB.Query ("SELECT * FROM users");
  
      -- Process the results
      while Result.Has_Next loop
         Result.Next;
         -- Extract data from the result set
         Put_Line ("User ID: " & Integer'Image (Result.Value_Int (0)));
      end loop;
  
      -- Close the connection
      DB.Disconnect;
  
      return OK ("Users retrieved.");
   end Get_Users_Handler;
  ```

---

## **9. Authentication and Authorization**

### **A. Basic Authentication**

Use **HTTP Basic Authentication** to secure your API endpoints:

```ada
function Auth_Middleware (Request : Request'Class; Next : Middleware Next) return Response'Class is
   use AWA.Headers;
   Auth_Header : constant String := Request.Get_Header ("Authorization");
begin
   if Auth_Header = "Basic " & Base64_Encode ("username:password") then
      return Next (Request);
   else
      return Unauthorized ("Authentication required.");
   end if;
end Auth_Middleware;

-- Add the middleware to the app
App.Use (Auth_Middleware'Access);
```

### **B. JWT Authentication**

For **JWT (JSON Web Token) authentication**, use the [**Ada JWT**](https://github.com/Componolit/Ada-JWT) library.

1. **Add JWT to your project:**
  ```bash
   alr with jwt-ada
  ```
2. **Example: JWT Authentication Middleware**
  ```ada
   with JWT;
   with AWA.Responses;
  
   function JWT_Middleware (Request : Request'Class; Next : Middleware Next) return Response'Class is
      use JWT;
      Token_Header : constant String := Request.Get_Header ("Authorization");
      Token        : constant String := Trim (Token_Header, "Bearer ");
      Payload      : JWT_Payload;
   begin
      if Token = "" then
         return Unauthorized ("Token required.");
      end if;
  
      -- Verify the token
      begin
         Payload := Decode (Token, "your-secret-key");
         return Next (Request);
      exception
         when others =>
            return Unauthorized ("Invalid token.");
      end;
   end JWT_Middleware;
  
   -- Add the middleware to the app
   App.Use (JWT_Middleware'Access);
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

### **B. Automated Testing with HAC**

Use the [**HAC (HTTP Ada Client)**](https://github.com/Componolit/HAC) library to write **automated tests** for your API.

1. **Add HAC to your project:**
  ```bash
   alr with hac
  ```
2. **Example: Automated Test for GET Endpoint**
  ```ada
   with HAC;
   with HAC.Client;
  
   procedure Test_API is
      use HAC;
      use HAC.Client;
  
      Client : HTTP_Client;
      Request : HTTP_Request := Create (URL => "http://localhost:8080/users");
      Response : HTTP_Response;
   begin
      -- Send a GET request
      Response := Client.Get (Request);
  
      -- Check the response
      if Response.Status_Code = 200 then
         Put_Line ("Test passed: " & Response.Body);
      else
         Put_Line ("Test failed: " & Integer'Image (Response.Status_Code));
      end if;
   end Test_API;
  ```

---

## **11. Deploying Your REST API**

### **A. Dockerizing Your Ada REST API**

1. **Create a `Dockerfile`:**
  ```dockerfile
   # Use the Alire Docker image
   FROM alire/alire:latest
  
   # Copy the project files
   COPY . /app
   WORKDIR /app
  
   # Build the project
   RUN alr build
  
   # Expose the port
   EXPOSE 8080
  
   # Run the server
   CMD ["alr", "run"]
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

Below is a **complete example** of a **Todo REST API** built with AWA, SQLite, and JSON-Ada.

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
awa = "~2.0"
json-ada = "~2.0"
sqlite-ada = "~1.0"
```

### **C. `src/todo.ads` (Todo Type Definition)**

```ada
with JSON_Ada;

package Todo is
   use JSON_Ada;

   type Todo_Item is record
      ID          : Integer;
      Title       : String(1..100);
      Description : String(1..500);
      Completed   : Boolean;
   end record;

   type Todo_Item_Access is access Todo_Item;

   -- JSON serialization/deserialization
   function To_JSON (Item : Todo_Item) return JSON_Value;
   function From_JSON (JSON : JSON_Value) return Todo_Item;

   -- Database operations
   procedure Initialize_Database;
   procedure Add_Todo (Item : Todo_Item);
   function Get_Todos return Todo_Item_Access;
   procedure Update_Todo (ID : Integer; Item : Todo_Item);
   procedure Delete_Todo (ID : Integer);
end Todo;
```

### **D. `src/todo.adb` (Todo Implementation)**

```ada
with SQLite;
with JSON_Ada;

package body Todo is
   use JSON_Ada;

   DB : SQLite.Database;

   -- Initialize the database
   procedure Initialize_Database is
   begin
      DB.Open ("database.db");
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
   function Get_Todos return Todo_Item_Access is
      Query   : SQLite.Query;
      Result  : SQLite.Result_Set;
      Todos   : Todo_Item_Access;
      Current : Todo_Item_Access;
   begin
      Query := DB.Prepare ("SELECT * FROM todos");
      Result := Query.Execute;

      while Result.Has_Next loop
         Result.Next;
         Current := new Todo_Item'(
            ID => Result.Column_Int (0),
            Title => Result.Column_Text (1),
            Description => Result.Column_Text (2),
            Completed => Result.Column_Bool (3)
         );
         Todos := Current;
         Current := Todos;
      end loop;

      return Todos;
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

   -- JSON serialization
   function To_JSON (Item : Todo_Item) return JSON_Value is
      JSON : JSON_Value := Create_Object;
   begin
      Set_Field (JSON, "id", Item.ID);
      Set_Field (JSON, "title", Item.Title);
      Set_Field (JSON, "description", Item.Description);
      Set_Field (JSON, "completed", Item.Completed);
      return JSON;
   end To_JSON;

   -- JSON deserialization
   function From_JSON (JSON : JSON_Value) return Todo_Item is
   begin
      return Todo_Item'(
         ID => Get_Field_Integer (JSON, "id"),
         Title => Get_Field_Text (JSON, "title"),
         Description => Get_Field_Text (JSON, "description"),
         Completed => Get_Field_Boolean (JSON, "completed")
      );
   end From_JSON;
end Todo;
```

### **E. `src/server.adb` (REST API Server)**

```ada
with AWA.App;
with AWA.Responses;
with AWA.Headers;
with Todo;
with JSON_Ada;

procedure Server is
   use AWA;
   use AWA.Responses;
   use AWA.Headers;
   use Todo;
   use JSON_Ada;

   -- Initialize the database
   procedure Initialize is
   begin
      Todo.Initialize_Database;
   end Initialize;

   -- Handler for GET /todos
   function Get_Todos_Handler (Request : Request'Class) return Response'Class is
      Todos : Todo_Item_Access := Get_Todos;
      JSON  : JSON_Value := Create_Array;
      Current : Todo_Item_Access := Todos;
   begin
      while Current /= null loop
         Append (JSON, To_JSON (Current.all));
         Current := Current.next;
      end loop;
      return OK (JSON.Write);
   end Get_Todos_Handler;

   -- Handler for POST /todos
   function Create_Todo_Handler (Request : Request'Class) return Response'Class is
      JSON : JSON_Value := Parse (Request.Body);
      Item : Todo_Item := From_JSON (JSON);
   begin
      Add_Todo (Item);
      return Created (To_JSON (Item).Write);
   end Create_Todo_Handler;

   -- Handler for GET /todos/<id>
   function Get_Todo_Handler (Request : Request'Class) return Response'Class is
      ID    : constant Integer := Integer'Value (Request.Path_Parameters.Get ("id"));
      Query : SQLite.Query;
      Result : SQLite.Result_Set;
      Item   : Todo_Item;
   begin
      Query := DB.Prepare ("SELECT * FROM todos WHERE id = ?");
      Query.Bind (1, ID);
      Result := Query.Execute;

      if Result.Has_Next then
         Result.Next;
         Item := Todo_Item'(
            ID => Result.Column_Int (0),
            Title => Result.Column_Text (1),
            Description => Result.Column_Text (2),
            Completed => Result.Column_Bool (3)
         );
         return OK (To_JSON (Item).Write);
      else
         return Not_Found ("Todo not found.");
      end if;
   end Get_Todo_Handler;

   -- Handler for PUT /todos/<id>
   function Update_Todo_Handler (Request : Request'Class) return Response'Class is
      ID    : constant Integer := Integer'Value (Request.Path_Parameters.Get ("id"));
      JSON  : JSON_Value := Parse (Request.Body);
      Item  : Todo_Item := From_JSON (JSON);
   begin
      Update_Todo (ID, Item);
      return OK (To_JSON (Item).Write);
   end Update_Todo_Handler;

   -- Handler for DELETE /todos/<id>
   function Delete_Todo_Handler (Request : Request'Class) return Response'Class is
      ID : constant Integer := Integer'Value (Request.Path_Parameters.Get ("id"));
   begin
      Delete_Todo (ID);
      return OK ("Todo deleted.");
   end Delete_Todo_Handler;

   -- Create the AWA application
   App : AWA.App.Application;
begin
   -- Initialize the database
   Initialize;

   -- Map routes
   App.Map ("/todos", Get_Todos_Handler'Access, Methods => (GET));
   App.Map ("/todos", Create_Todo_Handler'Access, Methods => (POST));
   App.Map ("/todos/<id>", Get_Todo_Handler'Access, Methods => (GET));
   App.Map ("/todos/<id>", Update_Todo_Handler'Access, Methods => (PUT));
   App.Map ("/todos/<id>", Delete_Todo_Handler'Access, Methods => (DELETE));

   -- Start the server on port 8080
   App.Start (Port => 8080);
end Server;
```

---

## **13. Troubleshooting**


| **Issue**                   | **Solution**                                                                       |
| --------------------------- | ---------------------------------------------------------------------------------- |
| `Alire cannot find package` | Run `alr update` and ensure the package name is correct.                           |
| `AWA server fails to start` | Check for port conflicts or missing dependencies.                                  |
| `JSON parsing fails`        | Ensure the JSON payload is valid and matches the expected structure.               |
| `SQLite database not found` | Verify the database file path and permissions.                                     |
| `CORS issues`               | Add CORS headers to your responses using `AWA.Headers`.                            |
| `Docker build fails`        | Ensure the `Dockerfile` is correctly configured and all dependencies are included. |


---

## **14. Useful Resources**

- [**AWA Documentation**](https://github.com/Componolit/AWA): Official AWA documentation and examples.
- [**JSON-Ada**](https://github.com/Componolit/JSON-Ada): JSON library for Ada.
- [**Ada SQLite**](https://github.com/Componolit/Ada-SQLite): SQLite library for Ada.
- [**HAC (HTTP Ada Client)**](https://github.com/Componolit/HAC): HTTP client library for testing.
- [**Ada REST**](https://github.com/BlakeMcBride/Ada_REST): Lightweight REST server library.
- [**Alire**](https://alire.ada.dev/): Ada package manager.
- [**Ada Language Guide Repository**](https://github.com/RobertBoettcher/ada-language-guide): Contribute or report issues.

---

## **Feedback and Contributions**

Found an issue or have suggestions for improving this guide? Contribute to the [Ada Language Guide repository](https://github.com/RobertBoettcher/ada-language-guide) or open an issue!