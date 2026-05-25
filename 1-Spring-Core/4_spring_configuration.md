# 09 · Spring Core — Spring Configuration

---

## Three Ways to Configure Spring

Spring has evolved through three configuration styles. Modern Spring Boot uses all three
depending on the situation — knowing when to use each is important.

```
1. XML Configuration          ← legacy, rarely used in new projects
2. Annotation Configuration   ← most common, what you write daily
3. Java Configuration         ← used when annotations aren't enough
```

---

## 1. Annotation-Based Configuration — The Day-to-Day Approach

This is what you use for most of your classes. You annotate a class and Spring handles
the rest through component scanning.

```java
@Service
public class CustomerService {
    private final CustomerRepository repository;

    public CustomerService(CustomerRepository repository) {
        this.repository = repository;
    }
}
```

Spring finds it via component scan, creates the bean, and injects dependencies.
No other configuration needed.

Works perfectly when:

- You own the source code of the class
- The class has a clear single role (service, repository, controller)

---

## 2. Java-Based Configuration — @Configuration + @Bean

Sometimes you cannot or should not use `@Component` on a class:

- The class is from a third-party library (you can't add annotations to it)
- Creating the bean requires complex setup logic
- You need to conditionally create different implementations
- You want to wire existing objects together in a specific way

For these cases, you use `@Configuration` classes with `@Bean` methods.

```java
@Configuration
public class AppConfig {

    // This method's return value becomes a bean in the container
    // Method name = bean name by default
    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
        mapper.registerModule(new JavaTimeModule());
        return mapper;
    }

    // One @Bean method can call another — Spring ensures the dependency is injected
    @Bean
    public CustomerExporter customerExporter(ObjectMapper objectMapper) {
        return new CustomerExporter(objectMapper);  // third-party class, no @Component
    }
}
```

### @Configuration vs @Component

Both register beans. The difference is important.

```java
@Configuration
public class Config {

    @Bean
    public ServiceA serviceA() {
        return new ServiceA();
    }

    @Bean
    public ServiceB serviceB() {
        return new ServiceB(serviceA()); // calls serviceA() method
        // With @Configuration — Spring intercepts this call
        // Returns the SAME singleton bean, not a new instance
    }
}
```

```java
@Component
public class Config {

    @Bean
    public ServiceA serviceA() {
        return new ServiceA();
    }

    @Bean
    public ServiceB serviceB() {
        return new ServiceB(serviceA()); // calls serviceA() method
        // With @Component — this is a regular Java method call
        // Creates a NEW ServiceA instance — not the singleton bean
    }
}
```

Use `@Configuration` for config classes that contain `@Bean` methods.
Spring wraps `@Configuration` classes in a proxy to intercept method calls and
enforce singleton behaviour. `@Component` does not get this proxy.

---

## @SpringBootApplication — The Three-in-One Annotation

```java
@SpringBootApplication
public class Application { ... }
```

This single annotation is a shortcut for three annotations:

```java
@SpringBootConfiguration   // marks this as a configuration class (like @Configuration)
@EnableAutoConfiguration   // enables Spring Boot's auto-configuration
@ComponentScan             // scans this package and sub-packages for components
```

You almost never need to split these apart. Just use `@SpringBootApplication`.

---

## Auto-Configuration — Spring Boot's Most Powerful Feature

This is what makes Spring Boot "opinionated". When you add a dependency to `pom.xml`,
Spring Boot automatically configures sensible defaults for it — without you writing any
configuration.

```
You add spring-boot-starter-data-jpa to pom.xml
       ↓
Spring Boot detects Hibernate on the classpath
       ↓
Spring Boot auto-configures:
  - DataSource bean (from application.yml properties)
  - EntityManagerFactory bean
  - TransactionManager bean
  - Spring Data repositories
       ↓
Your JPA repositories work with zero configuration code from you
```

### How auto-configuration works internally

Spring Boot ships with hundreds of `@Configuration` classes inside
`spring-boot-autoconfigure.jar`. Each is annotated with conditions:

```java
// Simplified example of what's inside Spring Boot
@Configuration
@ConditionalOnClass(DataSource.class)          // only if DataSource is on classpath
@ConditionalOnMissingBean(DataSource.class)    // only if YOU haven't configured one already
public class DataSourceAutoConfiguration {

    @Bean
    public DataSource dataSource() {
        // create a DataSource from application.yml properties
    }
}
```

The key condition is `@ConditionalOnMissingBean` — if you define your own `DataSource`
bean, Spring Boot's auto-configuration backs off and uses yours instead. This is how
you override defaults.

### Overriding auto-configuration

```java
// Spring Boot would auto-configure a DataSource from application.yml
// But you need custom behaviour — define your own bean

@Configuration
public class DataSourceConfig {

    @Bean  // your bean takes precedence — Boot's auto-config backs off
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mariadb://localhost:3306/mydb");
        ds.setMaximumPoolSize(20);
        ds.setConnectionTimeout(30000);
        return ds;
    }
}
```

---

## application.yml — Externalised Configuration

Moving configuration values out of code and into a file you can change without
recompiling is called externalised configuration.

```yaml
# application.yml

server:
  port: 8080

spring:
  datasource:
    url: jdbc:mariadb://localhost:3306/customer_db
    username: root
    password: secret
    driver-class-name: org.mariadb.jdbc.Driver

  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MariaDBDialect

  servlet:
    multipart:
      max-file-size: 500MB
      max-request-size: 500MB

app:
  custom-property: some-value # your own custom properties
```

### Reading custom properties with @Value

```java
@Service
public class FileService {

    @Value("${app.upload.directory}")       // reads from yml
    private String uploadDirectory;

    @Value("${app.batch.size:500}")         // with default value if property missing
    private int batchSize;
}
```

### Reading a group of properties with @ConfigurationProperties

For related properties, `@ConfigurationProperties` is cleaner than multiple `@Value`s.

```yaml
# application.yml
app:
  import:
    batch-size: 500
    max-file-size-mb: 100
    temp-directory: /tmp/imports
```

```java
@Configuration
@ConfigurationProperties(prefix = "app.import")
public class ImportProperties {

    private int batchSize;
    private int maxFileSizeMb;
    private String tempDirectory;

    // Getters and setters required (or use @Data from Lombok)
}

// Inject and use like any other bean
@Service
public class BulkImportService {

    private final ImportProperties importProperties;

    public BulkImportService(ImportProperties importProperties) {
        this.importProperties = importProperties;
    }

    public void process() {
        int batch = importProperties.getBatchSize();  // 500
    }
}
```

`@ConfigurationProperties` is preferred over `@Value` when you have more than a few
related properties — it groups them together and gives you a typed, validated object.

---

## Property Resolution Order — Which Value Wins?

Spring Boot resolves property values from multiple sources. Later sources override earlier ones.

```
(lowest priority)
1. Default values in code (@Value defaults)
2. application.yml
3. application-{profile}.yml
4. OS environment variables
5. JVM system properties  (-Dapp.prop=value)
6. Command-line arguments (--app.prop=value)
(highest priority)
```

This means an environment variable always overrides `application.yml`.
A command-line argument overrides everything.

```bash
# Overrides spring.datasource.url from application.yml at runtime
java -jar app.jar --spring.datasource.url=jdbc:mariadb://prod-server:3306/prod_db
```

---

## Conditional Configuration — @Conditional Annotations

These annotations control whether a bean or configuration class is activated.

```java
@Bean
@ConditionalOnProperty(name = "app.feature.email", havingValue = "true")
public EmailService emailService() {
    return new EmailService();  // only created if app.feature.email=true in yml
}

@Bean
@ConditionalOnMissingBean(CacheService.class)
public CacheService defaultCacheService() {
    return new InMemoryCacheService();  // only created if no CacheService bean exists
}

@Bean
@ConditionalOnClass(name = "com.amazonaws.services.s3.AmazonS3")
public StorageService s3StorageService() {
    return new S3StorageService();  // only created if AWS SDK is on the classpath
}
```

These are used heavily inside Spring Boot's auto-configuration. You use them when
building libraries or when you need feature flags backed by configuration.

---

## Configuration Summary — When to Use What

| Scenario                                  | Approach                                       |
| ----------------------------------------- | ---------------------------------------------- |
| Your own service/repository/controller    | `@Service` / `@Repository` / `@RestController` |
| Third-party class that needs to be a bean | `@Configuration` + `@Bean` method              |
| Complex setup logic for a bean            | `@Configuration` + `@Bean` method              |
| Single property value from yml            | `@Value("${property.name}")`                   |
| Group of related properties               | `@ConfigurationProperties(prefix = "...")`     |
| Enable/disable a bean via config          | `@ConditionalOnProperty`                       |
| Override Spring Boot auto-configuration   | Define your own `@Bean` of the same type       |
