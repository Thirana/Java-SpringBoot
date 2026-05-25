# 10 · DispatcherServlet & Request Lifecycle

---

## What is DispatcherServlet

DispatcherServlet is the single entry point for all HTTP requests in a Spring MVC application.
It is a Front Controller — every request, regardless of the URL, goes through this one servlet first.
It then delegates to the right components to handle the request.

Spring Boot auto-configures and registers the DispatcherServlet automatically when you add
`spring-boot-starter-web`. You never create or configure it manually.

```
All HTTP requests
       ↓
  DispatcherServlet        ← single entry point
       ↓
  delegates to the right handler
```

---

## Embedded Server — Where Requests Come From

Spring Boot ships with an embedded Tomcat server inside the `.jar`. There is no external
server to deploy to — the server starts with the application.

```
java -jar app.jar
       ↓
JVM starts
       ↓
Spring ApplicationContext is created
       ↓
Embedded Tomcat starts on port 8080 (default)
       ↓
DispatcherServlet is registered with Tomcat
       ↓
Application is ready to receive HTTP requests
```

The embedded server is what `spring-boot-starter-web` brings in. You can swap Tomcat
for Jetty or Undertow by excluding Tomcat and adding the alternative dependency —
but Tomcat is the default and works for almost all cases.

---

## The Key Components DispatcherServlet Works With

Before walking through the request lifecycle, these are the components involved:

**HandlerMapping**
Figures out which controller method should handle a given request.
Looks at the URL, HTTP method, headers, and parameters to find a match.

**HandlerAdapter**
Knows how to actually call the matched controller method.
Handles reading arguments (@RequestBody, @PathVariable etc.) and calling the method.

**MessageConverter**
Converts between Java objects and HTTP body content.
The most used one is `MappingJackson2HttpMessageConverter` which handles JSON.
When you return an object from a controller, this converts it to JSON.
When a request has a JSON body, this converts it to a Java object.

**ViewResolver**
Resolves view names to actual views (HTML templates etc.).
Not relevant for REST APIs — REST controllers return data directly, not view names.

**HandlerExceptionResolver**
Handles exceptions thrown during request processing.
This is what `@RestControllerAdvice` hooks into.

---

## The Full Request Lifecycle — Step by Step

```
1.  Client sends HTTP request
           ↓
2.  Embedded Tomcat receives the request
           ↓
3.  DispatcherServlet receives the request from Tomcat
           ↓
4.  DispatcherServlet asks HandlerMapping:
    "Which controller method handles GET /api/customers/123?"
           ↓
5.  HandlerMapping scans registered @RequestMapping annotations
    and returns the matching method + any interceptors
           ↓
6.  DispatcherServlet passes the match to HandlerAdapter
           ↓
7.  HandlerAdapter resolves method arguments:
    - reads @PathVariable from the URL
    - reads @RequestParam from query string
    - reads @RequestBody by calling MessageConverter to deserialise JSON → Java object
    - reads @RequestHeader from HTTP headers
           ↓
8.  HandlerAdapter calls the controller method with resolved arguments
           ↓
9.  Controller method executes:
    - calls service
    - service calls repository
    - repository queries DB
    - result flows back up to controller
           ↓
10. Controller returns a value (object or ResponseEntity)
           ↓
11. HandlerAdapter passes the return value to MessageConverter
    MessageConverter serialises Java object → JSON
           ↓
12. DispatcherServlet writes the JSON + HTTP status to the response
           ↓
13. Tomcat sends the HTTP response back to the client
```

If an exception is thrown at step 8, 9, or 10:

```
Exception thrown
       ↓
HandlerExceptionResolver is invoked
       ↓
@RestControllerAdvice @ExceptionHandler method handles it
       ↓
Error response is built and returned instead
```

---

## How MessageConverter Works

MessageConverter is what makes `@RequestBody` and `@ResponseBody` work.

Spring Boot auto-configures `MappingJackson2HttpMessageConverter` when Jackson is on
the classpath (it comes in via `spring-boot-starter-web` automatically).

**Deserialisation — incoming request body**

```
HTTP Request body (JSON string)
       ↓
MessageConverter reads Content-Type header → "application/json"
       ↓
Jackson deserialises JSON → Java object (your DTO class)
       ↓
Java object is passed to your controller method as @RequestBody argument
```

**Serialisation — outgoing response body**

```
Controller returns Java object
       ↓
MessageConverter reads Accept header from request → "application/json"
       ↓
Jackson serialises Java object → JSON string
       ↓
JSON is written to HTTP response body with Content-Type: application/json
```

You can customise Jackson behaviour globally by defining an `ObjectMapper` bean
in a `@Configuration` class — Spring Boot's auto-configuration backs off and uses yours.

```java
@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
        mapper.registerModule(new JavaTimeModule());
        mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        return mapper;
    }
}
```

---

## Interceptors — Cross-Cutting Logic on Requests

Interceptors sit between DispatcherServlet and the controller. They let you run logic
before and after every request without modifying controllers.

Common uses: logging, authentication checks, request timing, adding response headers.

```
Request
   ↓
DispatcherServlet
   ↓
Interceptor.preHandle()     ← runs before controller
   ↓
Controller method
   ↓
Interceptor.postHandle()    ← runs after controller, before response is written
   ↓
Response sent
   ↓
Interceptor.afterCompletion() ← runs after response is sent (cleanup)
```

```java
@Component
public class LoggingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) {
        System.out.println("Incoming: " + request.getMethod() + " " + request.getRequestURI());
        return true;  // return false to block the request and stop processing
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                                HttpServletResponse response,
                                Object handler, Exception ex) {
        System.out.println("Completed with status: " + response.getStatus());
    }
}

// Register the interceptor
@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final LoggingInterceptor loggingInterceptor;

    public WebConfig(LoggingInterceptor loggingInterceptor) {
        this.loggingInterceptor = loggingInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(loggingInterceptor)
                .addPathPatterns("/api/**");   // apply only to /api/* routes
    }
}
```

---

## Filter vs Interceptor

Both run logic around requests but at different levels.

|                        | Filter                                   | Interceptor                                |
| ---------------------- | ---------------------------------------- | ------------------------------------------ |
| Level                  | Servlet level (before DispatcherServlet) | Spring MVC level (after DispatcherServlet) |
| Defined in             | Java Servlet API                         | Spring MVC                                 |
| Access to Spring beans | Limited                                  | Full                                       |
| Use case               | Security, CORS, encoding                 | Logging, auth checks, request context      |
| Runs for               | All requests (including static files)    | Only requests handled by DispatcherServlet |

Spring Security uses Filters — it needs to intercept requests before DispatcherServlet
processes them. For application-level logic like logging, use Interceptors.

---

## Thread Model

Each HTTP request is handled on a separate thread from Tomcat's thread pool.

```
Request 1  →  Thread 1  →  CustomerController instance (singleton bean)
Request 2  →  Thread 2  →  CustomerController instance (same singleton bean)
Request 3  →  Thread 3  →  CustomerController instance (same singleton bean)
```

All requests share the same singleton beans. This is why singleton beans must be
stateless — if a bean holds state (instance variables that change per request),
multiple threads will overwrite each other's data.

```java
@RestController
public class CustomerController {

    // SAFE — final, set once, never changes
    private final CustomerService customerService;

    // UNSAFE — mutable instance variable, shared across all threads
    private Customer lastQueried;  // never do this in a controller or service
}
```

Keep all per-request data in local variables (inside methods). Local variables live
on the thread's own Stack — they are not shared between threads.
