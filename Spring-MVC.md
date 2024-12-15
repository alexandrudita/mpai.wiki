#### 🌎 General info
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

#### 🍃 Thymeleaf

Thymeleaf is a modern server-side Java template engine used for web and standalone applications. It is designed to process and create HTML, XML, and text, while integrating seamlessly with Spring applications.

**Why Use Thymeleaf with Spring?**
* Seamless Integration: Works well with Spring MVC and Spring Boot.
* Natural Templating: Allows templates to be directly opened and viewed in a browser.
* Powerful Features: Supports iteration, conditionals, and dynamic attributes.
* Internationalization: Built-in support for i18n.
* Extensibility: Allows custom dialects for specialized needs.

##### 📑 Setting Up Thymeleaf in Spring Boot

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



