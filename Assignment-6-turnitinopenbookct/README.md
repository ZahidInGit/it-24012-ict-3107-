GitHub Repo: <https://github.com/ZahidInGit/it-24012-ict-3107-/tree/main/Assignment-6-turnitinopenbookct>

# Spring Boot Cognitive Skills Assessment

Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API

---

## Q1. Framework Basics (Main Class)

**Errors**
1. The class is missing `@SpringBootApplication`.
2. `SpringApplication` is not imported (`org.springframework.boot.SpringApplication`).
3. `args` is not passed to `run(...)` (not fatal, but command-line arguments are ignored).

**Why it fails:** Without `@SpringBootApplication`, Spring Boot does not turn on auto-configuration or component scanning. No web server is started and no beans such as controllers or services are found.

**Fix**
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

**Errors**
1. `OrderService` uses `@Repository`. It is a service, so it should use `@Service`.
2. `OrderRepository` has no stereotype annotation, so Spring does not scan it as a bean.

**Why it cannot be injected:** `@Autowired` can only inject beans that are in the container. Because `OrderRepository` is not annotated, there is no bean of that type. Spring throws `UnsatisfiedDependencyException` / `NoSuchBeanDefinitionException`.

**Fix**
```java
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
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

**Runtime error:** `NullPointerException` (it is wrapped in `BeanCreationException` at startup).

**Why:** Spring creates the object by calling the constructor first. Field injection happens only after the constructor finishes. When `gateway.init()` runs inside the constructor, `gateway` is still `null`.

**Fix 1: Constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```

**Fix 2: Lifecycle callback**
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();   // runs after injection is complete
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).

**Cause:** Two beans, `EmailNotifier` and `SmsNotifier`, implement `Notifier`. Spring does not know which one to inject into `AlertService`.

**Fix 1: `@Primary`**
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`**
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
(Other valid options: name the constructor parameter `emailNotifier`, or inject `List<Notifier>` to use all of them.)

---

## Q5. IoC: Bean Configuration

**What violates IoC:** `ReportService` creates `AppConfig` itself with `new AppConfig().dataSource()`. In IoC, the container should create and supply objects. Here the class takes control of creating its own dependency.

**Why this is a problem**
- It bypasses the container. The `DataSource` is not the managed singleton bean.
- Each call creates a new `HikariDataSource`, so there are multiple connection pools.
- The new object does not get lifecycle handling (init/destroy, closing the pool), proxies, or configuration from properties.
- `ReportService` becomes tightly coupled to `AppConfig` and hard to test.

**Fix:** Inject the bean.
```java
@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

---

## Q6. JPA: Entity Mapping

**Errors**
1. Missing semicolon after `private String email`. This is a syntax error.
2. There is no `@Id` on `id`. JPA requires every entity to have a primary key, otherwise it throws `AnnotationException: No identifier specified`.
3. There is no `@GeneratedValue`, so the id will not be generated automatically.
4. There are no getters and setters, so the data cannot be accessed from outside (and the JPA imports are missing).

**Fix**
```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```
(Use `javax.persistence` instead of `jakarta.persistence` if the project uses Spring Boot 2.x.)

---

## Q7. JPA: Repository

**Errors**
1. `StudentRepository` is a `class`. A Spring Data repository must be an `interface`.
2. `extends JpaRepository<Student>` is wrong for an interface and is missing the second generic type. It needs `<Student, Long>` (entity type and id type).
3. `findByNameAndAge(String name)` has one parameter, but the method name uses two properties (`Name` and `Age`). It needs two parameters.
4. `@Repository` is not needed on a Spring Data interface (Spring detects it automatically), and `Student` needs an `age` field for the query to work.

**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Problem 1: SQL injection.** The city value is joined directly into the SQL string. An input such as `' OR '1'='1` changes the query.

**Problem 2: Resource leak.** `Connection`, `Statement`, and `ResultSet` are never closed. Under load this exhausts the connections.

**Fix with PreparedStatement and try-with-resources**
```java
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

**Fix with Spring `JdbcTemplate`** (it handles parameters and closing resources)
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` is used instead of `@RestController`. Returned `User` objects are treated as view names, not written as JSON. This gives errors such as 404 or "Error resolving template". (Alternative: add `@ResponseBody` on each method.)
2. `getUser(Long id)` is missing `@PathVariable`. The `{id}` from `/api/users/5` is not bound to the parameter, so `id` is `null`.
3. `create(User user)` is missing `@RequestBody`. The JSON body is not converted to a `User`, so the fields stay `null`.
4. (Improvement) POST should return `201 Created`.

**Fix**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. **Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` when the product does not exist. This gives a 500 error instead of 404.
2. **HTTP method / URI convention:** Deleting uses `@PostMapping("/delete/{id}")`. The verb is in the URI and POST is the wrong method. It should be `@DeleteMapping("/{id}")`.
3. **Response status codes:** `delete` returns the string `"deleted"` with status 200. A successful delete should return `204 No Content`, and a missing product should return `404 Not Found`.
4. (Improvement) Use constructor injection instead of field `@Autowired`.

**Fix**
```java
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
