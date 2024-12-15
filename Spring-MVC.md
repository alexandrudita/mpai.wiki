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



