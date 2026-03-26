---
name: spring-kotlin
description: >
  Use this skill for all Spring Boot + Kotlin development tasks, covering both Spring MVC (servlet,
  blocking) and Spring WebFlux (reactive, coroutines). Triggers include: writing or reviewing
  @RestController, @Service, @Repository, configuration classes, beans, dependency injection,
  coroutine-based WebFlux handlers, functional routing DSL, Spring Data JPA with Kotlin entities,
  Spring Data R2DBC, exception handling, @ControllerAdvice, Spring Security with Kotlin, application
  properties in YAML, profiles, and testing Spring context. Use for any Spring component written in
  Kotlin, or when asking how to do something Spring-specific in idiomatic Kotlin. Use this skill
  proactively — if the user is working with Spring and Kotlin together, this skill applies.
---

# Spring Boot + Kotlin Skill

Covers both **Spring MVC** (blocking, servlet) and **Spring WebFlux** (reactive with coroutines).

---

## Required Plugins

Both stacks need these plugins. See `gradle-version-catalog` skill for full build setup.

```kotlin
plugins {
    alias(libs.plugins.kotlin.spring)   // makes Spring classes open automatically
    alias(libs.plugins.kotlin.jpa)      // makes JPA entity classes open + no-arg constructor
}
```

> `kotlin-spring` applies `allopen` to `@Component`, `@Service`, `@Repository`, `@Controller`,
> `@RestController`, `@Configuration`. Without it, Spring proxies will fail because Kotlin classes
> are `final` by default.

---

## Application Entry Point

```kotlin
@SpringBootApplication
class MyServiceApplication

fun main(args: Array<String>) {
    runApplication<MyServiceApplication>(*args)
}
```

---

## Spring MVC — Blocking REST Controller

```kotlin
@RestController
@RequestMapping("/api/users")
class UserController(
    private val userService: UserService  // constructor injection — preferred in Kotlin
) {

    @GetMapping("/{id}")
    fun getUser(@PathVariable id: UUID): ResponseEntity<UserResponse> =
        userService.findById(UserId(id))
            ?.let { ResponseEntity.ok(it.toResponse()) }
            ?: ResponseEntity.notFound().build()

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    fun createUser(@Valid @RequestBody request: CreateUserRequest): UserResponse =
        userService.create(request).toResponse()

    @GetMapping
    fun listUsers(
        @RequestParam(defaultValue = "0") page: Int,
        @RequestParam(defaultValue = "20") size: Int
    ): Page<UserResponse> = userService.findAll(PageRequest.of(page, size)).map { it.toResponse() }
}
```

---

## Spring WebFlux — Coroutine-Based Controller

```kotlin
@RestController
@RequestMapping("/api/users")
class UserController(
    private val userService: UserService
) {

    @GetMapping("/{id}")
    suspend fun getUser(@PathVariable id: UUID): ResponseEntity<UserResponse> {
        val user = userService.findById(UserId(id))
            ?: return ResponseEntity.notFound().build()
        return ResponseEntity.ok(user.toResponse())
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    suspend fun createUser(@Valid @RequestBody request: CreateUserRequest): UserResponse =
        userService.create(request).toResponse()

    @GetMapping("/stream", produces = [MediaType.TEXT_EVENT_STREAM_VALUE])
    fun streamUsers(): Flow<UserResponse> =
        userService.streamAll().map { it.toResponse() }
}
```

---

## Functional Routing DSL (WebFlux)

Alternative to annotation-based controllers — useful for complex routing logic:

```kotlin
@Configuration
class UserRouter(private val handler: UserHandler) {

    @Bean
    fun userRoutes() = coRouter {    // coRouter = coroutine-aware router
        "/api/users".nest {
            GET("/{id}", handler::getUser)
            POST("", handler::createUser)
            GET("", handler::listUsers)
        }
    }
}

@Component
class UserHandler(private val userService: UserService) {
    suspend fun getUser(request: ServerRequest): ServerResponse {
        val id = UserId(UUID.fromString(request.pathVariable("id")))
        val user = userService.findById(id) ?: return ServerResponse.notFound().buildAndAwait()
        return ServerResponse.ok().bodyValueAndAwait(user.toResponse())
    }
}
```

---

## Service Layer

```kotlin
@Service
@Transactional   // on MVC; for WebFlux use @Transactional with R2DBC
class UserService(
    private val userRepository: UserRepository,
    private val eventPublisher: ApplicationEventPublisher
) {
    fun findById(id: UserId): User? = userRepository.findById(id.value).orElse(null)

    fun create(request: CreateUserRequest): User {
        val user = User(
            id = UserId(UUID.randomUUID()),
            email = Email(request.email),
            name = request.name
        )
        return userRepository.save(user).also {
            eventPublisher.publishEvent(UserCreatedEvent(it.id))
        }
    }
}

// WebFlux / coroutine variant
@Service
class UserService(private val userRepository: UserRepository) {
    suspend fun findById(id: UserId): User? = userRepository.findById(id.value)
    fun streamAll(): Flow<User> = userRepository.findAllAsFlow()
}
```

---

## JPA Entities (Spring Data JPA)

```kotlin
@Entity
@Table(name = "users")
class User(
    @Id
    val id: UUID = UUID.randomUUID(),

    @Column(nullable = false, unique = true)
    val email: String,

    @Column(nullable = false)
    var name: String,

    @CreationTimestamp
    val createdAt: Instant = Instant.now()
) {
    // Explicit equals/hashCode based on id (not data class — JPA entities should not be data classes)
    override fun equals(other: Any?) = other is User && id == other.id
    override fun hashCode() = id.hashCode()
}
```

> **Important:** Do **not** use `data class` for JPA entities. Use regular classes with explicit
> `equals`/`hashCode` on the primary key. `data class` generates `equals`/`hashCode` on all
> properties which causes issues with lazy-loaded proxies.

**Repository:**
```kotlin
interface UserRepository : JpaRepository<UUID, User> {
    fun findByEmail(email: String): User?
    fun findAllByNameContainingIgnoreCase(name: String): List<User>

    @Query("SELECT u FROM User u WHERE u.createdAt > :since")
    fun findRecentUsers(@Param("since") since: Instant): List<User>
}
```

---

## R2DBC Entities (WebFlux / Reactive)

```kotlin
@Table("users")
data class UserEntity(
    @Id val id: UUID? = null,
    val email: String,
    val name: String
)

interface UserRepository : CoroutineCrudRepository<UserEntity, UUID> {
    suspend fun findByEmail(email: String): UserEntity?
    fun findAllByName(name: String): Flow<UserEntity>
}
```

---

## Exception Handling

```kotlin
// Domain exceptions
class UserNotFoundException(val id: UserId) : RuntimeException("User not found: ${id.value}")
class DuplicateEmailException(val email: Email) : RuntimeException("Email already exists: ${email.value}")

// Global handler
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException::class)
    fun handleNotFound(ex: UserNotFoundException): ResponseEntity<ErrorResponse> =
        ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ErrorResponse(code = "USER_NOT_FOUND", message = ex.message))

    @ExceptionHandler(MethodArgumentNotValidException::class)
    fun handleValidation(ex: MethodArgumentNotValidException): ResponseEntity<ErrorResponse> {
        val errors = ex.bindingResult.fieldErrors
            .map { "${it.field}: ${it.defaultMessage}" }
        return ResponseEntity.badRequest()
            .body(ErrorResponse(code = "VALIDATION_FAILED", message = errors.joinToString(", ")))
    }
}

data class ErrorResponse(val code: String, val message: String?)
```

---

## Configuration

```kotlin
@ConfigurationProperties(prefix = "app")
@Validated
data class AppProperties(
    val database: DatabaseProperties,
    val security: SecurityProperties
) {
    data class DatabaseProperties(
        @NotBlank val url: String,
        val poolSize: Int = 10
    )
    data class SecurityProperties(
        @NotBlank val jwtSecret: String,
        val tokenTtlSeconds: Long = 3600
    )
}

// Register in Spring Boot 3.x (no @EnableConfigurationProperties needed if using @ConfigurationPropertiesScan)
@SpringBootApplication
@ConfigurationPropertiesScan
class MyApp
```

**application.yml:**
```yaml
app:
  database:
    url: ${DB_URL}
    pool-size: 20
  security:
    jwt-secret: ${JWT_SECRET}
    token-ttl-seconds: 7200
```

---

## Jackson Configuration for Kotlin

```kotlin
@Configuration
class JacksonConfig {
    @Bean
    fun objectMapper(): ObjectMapper = jacksonObjectMapper().apply {
        configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
        configure(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS, false)
        registerModule(JavaTimeModule())
    }
}
```

Or via `application.yml`:
```yaml
spring:
  jackson:
    deserialization:
      fail-on-unknown-properties: false
    serialization:
      write-dates-as-timestamps: false
```

---

## MVC vs WebFlux Decision Guide

| Use Spring MVC when... | Use Spring WebFlux when... |
|---|---|
| Team is familiar with blocking I/O | You need high concurrency with low thread count |
| Using JDBC / JPA (blocking by nature) | Using R2DBC, reactive MongoDB, etc. |
| Simpler mental model preferred | Building event streams (SSE, WebSocket) |
| Libraries don't support reactive | Full reactive pipeline is possible end-to-end |

> **Mixing:** Avoid mixing blocking (JDBC) with WebFlux in the same service — use `Dispatchers.IO`
> only as a last resort bridge. Consider separate services instead.
