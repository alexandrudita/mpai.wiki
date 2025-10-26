<!-- hidden note: internal usage only -->
### ⁉️ General info
Spring MVC (Model-View-Controller) is a module of the Spring Framework designed to build robust, scalable, and maintainable web applications. It follows the Model-View-Controller design pattern to separate application concerns and streamline the development process.

##### 🖼️ Spring MVC components
![](https://github.com/alexandrudita/mpai/blob/main/resources/Spring%20MVC%20flow%20diagram.png)

**DispatcherServlet:**
* **Role:** Acts as the front controller, the central point for handling HTTP requests and responses in a Spring MVC application.
* **Responsibilities:**
  * Receives all incoming requests.
  * Delegates the requests to appropriate handlers (Controllers) based on mappings.
  * Interacts with other components (like HandlerMapping, ViewResolver) to process the request and render the response.

**HandlerMapping:**
* **Role:** Determines which controller should handle an incoming request based on URL patterns or other criteria.
* **Responsibilities:**
  * Maps the request to the appropriate handler (Controller method).
  * Supports annotations like @RequestMapping or newer ones like @GetMapping, @PostMapping, etc.
* **Configuration:** Spring provides several implementations, including RequestMappingHandlerMapping for annotated controllers.

**Controller**
* **Role:** Handles the business logic and processes the user requests.
* **Responsibilities:**
  * Accepts requests, processes them, and returns data to be displayed in the View
  * Interacts with the Model to fetch or update data.
  * Typically annotated with @Controller.

**Model**
* **Role:** Represents the application’s data and business logic.
* **Responsibilities:**
  * Encapsulates the application's data.
  * Shares data between the Controller and the View.
* **Implementation:**
  * Objects passed via the Model or ModelAndView classes in Spring MVC.

**ViewResolver**
* **Role:** Resolves the logical view name returned by the Controller into an actual view (e.g., a JSP file).
* **Responsibilities:**
  * Determines which View should be rendered based on the logical name.
  * Supports various view technologies like JSP, Thymeleaf, FreeMarker, etc.

**View**
* **Role:** Responsible for rendering the response to the user.
* **Responsibilities:**
  * Displays the data passed from the Controller in the desired format.
  * Can be implemented using JSP, Thymeleaf, or other view technologies.

**ExceptionResolver**
* **Role:** Handles exceptions that occur during request processing.
* **Responsibilities:**	Maps exceptions to specific error views or JSON responses.

### 🌐 HTTP protocol

HyperText Transfer Protocol (HTTP) is an application-layer protocol used for transmitting hypermedia documents, such as HTML. It forms the foundation of data communication on the World Wide Web, allowing clients (e.g., browsers) to communicate with servers
 
**Key Features**
* Request-Response Model: HTTP operates based on a request from a client and a response from a server.
* Stateless: Each request is independent; the server does not retain information about past requests unless explicitly managed (e.g., using cookies).
* Human-Readable: HTTP messages are easy to understand and debug.
* Supports Extensions: Protocol extensions, like HTTPS (secured HTTP), enhance its capabilities.

**HTTP Request**

A client sends a request to a server, consisting of:
* Request Line: Specifies the HTTP method, target URL, and protocol version (e.g., GET /index.html HTTP/1.1).
* Headers: Provide metadata about the request (e.g., User-Agent, Content-Type).
* Body (optional): Contains data for methods like POST or PUT.
```
GET /example HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
```
**HTTP Response**

The server responds to the client with:
* Status Line: Contains the protocol version, status code, and a reason phrase (e.g., HTTP/1.1 200 OK).
* Headers: Metadata about the response (e.g., Content-Type, Content-Length).
* Body (optional): The requested resource or data.
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 123
<html>
<body>Hello, World!</body>
</html>
```
**HTTP Methods**

Commonly used methods:
* GET: Retrieve data from the server.
* POST: Send data to the server for processing.
* PUT: Update or create a resource.
* DELETE: Remove a resource.
* HEAD: Fetch headers only, without the body.
* OPTIONS: Query the server for supported methods.

**HTTP Status Codes**

Servers indicate the result of a request with status codes:
* 1xx (Informational): Request received (e.g., 100 Continue).
* 2xx (Success): Request succeeded (e.g., 200 OK).
* 3xx (Redirection): Further action needed (e.g., 301 Moved permanently).
* 4xx (Client Error): Client-side issue (e.g., 404 Not Found).
* 5xx (Server Error): Server-side issue (e.g., 500 Internal Server Error).

**Versions of HTTP:**
* HTTP/1.0: Early version, supports only basic features.
* HTTP/1.1: Adds persistent connections, pipelining, and better caching.
* HTTP/2: Improves speed and efficiency with multiplexing and compression.
* HTTP/3: Uses QUIC, a protocol built on UDP, for faster and more secure communication.

**Securing HTTP: HTTPS**

HTTPS is an extension of HTTP that uses SSL/TLS to encrypt data between the client and server, ensuring privacy and data integrity.

**Why is HTTP Important?**

HTTP is the backbone of the web, enabling communication between millions of clients and servers worldwide. It is simple, extensible, and crucial for modern internet applications.

### 🍃 Thymeleaf

Thymeleaf is a modern server-side Java template engine used for web and standalone applications. It is designed to process and create HTML, XML, and text, while integrating seamlessly with Spring applications.

**Why Use Thymeleaf with Spring?**
* Seamless Integration: Works well with Spring MVC and Spring Boot.
* Natural Templating: Allows templates to be directly opened and viewed in a browser.
* Powerful Features: Supports iteration, conditionals, and dynamic attributes.
* Internationalization: Built-in support for i18n.
* Extensibility: Allows custom dialects for specialized needs.

#### 📑 Setting Up Thymeleaf in Spring Boot

1. Add the dependency in `pom.xml`:

```		
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

2. Spring Boot auto-configures Thymeleaf by default, so no additional setup is needed.
Basic Syntax
* Expressions:
  * `${}`: Access variables (e.g., `${name}`)
  * `#{}`: Message expressions for i18n
  * `*{}`: Selection expressions for forms
* Iteration:
```
<tr th:each="item : ${items}">
    <td th:text="${item.name}">Item Name</td>
</tr>
```
* Conditionals:
```
<span th:if="${isAdmin}">Admin Access</span>
<span th:unless="${isAdmin}">Guest Access</span>
```
Common Use Case: Passing Data to Thymeleaf
* In the Spring Controller:
```
@Controller
public class HomeController {
    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("message", "Welcome to Thymeleaf!");
        return "home";
    }
}
```
* In the `home.html` template:
`<h1 th:text="${message}">Default Message</h1>`

You can create custom dialects or use third-party extensions for advanced features like templating layouts or processing additional file types.
Thymeleaf is a versatile and intuitive template engine that makes it easy to develop dynamic web applications in Spring. With its simplicity and power, it’s a great choice for rendering views in a clean and maintainable manner.

### 🛠️ Spring Data

Spring Data is a project within the Spring Framework ecosystem that simplifies data access and management. It abstracts data persistence complexities and provides a unified programming model for interacting with different data stores (relational and non-relational).

**Key Features of Spring Data**
* Repository Abstraction - provides pre-defined interfaces like JpaRepository, CrudRepository, and PagingAndSortingRepository. Also, eliminates boilerplate code for common data operations (CRUD).
* Query Derivation - auto-generates queries based on method names, e.g., findByName(String name).
* Support for Multiple Data Stores - works with both relational databases (via JPA, JDBC) and NoSQL databases like MongoDB, Cassandra, and Redis.
* Pagination and Sorting - built-in support for paginated and sorted queries.
* Custom Queries - enables writing custom queries using JPQL, SQL, or query-by-example.
* Auditing - tracks creation and modification timestamps automatically.
* Integration with Spring Ecosystem - seamlessly integrates with Spring Boot for auto-configuration.
Repositories
* CrudRepository: Basic CRUD operations.
* JpaRepository: Extended repository for JPA with additional methods.
* PagingAndSortingRepository: Adds support for pagination and sorting.
```
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByLastName(String lastName);
    List<Student> findByAgeGreaterThan(int age);
}
```

Query Methods
* Derived Queries: Based on method names (findByName, countByAge).
* @Query Annotation: For custom JPQL or SQL queries.
* Query-by-Example: Dynamically constructs queries from object examples.

```
@Query("SELECT s FROM Student s WHERE s.age > :age")
List<Student> findStudentsOlderThan(@Param("age") int age);
```

**Integration with Spring Boot**

Spring Data integrates seamlessly with Spring Boot to simplify application setup.
Steps to Configure Spring Data JPA with Spring Boot
1. Dependencies: Add Spring Data JPA and database driver dependencies in pom.xml.
2. Database Configuration: Define database settings in application.properties.

```
spring.datasource.url=jdbc:mysql://localhost:3306/college
spring.datasource.username=root
spring.datasource.password=pass
spring.jpa.hibernate.ddl-auto=update
```
3. Entity Class: Define entity classes annotated with @Entity.
```
@Entity
public class Student {
    @Id
    @GeneratedValue
    private Long id;
    private String firstName;
    private String lastName;
    private int age;
}
```
4. Repository: Extend repository interfaces like JpaRepository.
5.Service and Controller: Implement business logic and expose endpoints.
Pagination and Sorting
Spring Data provides APIs for pagination and sorting.
Page<Student> students = studentRepository.findAll(PageRequest.of(0, 10, Sort.by("lastName")));
NoSQL Support
Spring Data supports NoSQL databases such as MongoDB, Redis, and Cassandra:
1.	Add MongoDB dependency:
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
2.	Use @Document instead of @Entity.
@Document
public class Student {
    @Id
    private String id;
    private String name;
    private int age;
}
3.	Repository code remains similar.

**Benefits of Spring Data**
* Reduced Boilerplate Code - automatically implements repository methods.
* Consistent APIs - unified programming model for multiple databases.
* Flexible Query Mechanisms - supports derived queries, custom queries, and query-by-example.
* Ease of Integration - works seamlessly with Spring Boot for rapid application development.
* Scalable and Extensible - handles both small and large-scale applications efficiently.

#### 🔥 Example Use Case: College Management System

A system to manage students, courses, and enrollments in a college. Having the following entities:
* Student: ID, name, age, email.
* Course: ID, name, description, credits.
* Enrollment: ID, student ID, course ID, grade.

Repository Examples
```
public interface CourseRepository extends JpaRepository<Course, Long> {
    List<Course> findByCredits(int credits);
}
```
Controller Example
```
@Controller
@RequestMapping("/students")
public class StudentController {
    @Autowired
    private StudentRepository studentRepository;
    @GetMapping
    public String getAllStudents(Model model) {
        List<Student> students = studentRepository.findAll();
        model.addAttribute("students", students);
       
        return "students";
    }
 
   @PostMapping
    public String addStudent(@ModelAttributes Student student) {
        studentRepository.save(student);
        return "redirect:/"
    }
}
```
Spring Data simplifies data persistence by providing a powerful abstraction for accessing databases. With features like repository support, query derivation, and seamless integration with Spring Boot, it accelerates development for both relational and NoSQL applications, making it an essential tool for building modern data-driven systems.



