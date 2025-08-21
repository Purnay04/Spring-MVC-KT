# Spring MVC Knowledge Transfer Session

## Table of Contents
1. [What is Spring MVC?](#what-is-spring-mvc)
2. [MVC Architecture Pattern](#mvc-architecture-pattern)
3. [Core Components Overview](#core-components-overview)
4. [Request Lifecycle](#request-lifecycle)
5. [Key Components Deep Dive](#key-components-deep-dive)
6. [Essential Annotations](#essential-annotations)
7. [Code Examples](#code-examples)
8. [Setup Instructions](#setup-instructions)
9. [Additional Resources](#additional-resources)

---

## What is Spring MVC?

Spring MVC is a web framework built on the **Model-View-Controller (MVC)** architectural pattern that provides:
- **Loosely coupled architecture** using ready-made components
- **Separation of concerns** (input logic, business logic, UI logic)
- **Flexible configuration** via annotations or XML
- **Integration** with the broader Spring ecosystem

### Key Point to Remember
> **Spring MVC handles only the presentation layer** - it's not responsible for business logic, which resides in separate service layers.

---

## MVC Architecture Pattern

### The Three Components:

1. **Model (M)** 📦
   - Encapsulates application data
   - Typically Plain Old Java Objects (POJOs)
   - Passed between Controller and View

2. **View (V)** 🖼️
   - Responsible for rendering Model data
   - Generates HTML for web browsers
   - Can be JSP, Thymeleaf, or JSON/XML for REST

3. **Controller (C)** 🎛️
   - Handles user requests
   - Creates appropriate Model
   - Determines which View to render

### Important Distinction
```
❌ Business Logic ≠ MVC Components
✅ Business Logic = Service Layer (separate from MVC)
```

---

## Core Components Overview

| Component | Purpose | Key Interface/Class |
|-----------|---------|-------------------|
| **DispatcherServlet** | Front controller - receives all requests | `DispatcherServlet` |
| **HandlerMapping** | Maps requests to controllers | `HandlerMapping` |
| **HandlerAdapter** | Invokes controller methods | `HandlerAdapter` |
| **Controller** | Processes requests and returns model/view | `@Controller` |
| **ViewResolver** | Resolves view names to actual views | `ViewResolver` |
| **View** | Renders the final response | `View` |

---

## Spring MVC Architecture

![Spring MVC Architecture](SMA.png "Spring MVC Architecture")

---

## Request Lifecycle

```
🌐 HTTP Request
    ↓
1️⃣ DispatcherServlet (receives request)
    ↓
2️⃣ HandlerMapping (finds controller)
    ↓
3️⃣ HandlerExecutionChain (interceptor chain)
    ↓
4️⃣ HandlerAdapter (calls controller method)
    ↓
5️⃣ Controller (processes request, returns ModelAndView)
    ↓
6️⃣ ViewResolver (resolves view name)
    ↓
7️⃣ View (renders response)
    ↓
🌐 HTTP Response
```

### Interceptor Execution Order:
- **preHandle()** → Controller → **postHandle()** → View Rendering → **afterCompletion()**

---

## Key Components Deep Dive

### 1. DispatcherServlet
- **Role**: Central dispatcher for all HTTP requests
- **Can have multiple instances** in one application (each with own namespace)
- **Configuration**: XML or Java-based

### 2. HandlerMapping
```java
// Core method
HandlerExecutionChain getHandler(HttpServletRequest request) throws Exception;
```
- Maps URLs to specific controllers
- Returns `HandlerExecutionChain` (controller + interceptors)

### 3. Interceptors
Similar to Servlet Filters but Spring-specific:
```java
public interface HandlerInterceptor {
    // Called before controller method
    boolean preHandle(HttpServletRequest request, 
                     HttpServletResponse response, 
                     Object handler) throws Exception;
    
    // Called after controller, before view rendering
    void postHandle(HttpServletRequest request, 
                   HttpServletResponse response, 
                   Object handler, 
                   ModelAndView modelAndView) throws Exception;
    
    // Called after complete request processing
    void afterCompletion(HttpServletRequest request, 
                        HttpServletResponse response, 
                        Object handler, 
                        Exception ex) throws Exception;
}
```

---

## Essential Annotations

### Core Controller Annotations
```java
@Controller                    // Marks class as MVC controller
@RestController               // @Controller + @ResponseBody (for REST APIs)
@RequestMapping("/api")       // Maps URL patterns to methods/classes
```

### HTTP Method Specific Mappings
```java
@GetMapping("/users")         // GET requests
@PostMapping("/users")        // POST requests  
@PutMapping("/users/{id}")    // PUT requests
@DeleteMapping("/users/{id}") // DELETE requests
```

### Parameter Binding
```java
@RequestParam("name") String name     // Query/form parameters: ?name=john
@PathVariable("id") Long id           // URL path variables: /users/{id}
@RequestBody User user                // Request body (JSON/XML)
@RequestHeader("Authorization") String auth // HTTP headers
```

### Response Handling
```java
@ResponseBody                 // Return value = response body
@ResponseStatus(HttpStatus.CREATED) // Set HTTP status code
@ModelAttribute              // Add data to model
```

---

## Code Examples

### 1. Basic Controller
```java
@Controller
@RequestMapping("/users")  // Base path for all methods
public class UserController {
    
    @Autowired
    private UserService userService;  // Injected service layer
    
    // GET /users - List all users
    @GetMapping
    public String listUsers(Model model) {
        List<User> users = userService.findAll();
        model.addAttribute("users", users);  // Add data to model
        return "users/list";  // Return view name (users/list.jsp)
    }
    
    // GET /users/{id} - Get specific user
    @GetMapping("/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        User user = userService.findById(id);
        model.addAttribute("user", user);
        return "users/detail";  // Return view name
    }
    
    // POST /users - Create new user
    @PostMapping
    public String createUser(@ModelAttribute User user) {
        userService.save(user);
        return "redirect:/users";  // Redirect after POST
    }
}
```

### 2. REST Controller
```java
@RestController  // @Controller + @ResponseBody
@RequestMapping("/api/users")
public class UserRestController {
    
    @Autowired
    private UserService userService;
    
    // GET /api/users - Returns JSON array
    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll();  // Automatically converted to JSON
    }
    
    // POST /api/users - Accepts JSON, returns JSON
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)  // Return 201 Created
    public User createUser(@RequestBody User user) {
        return userService.save(user);  // Request/response auto-converted
    }
    
    // GET /api/users/{id} - Returns single user as JSON
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
}
```

### 3. Configuration Class
```java
@Configuration
@EnableWebMvc  // Enable Spring MVC
@ComponentScan(basePackages = "com.example.controller")  // Scan for controllers
public class WebConfig implements WebMvcConfigurer {
    
    // Configure view resolver for JSP
    @Bean
    public InternalResourceViewResolver viewResolver() {
        InternalResourceViewResolver resolver = new InternalResourceViewResolver();
        resolver.setPrefix("/WEB-INF/views/");  // JSP location
        resolver.setSuffix(".jsp");             // JSP extension
        return resolver;
    }
    
    // Add interceptors
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LoggingInterceptor())
               .addPathPatterns("/users/**");  // Apply to specific paths
    }
}
```

### 4. JSP View with Model Data
```java
// Controller method
@GetMapping("/profile")
public String userProfile(@PathVariable Long id, Model model) {
    User user = userService.findById(id);
    List<String> hobbies = Arrays.asList("Reading", "Gaming", "Coding");
    
    model.addAttribute("user", user);           // Add user object
    model.addAttribute("hobbies", hobbies);     // Add list
    model.addAttribute("pageTitle", "User Profile"); // Add simple string
    model.addAttribute("isActive", true);       // Add boolean
    
    return "user/profile"; // Maps to /WEB-INF/views/user/profile.jsp
}
```

**Corresponding JSP file** (`/WEB-INF/views/user/profile.jsp`):
```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<html>
<head>
    <!-- Access model attributes using EL (Expression Language) -->
    <title>${pageTitle}</title>  
</head>
<body>
    <h1>User Profile</h1>
    
    <!-- Access user object properties -->
    <div class="user-info">
        <h2>Name: ${user.name}</h2>           <!-- user.getName() -->
        <p>Email: ${user.email}</p>           <!-- user.getEmail() -->
        <p>Age: ${user.age}</p>               <!-- user.getAge() -->
    </div>
    
    <!-- Conditional rendering using model boolean -->
    <c:if test="${isActive}">
        <span class="badge">Active User</span>
    </c:if>
    
    <!-- Iterate over list from model -->
    <h3>Hobbies:</h3>
    <ul>
        <c:forEach var="hobby" items="${hobbies}">
            <li>${hobby}</li>                  <!-- Display each hobby -->
        </c:forEach>
    </ul>
    
    <!-- Form that will post back to controller -->
    <form action="/users/${user.id}/update" method="post">
        <input type="text" name="name" value="${user.name}" />
        <input type="email" name="email" value="${user.email}" />
        <button type="submit">Update Profile</button>
    </form>
</body>
</html>
```

### 5. Custom Interceptor Implementation
```java
@Component  // Make it a Spring bean
public class LoggingInterceptor implements HandlerInterceptor {
    
    private static final Logger logger = LoggerFactory.getLogger(LoggingInterceptor.class);
    
    // Called BEFORE controller method execution
    @Override
    public boolean preHandle(HttpServletRequest request, 
                           HttpServletResponse response, 
                           Object handler) throws Exception {
        
        String requestURI = request.getRequestURI();
        String method = request.getMethod();
        String clientIP = request.getRemoteAddr();
        
        // Log incoming request details
        logger.info("=== INCOMING REQUEST ===");
        logger.info("URI: {} | Method: {} | Client IP: {}", requestURI, method, clientIP);
        logger.info("User-Agent: {}", request.getHeader("User-Agent"));
        logger.info("Session ID: {}", request.getSession().getId());
        
        // Add request start time to track performance
        request.setAttribute("startTime", System.currentTimeMillis());
        
        // Return true to continue with request processing
        // Return false to stop the request here
        return true;  
    }
    
    // Called AFTER controller method, BEFORE view rendering
    @Override
    public void postHandle(HttpServletRequest request, 
                          HttpServletResponse response, 
                          Object handler, 
                          ModelAndView modelAndView) throws Exception {
        
        // Log controller execution completion
        logger.info("=== CONTROLLER EXECUTED ===");
        
        if (modelAndView != null) {
            logger.info("View Name: {}", modelAndView.getViewName());
            logger.info("Model Attributes: {}", modelAndView.getModel().keySet());
            
            // Add common attributes to all views
            modelAndView.addObject("currentTime", new Date());
            modelAndView.addObject("serverName", request.getServerName());
        }
    }
    
    // Called AFTER complete request processing (after view rendering)
    @Override
    public void afterCompletion(HttpServletRequest request, 
                              HttpServletResponse response, 
                              Object handler, 
                              Exception ex) throws Exception {
        
        // Calculate total request processing time
        Long startTime = (Long) request.getAttribute("startTime");
        long endTime = System.currentTimeMillis();
        long executionTime = endTime - startTime;
        
        logger.info("=== REQUEST COMPLETED ===");
        logger.info("Status: {} | Execution Time: {} ms", response.getStatus(), executionTime);
        
        // Log any exceptions that occurred
        if (ex != null) {
            logger.error("Exception occurred during request processing: ", ex);
        }
        
        logger.info("========================\n");
    }
}
```

**Register the Interceptor in Configuration:**
```java
@Configuration
@EnableWebMvc
public class WebConfig implements WebMvcConfigurer {
    
    @Autowired
    private LoggingInterceptor loggingInterceptor;  // Inject our custom interceptor
    
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(loggingInterceptor)
                .addPathPatterns("/users/**", "/api/**")    // Apply to specific paths
                .excludePathPatterns("/public/**", "/static/**"); // Exclude static resources
        
        // You can add multiple interceptors with different patterns
        registry.addInterceptor(new SecurityInterceptor())
                .addPathPatterns("/admin/**")               // Only for admin paths
                .order(1);                                  // Set execution order
    }
}
```

**Sample Log Output:**
```
2024-01-15 10:30:15 INFO  LoggingInterceptor - === INCOMING REQUEST ===
2024-01-15 10:30:15 INFO  LoggingInterceptor - URI: /users/123 | Method: GET | Client IP: 127.0.0.1
2024-01-15 10:30:15 INFO  LoggingInterceptor - User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)...
2024-01-15 10:30:15 INFO  LoggingInterceptor - Session ID: A1B2C3D4E5F6
2024-01-15 10:30:15 INFO  LoggingInterceptor - === CONTROLLER EXECUTED ===
2024-01-15 10:30:15 INFO  LoggingInterceptor - View Name: user/profile
2024-01-15 10:30:15 INFO  LoggingInterceptor - Model Attributes: [user, hobbies, pageTitle, isActive]
2024-01-15 10:30:15 INFO  LoggingInterceptor - === REQUEST COMPLETED ===
2024-01-15 10:30:15 INFO  LoggingInterceptor - Status: 200 | Execution Time: 45 ms
2024-01-15 10:30:15 INFO  LoggingInterceptor - ========================
```

### 6. File Upload & Download Handling
```java
@RestController
@RequestMapping("/files")
public class FileController {
    
    private static final String UPLOAD_DIR = "uploads/";
    
    // File upload endpoint
    @PostMapping("/upload")
    public ResponseEntity<?> uploadFile(@RequestParam("file") MultipartFile file) {
        
        try {
            // Basic validation
            if (file.isEmpty()) {
                return ResponseEntity.badRequest().body("File is empty");
            }
            
            // Generate unique filename to avoid conflicts
            String originalFilename = file.getOriginalFilename();
            String fileExtension = originalFilename.substring(originalFilename.lastIndexOf("."));
            String uniqueFilename = UUID.randomUUID().toString() + fileExtension;
            
            // Create upload directory if needed
            Path uploadPath = Paths.get(UPLOAD_DIR);
            if (!Files.exists(uploadPath)) {
                Files.createDirectories(uploadPath);
            }
            
            // Save file to disk
            Path filePath = uploadPath.resolve(uniqueFilename);
            Files.copy(file.getInputStream(), filePath, StandardCopyOption.REPLACE_EXISTING);
            
            // Return success response
            Map<String, Object> response = Map.of(
                "success", true,
                "filename", uniqueFilename,
                "originalName", originalFilename,
                "size", file.getSize(),
                "downloadUrl", "/files/download/" + uniqueFilename
            );
            
            return ResponseEntity.ok(response);
            
        } catch (IOException e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Upload failed: " + e.getMessage());
        }
    }
    
    // File download endpoint
    @GetMapping("/download/{filename}")
    public ResponseEntity<Resource> downloadFile(@PathVariable String filename) {
        
        try {
            Path filePath = Paths.get(UPLOAD_DIR).resolve(filename).normalize();
            Resource resource = new UrlResource(filePath.toUri());
            
            if (!resource.exists()) {
                return ResponseEntity.notFound().build();
            }
            
            // Return file with appropriate headers
            return ResponseEntity.ok()
                    .contentType(MediaType.APPLICATION_OCTET_STREAM)  // Generic binary type
                    .header(HttpHeaders.CONTENT_DISPOSITION, 
                           "attachment; filename=\"" + resource.getFilename() + "\"")
                    .body(resource);
                    
        } catch (IOException e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).build();
        }
    }
}
```

**Configuration** (`application.properties`):
```properties
# File upload limits
spring.servlet.multipart.max-file-size=5MB      # Max individual file size
spring.servlet.multipart.max-request-size=20MB  # Max total request size
```

### 7. Exception Handling
```java
@ControllerAdvice  // Global exception handler
public class GlobalExceptionHandler {
    
    // Handle specific exception type
    @ExceptionHandler(UserNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ModelAndView handleUserNotFound(UserNotFoundException ex) {
        ModelAndView mav = new ModelAndView("error/404");
        mav.addObject("message", ex.getMessage());
        return mav;
    }
    
    // Handle validation errors for REST
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ResponseBody
    public Map<String, String> handleValidationErrors(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error -> 
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return errors;
    }
}
```

---

## Setup Instructions

### 1. Maven Dependencies
```xml
<dependencies>
    <!-- Spring Boot Starter Web (includes Spring MVC) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- For JSP views (optional) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-tomcat</artifactId>
    </dependency>
    
    <!-- JSP/JSTL support -->
    <dependency>
        <groupId>org.apache.tomcat.embed</groupId>
        <artifactId>tomcat-embed-jasper</artifactId>
    </dependency>
</dependencies>
```

### 2. Application Properties
```properties
# JSP configuration
spring.mvc.view.prefix=/WEB-INF/views/
spring.mvc.view.suffix=.jsp

# Server configuration
server.port=8080
server.servlet.context-path=/myapp
```

### 3. Main Application Class
```java
@SpringBootApplication  // @Configuration + @EnableAutoConfiguration + @ComponentScan
public class MyWebApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyWebApplication.class, args);
    }
}
```

---

## Key Takeaways

### ✅ Do's
- Use `@RestController` for REST APIs, `@Controller` for traditional web apps
- Separate business logic into `@Service` classes
- Use appropriate HTTP status codes with `@ResponseStatus`
- Implement global exception handling with `@ControllerAdvice`
- Use path variables for RESTful URLs: `/users/{id}`

### ❌ Don'ts
- Don't put business logic in controllers
- Don't forget to validate input data
- Don't return sensitive data in REST responses
- Don't use `@RequestMapping` when specific mappings (`@GetMapping`, etc.) are clearer

### 🔄 REST vs Traditional MVC
| Traditional MVC | REST API |
|----------------|----------|
| Returns view names | Returns data objects |
| Uses `@Controller` | Uses `@RestController` |
| Model + View | JSON/XML response |
| Server-side rendering | Client-side rendering |

---

## Additional Resources

### 📚 Official Documentation
- [Spring MVC Reference](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html)
- [Spring Boot Web Guide](https://spring.io/guides/gs/serving-web-content/)

### 📖 Detailed Articles & Tutorials
- [Spring MVC Complete Tutorial](https://www.baeldung.com/spring-mvc-tutorial)
- [Spring MVC Architecture Deep Dive](https://www.journaldev.com/2433/spring-mvc-example-tutorial)
- [Building REST APIs with Spring MVC](https://spring.io/guides/gs/rest-service/)

### 🛠️ Advanced Topics to Explore Next
- [Spring Security Integration](https://spring.io/guides/gs/securing-web/)
- [Data Validation with Bean Validation](https://www.baeldung.com/spring-boot-bean-validation)
- [Testing Spring MVC Controllers](https://www.baeldung.com/integration-testing-in-spring)
- [Spring MVC Performance Optimization](https://www.baeldung.com/spring-mvc-async)

### 🎯 Practice Projects
- [Building a REST API with Spring Boot](https://spring.io/guides/tutorials/rest/)
- [Thymeleaf + Spring MVC Tutorial](https://spring.io/guides/gs/serving-web-content/)

---

## Q&A Session Topics

Prepare for these common questions:
1. **Difference between @Controller and @RestController?**
2. **How does Spring MVC handle request mapping conflicts?**
3. **When to use @PathVariable vs @RequestParam?**
4. **How to handle file uploads in Spring MVC?**
5. **Best practices for exception handling?**
6. **How to implement custom interceptors?**

---

*This concludes our Spring MVC fundamentals session. For hands-on practice, start with creating simple controllers and gradually move to REST APIs!*