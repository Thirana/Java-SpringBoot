# 03 · Maven & Build Tools

> Maven is the build tool for your assignment. This note covers what it does, how it works,
> and everything you need to use it confidently in a Spring Boot project.

---

## What a Build Tool Actually Does

Before Maven existed, Java developers had to manually:

- Find and download every `.jar` dependency
- Add them to the classpath
- Compile source files in the right order
- Run tests
- Package everything into a deployable `.jar` or `.war`

A build tool **automates all of this**. You describe _what_ you want, it figures out _how_.

```
Your job         →  describe the project (pom.xml)
Maven's job      →  compile, resolve dependencies, test, package, deploy
```

> Think of Maven like `npm` but for Java — `pom.xml` is `package.json`,
> Maven Central is npm registry, and `mvn install` is `npm install`.

---

## Maven vs Gradle — The Key Differences

Both are Java build tools. Your assignment uses Maven.

|                         | Maven                                          | Gradle                                 |
| ----------------------- | ---------------------------------------------- | -------------------------------------- |
| **Config format**       | XML (`pom.xml`)                                | Groovy/Kotlin DSL (`build.gradle`)     |
| **Convention**          | Strict, opinionated                            | Flexible, customisable                 |
| **Build speed**         | Slower (no incremental builds)                 | Faster (incremental + caching)         |
| **Learning curve**      | Easier to start                                | More powerful but complex              |
| **Industry usage**      | Very common (enterprise)                       | Very common (Android, modern projects) |
| **Spring Boot default** | Both supported, Maven more common in tutorials |

```xml
<!-- Maven — XML, verbose but explicit -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

```groovy
// Gradle — concise DSL
implementation 'org.springframework.boot:spring-boot-starter-web'
```

> For Spring Boot projects, they achieve the same result. Maven is fine for your assignment
> and is what most enterprise Java teams use.

---

## Maven's Core Concepts

### Coordinates — How Maven Identifies Every Library

Every dependency in Maven is identified by three values called **coordinates**:

```xml
<groupId>org.springframework.boot</groupId>       <!-- organisation / package namespace -->
<artifactId>spring-boot-starter-web</artifactId>  <!-- the specific library -->
<version>3.2.0</version>                          <!-- which version -->
```

- **groupId** — like a namespace. Usually a reversed domain name (`com.example`, `org.apache`)
- **artifactId** — the actual library name
- **version** — which version to use

These three together uniquely identify a `.jar` in Maven Central (the public repository).

---

### Maven Central — Where Dependencies Come From

When you add a dependency to `pom.xml`, Maven downloads the `.jar` from **Maven Central**
(the public registry at `repo1.maven.org`) and caches it in `~/.m2/repository` on your machine.

```
pom.xml declares dependency
       ↓
Maven checks ~/.m2/repository (local cache)
       ↓ (if not found)
Maven downloads from Maven Central
       ↓
Stores in ~/.m2/repository
       ↓
Adds to your project's classpath
```

---

### Dependency Scope — When Is the Dependency Available?

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>       <!-- only available during testing, not in final .jar -->
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>provided</scope>   <!-- needed to compile, but NOT included in final .jar
                                   because the runtime environment provides it -->
</dependency>
```

| Scope               | Available at compile? | Available at runtime? | In final `.jar`? |
| ------------------- | --------------------- | --------------------- | ---------------- |
| `compile` (default) | ✅                    | ✅                    | ✅               |
| `test`              | ✅ (test only)        | ✅ (test only)        | ❌               |
| `provided`          | ✅                    | ❌                    | ❌               |
| `runtime`           | ❌                    | ✅                    | ✅               |

---

### Transitive Dependencies — Dependencies of Dependencies

When you add one dependency, Maven automatically pulls in everything _that dependency needs_ too.

```
You add:  spring-boot-starter-web
Maven also pulls in automatically:
  └── spring-webmvc
  └── spring-core
  └── tomcat-embed-core
  └── jackson-databind
  └── ... (dozens more)
```

> This is exactly like `npm` — `node_modules` has thousands of packages even though
> you only declared a few in `package.json`.

---

## The pom.xml — Full Structure Explained

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>

    <!-- ─── Maven schema ─── -->
    <modelVersion>4.0.0</modelVersion>

    <!-- ─── Parent — inherits Spring Boot defaults ─── -->
    <!-- This is what makes it a Spring Boot project.       -->
    <!-- The parent manages versions of all Spring libs,    -->
    <!-- so you don't need to specify versions manually.    -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <!-- ─── Your project's coordinates ─── -->
    <groupId>com.example</groupId>
    <artifactId>customer-management</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>  <!-- output format: jar (default) or war -->

    <!-- ─── Java version ─── -->
    <properties>
        <java.version>8</java.version>
    </properties>

    <!-- ─── Dependencies ─── -->
    <dependencies>

        <!-- Web layer — REST controllers, embedded Tomcat -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- JPA + Hibernate — ORM layer -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- Bean validation — @Valid, @NotBlank etc. -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <!-- MariaDB JDBC driver -->
        <dependency>
            <groupId>org.mariadb.jdbc</groupId>
            <artifactId>mariadb-java-client</artifactId>
            <version>3.3.2</version>
        </dependency>

        <!-- Lombok — reduces boilerplate -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <scope>provided</scope>  <!-- compile only, not in final jar -->
        </dependency>

        <!-- Testing — JUnit 5, Mockito, Spring Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <!-- ─── Build plugins ─── -->
    <build>
        <plugins>
            <!-- Spring Boot Maven Plugin — builds the fat .jar -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

> **Notice:** Most dependencies under `spring-boot-starter-parent` don't need `<version>`.
> The parent `pom.xml` manages compatible versions for all Spring libraries automatically.
> You only need to specify `<version>` for non-Spring dependencies like `mariadb-java-client`.

---

## Spring Boot Starters — Why They Exist

A "starter" is a pre-packaged bundle of related dependencies. Instead of adding 10 individual
libraries, you add one starter and get everything you need for that feature.

```xml
<!-- Without starter — you'd need to add all of these individually -->
spring-web, spring-webmvc, tomcat-embed-core, tomcat-embed-websocket,
jackson-databind, jackson-core, jackson-annotations ...

<!-- With starter — one line does it all -->
<dependency>spring-boot-starter-web</dependency>
```

| Starter                          | What it gives you                              |
| -------------------------------- | ---------------------------------------------- |
| `spring-boot-starter-web`        | REST APIs, embedded Tomcat, Jackson (JSON)     |
| `spring-boot-starter-data-jpa`   | Hibernate, Spring Data, transaction management |
| `spring-boot-starter-validation` | Bean Validation API, Hibernate Validator       |
| `spring-boot-starter-test`       | JUnit 5, Mockito, AssertJ, Spring Test         |
| `spring-boot-starter-security`   | Authentication, authorisation                  |

---

## Project Structure — Maven's Convention

Maven enforces a standard directory layout. Spring Boot follows it exactly.

```
customer-management/
│
├── pom.xml                              ← build definition (like package.json)
│
├── src/
│   ├── main/
│   │   ├── java/                        ← ALL production source code lives here
│   │   │   └── com/example/app/
│   │   │       ├── Application.java     ← entry point (@SpringBootApplication)
│   │   │       ├── controller/          ← REST controllers (@RestController)
│   │   │       ├── service/             ← business logic (@Service)
│   │   │       ├── repository/          ← DB access interfaces (@Repository)
│   │   │       ├── entity/              ← JPA entities (@Entity)
│   │   │       ├── dto/                 ← Data Transfer Objects (no annotation)
│   │   │       ├── exception/           ← custom exceptions + global handler
│   │   │       └── config/              ← configuration classes (@Configuration)
│   │   │
│   │   └── resources/                   ← config files, static assets, templates
│   │       ├── application.yml          ← main config (DB url, server port etc.)
│   │       ├── application-dev.yml      ← dev profile config (overrides above)
│   │       ├── application-prod.yml     ← prod profile config
│   │       └── db/
│   │           ├── schema.sql           ← DDL — table creation scripts
│   │           └── data.sql             ← DML — seed / master data
│   │
│   └── test/
│       └── java/                        ← ALL test code lives here
│           └── com/example/app/
│               ├── service/
│               │   └── CustomerServiceTest.java
│               └── controller/
│                   └── CustomerControllerTest.java
│
└── target/                              ← Maven output (auto-generated, not in git)
    ├── classes/                         ← compiled .class files
    └── customer-management-1.0.0.jar   ← final packaged application
```

> `target/` is Maven's output directory. Never commit it to git — add it to `.gitignore`.
> It's regenerated every time you run `mvn package`.

---

## Profiles — Environment-Specific Configuration

A profile lets you have **different configurations for different environments**
(dev, test, prod) without changing your code.

### How it works

```
src/main/resources/
├── application.yml          ← shared config (always loaded)
├── application-dev.yml      ← loaded only when 'dev' profile is active
└── application-prod.yml     ← loaded only when 'prod' profile is active
```

Profile-specific files **override** values in the base `application.yml`.
Only the active profile's file is loaded — the others are ignored.

### application.yml — base config

```yaml
# Always loaded regardless of profile
spring:
  application:
    name: customer-management

server:
  port: 8080
```

### application-dev.yml — dev overrides

```yaml
spring:
  datasource:
    url: jdbc:mariadb://localhost:3306/customer_dev
    username: root
    password: root
  jpa:
    show-sql: true # log every SQL query — useful for dev
    hibernate:
      ddl-auto: update # auto-update schema on startup

logging:
  level:
    root: DEBUG
```

### application-prod.yml — prod overrides

```yaml
spring:
  datasource:
    url: jdbc:mariadb://prod-server:3306/customer_prod
    username: ${DB_USERNAME} # read from environment variable
    password: ${DB_PASSWORD}
  jpa:
    show-sql: false
    hibernate:
      ddl-auto: validate # never auto-modify schema in prod

logging:
  level:
    root: WARN
```

### Activating a profile

```yaml
# In application.yml — set default active profile
spring:
  profiles:
    active: dev
```

```bash
# On command line — overrides the yml setting
java -jar app.jar --spring.profiles.active=prod

# As environment variable
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

```xml
<!-- In pom.xml — for Maven build-time profiles (less common) -->
<profiles>
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
    </profile>
</profiles>
```

> The most common pattern: `active: dev` in `application.yml` for local development,
> and `--spring.profiles.active=prod` passed as a JVM argument on the server.

---

## Common Maven Commands

```bash
mvn clean               # delete target/ folder — fresh start

mvn compile             # compile .java → .class (target/classes/)

mvn test                # compile + run all tests

mvn package             # compile + test + build .jar into target/

mvn clean package       # clean first, then package — safest build command

mvn spring-boot:run     # compile and run the Spring Boot app directly (dev only)

mvn install             # package + install into local ~/.m2/repository
                        # useful when one project depends on another locally

mvn dependency:tree     # print full dependency tree — useful for debugging conflicts
```

> In your daily workflow you'll mostly use:
> `mvn clean package` to build and `mvn spring-boot:run` to run locally.

---

## Maven Build Lifecycle — What Happens Under the Hood

Maven has a fixed sequence of phases. Each phase runs all the phases before it.

```
validate → compile → test → package → verify → install → deploy
```

When you run `mvn package`, Maven runs: validate → compile → test → package.
When you run `mvn test`, Maven runs: validate → compile → test.

> You don't need to memorise all phases. Just know that running a later phase
> always includes all the earlier ones.

---

## Key Files Summary

| File                        | Purpose                                                  |
| --------------------------- | -------------------------------------------------------- |
| `pom.xml`                   | Project definition — dependencies, plugins, Java version |
| `application.yml`           | Runtime config — DB URL, server port, shared settings    |
| `application-{profile}.yml` | Environment-specific overrides                           |
| `schema.sql`                | DDL — table create/alter scripts                         |
| `data.sql`                  | DML — seed data (master tables like city, country)       |
| `.gitignore`                | Should include `target/` and any files with secrets      |
