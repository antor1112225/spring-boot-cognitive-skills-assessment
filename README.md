# Spring Boot Cognitive Skills Assessment

> **GitHub Repository URL:** https://github.com/antor1112225/spring-boot-cognitive-skills-assessment

**Topics:** Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API  
**Total:** 10 questions × 0.5 points = 5 points

---

## Q1. Framework Basics (Main Class)

### Errors Identified
1. **Missing `@SpringBootApplication` annotation:** `DemoApplication` is a plain Java class without `@SpringBootApplication` (which combines `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`). Without it, Spring Boot will not scan packages for beans (`@Controller`, `@Service`, `@Repository`, etc.) or trigger auto-configuration (such as starting the embedded Tomcat server).
2. **Missing imports:** `SpringApplication` and `SpringBootApplication` are not imported.
3. **Missing `args` parameter in `SpringApplication.run(...)`:** Standard Spring Boot entry points pass `args` (`SpringApplication.run(DemoApplication.class, args);`) so command-line arguments and runtime properties (e.g., `--server.port=8081`) are forwarded to the Spring environment.

### Why It Fails to Start as a Spring Boot Application
Because `@SpringBootApplication` is absent, no `@Configuration` class or `@EnableAutoConfiguration` metadata is present on the primary source class. `SpringApplication.run(DemoApplication.class)` cannot bootstrap auto-configuration, component scanning, or web server initialization—failing to launch a functional Spring Boot context (or throwing `ApplicationContextException` in a web app due to a missing `ServletWebServerFactory`).

### Corrected Code
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

### Errors Identified
1. **Misused `@Repository` annotation on `OrderService`:** `OrderService` belongs to the business/service layer and must be annotated with `@Service`, not `@Repository` (which is intended for persistence/DAO classes and enables persistence exception translation).
2. **Missing stereotype annotation on `OrderRepository`:** `OrderRepository` has no `@Repository` (or `@Component`) annotation and does not extend a Spring Data interface (e.g., `JpaRepository`), so Spring's IoC container never registers it as a bean.
3. **Why `OrderRepository` cannot be injected:** At startup, when Spring attempts to inject `@Autowired private OrderRepository orderRepository` into `OrderService`, no bean of type `OrderRepository` exists in the `ApplicationContext`, resulting in a `NoSuchBeanDefinitionException` (`UnsatisfiedDependencyException`).
4. **Missing imports & injection best practice:** `List`, `ArrayList`, `@Service`, `@Repository`, and `@Autowired` imports are missing, and constructor injection should be preferred over field injection.

### Corrected Code
```java
import org.springframework.stereotype.Repository;
import org.springframework.stereotype.Service;
import java.util.ArrayList;
import java.util.List;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

---

## Q3. Dependency Injection

### Runtime Error & Root Cause
- **Error:** `NullPointerException` during bean creation (wrapped in `BeanCreationException`).
- **Why it occurs:** During the Spring bean lifecycle, the Java constructor `public PaymentService()` runs **first** to instantiate the object. **Field injection** (`@Autowired private PaymentGateway gateway;`) happens **after** the constructor finishes. Because `gateway` is still `null` while `PaymentService()` is executing, calling `gateway.init()` immediately throws a `NullPointerException`.

### Two Ways to Fix It

#### Fix 1: Constructor Injection (Recommended)
```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

#### Fix 2: `@PostConstruct` Lifecycle Callback
```java
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    public PaymentService() {
        // Keep constructor free of dependency usage
    }

    @PostConstruct
    public void initialize() {
        gateway.init(); // Runs after @Autowired field injection completes
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

### Exception Thrown & Cause
- **Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException` / `BeanCreationException`) at application startup.
- **Cause:** Both `EmailNotifier` and `SmsNotifier` are annotated with `@Component` and implement `Notifier`, so Spring registers **two** beans of type `Notifier`. `AlertService`'s constructor asks for a single `Notifier` parameter without specifying which implementation to choose, so the IoC container fails due to ambiguity.

### Two Fixes

#### Fix 1: Use `@Qualifier` in the Constructor
```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

#### Fix 2: Mark One Default Implementation with `@Primary`
```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Primary
@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
```

---

## Q5. IoC: Bean Configuration

### IoC Violation
`ReportService.run()` manually instantiates `AppConfig` and calls `new AppConfig().dataSource()` directly, pulling its own dependency instead of letting the Spring IoC container inject the managed `DataSource` bean.

### Why This Creates Multiple Instances / Bypasses the Container
1. Calling `new AppConfig()` creates an ordinary, unmanaged Java object rather than using Spring's CGLIB-proxied `@Configuration` bean.
2. Spring's `@Bean` singleton interception is completely bypassed, so **every call** to `new AppConfig().dataSource()` allocates a brand-new `HikariDataSource` connection pool instead of reusing the container-managed singleton.
3. This causes severe connection/memory leaks, skips Spring's destruction lifecycle hooks (`close()` on shutdown), and prevents centralized configuration or test mocking.

### Corrected Code
```java
import org.springframework.stereotype.Service;
import javax.sql.DataSource;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // Use container-managed singleton dataSource
    }
}
```

---

## Q6. JPA: Entity Mapping

### Errors Identified
1. **Syntax error:** Missing semicolon (`;`) at the end of `private String email`.
2. **Missing `@Id` annotation (JPA error):** Every JPA `@Entity` must declare a primary key field annotated with `@Id` (commonly combined with `@GeneratedValue(strategy = GenerationType.IDENTITY)`). Without `@Id`, Hibernate/JPA fails at startup with `AnnotationException: Entity 'Student' has no identifier`.
3. **Missing getters and setters:** Standard getters and setters are required for accessing fields, Spring Data/MVC binding, and Jackson JSON serialization.
4. **Missing persistence imports:** `jakarta.persistence.*` (`Entity`, `Id`, `GeneratedValue`, `GenerationType`, `Column`, `Table`) imports are missing.

### Corrected Code
```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email", nullable = false, unique = true)
    private String email;

    public Student() {}

    public Student(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA: Repository

### Errors Identified
1. **`class` instead of `interface`:** A Spring Data JPA repository must be declared as an `interface`, not a `class`. Java does not allow a `class` to `extends` an interface (`JpaRepository`), and Spring Data generates the implementation proxy dynamically at runtime.
2. **Missing second generic type argument (`ID`):** `JpaRepository<T, ID>` requires **two** generic parameters: the entity type (`Student`) and the primary key type (`Long`), not just `JpaRepository<Student>`.
3. **Derived query method parameter mismatch:** `findByNameAndAge` specifies two properties (`Name` and `Age`), so it requires **two** method parameters (`String name, int age` or `Integer age`). With only one parameter, Spring Data throws a `PropertyReferenceException` / `IllegalArgumentException` at startup.
4. **Redundant `@Repository`:** `@Repository` is not needed on interfaces extending `JpaRepository` (Spring Data's `SimpleJpaRepository` already provides it).

### Corrected Code
```java
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

### Two Major Problems Identified
1. **Security Vulnerability (SQL Injection):** Concatenating `city` directly into the SQL string (`"... WHERE city = '" + city + "'"`) allows attackers to manipulate the query structure (e.g., passing `' OR '1'='1`).
2. **Resource Management Leak:** `Connection`, `Statement`, and `ResultSet` are never closed (no `try-with-resources` or `finally` block). If an exception occurs or the method is called repeatedly, database connections and cursors leak until the pool is exhausted.

### Rewritten with Safe Practices

#### Option A: Plain JDBC (`PreparedStatement` + `try-with-resources`)
```java
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

#### Option B: Spring `JdbcTemplate` (Recommended in Spring Boot)
```java
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public class UserDao {

    private final JdbcTemplate jdbcTemplate;

    public UserDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        String sql = "SELECT name FROM users WHERE city = ?";
        return jdbcTemplate.query(sql, (rs, rowNum) -> rs.getString("name"), city);
    }
}
```

---

## Q9. REST API: Controller

### Errors Identified
1. **`@Controller` instead of `@RestController`:** `@Controller` without `@ResponseBody` tells Spring MVC to treat the returned `User` object as a view/template name instead of serializing it as JSON. Requests will fail with view-resolution errors (`404` / `TemplateInputException` / `Circular view path`).
2. **Missing `@PathVariable` on `getUser(Long id)`:** Without `@PathVariable`, Spring expects `id` as a query parameter (`/api/users/5?id=5`), so `GET /api/users/5` passes `id = null`.
3. **Missing `@RequestBody` on `create(User user)`:** Without `@RequestBody`, Spring tries to bind `User` from form/query parameters (`@ModelAttribute`) instead of deserializing the JSON request body, resulting in a `User` object with `null` fields.
4. **Field injection:** Constructor injection is preferred over `@Autowired` field injection.

### Corrected Code
```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        return ResponseEntity.ok(userService.findById(id));
    }

    @PostMapping
    public ResponseEntity<User> create(@RequestBody User user) {
        User saved = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

### Three Design / Code Problems Identified
1. **Unsafe `Optional.get()` without existence check:** Calling `repo.findById(id).get()` throws `NoSuchElementException` when the product does not exist, returning an unhandled `500 Internal Server Error` instead of `404 Not Found`.
2. **Wrong HTTP method and verb in URI (`@PostMapping("/delete/{id}")`):** Violates REST semantics. Deleting a resource should use `@DeleteMapping("/{id}")` (`HTTP DELETE`) on the resource noun `/api/products/{id}`, not `POST` with `/delete/` in the path.
3. **Improper status codes & missing existence check on delete:** Returning plain string `"deleted"` with `200 OK` even when the ID doesn't exist hides errors. Best practice is checking whether the product exists (`404 Not Found` if missing) and returning `204 No Content` (`ResponseEntity.noContent().build()`) on successful deletion.

### Corrected Code
```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```
