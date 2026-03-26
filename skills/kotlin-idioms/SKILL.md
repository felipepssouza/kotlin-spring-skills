---
name: kotlin-idioms
description: >
  Use this skill for writing idiomatic Kotlin code for developers coming from a Java background.
  Triggers include: data classes, sealed classes/interfaces, extension functions, scope functions
  (let/run/apply/also/with), null safety, operator overloading, delegation, coroutines, Flow,
  companion objects, value classes, destructuring, type aliases, contracts, and functional patterns
  with Arrow. Also use when reviewing Java-style Kotlin code that should be made more idiomatic,
  when modeling domain objects, or when implementing Kotlin-first patterns for Spring Boot or Ktor.
  If you see Kotlin code or the user asks about Kotlin language features — use this skill.
---

# Kotlin Idioms Skill

Guidance for writing idiomatic, expressive Kotlin targeting a Senior Java developer audience.

---

## Data Modeling: Prefer Data Classes and Sealed Types

```kotlin
// Domain model — data class for value objects
data class UserId(val value: UUID)
data class Email(val value: String)

// Sealed class for exhaustive domain states
sealed class UserResult {
    data class Found(val user: User) : UserResult()
    data class NotFound(val id: UserId) : UserResult()
    data class ValidationFailed(val errors: List<String>) : UserResult()
}

// Use when() as expression — compiler enforces exhaustiveness
fun handle(result: UserResult): ResponseEntity<*> = when (result) {
    is UserResult.Found           -> ResponseEntity.ok(result.user)
    is UserResult.NotFound        -> ResponseEntity.notFound().build()
    is UserResult.ValidationFailed -> ResponseEntity.badRequest().body(result.errors)
}
```

---

## Value Classes (Inline Classes)

Wrap primitives for type safety with zero runtime overhead at the call site:

```kotlin
@JvmInline
value class UserId(val value: UUID)

@JvmInline
value class Email(val value: String) {
    init { require(value.contains('@')) { "Invalid email: $value" } }
}

// Now the compiler prevents passing a UserId where an Email is expected
fun findUser(id: UserId): User? = ...
```

---

## Null Safety Patterns

```kotlin
// Elvis operator for defaults
val name = user?.name ?: "Anonymous"

// let for nullable transformations — reads like a pipeline
val upper = name?.let { it.trim().uppercase() }

// requireNotNull / checkNotNull with messages
val config = requireNotNull(env["DB_URL"]) { "DB_URL environment variable is missing" }

// Safe cast
val admin = user as? AdminUser  // null if cast fails — never ClassCastException
```

---

## Scope Functions — When to Use Which

| Function | Context object | Returns | Best for |
|---|---|---|---|
| `let` | `it` | lambda result | nullable chains, transforming a value |
| `run` | `this` | lambda result | initializing + returning a result |
| `apply` | `this` | receiver | configuring an object, builder style |
| `also` | `it` | receiver | side effects (logging, validation) |
| `with` | `this` | lambda result | grouping calls on a non-nullable object |

```kotlin
val request = HttpRequest().apply {
    url = "https://api.example.com"
    headers["Authorization"] = "Bearer $token"
}

val result = someNullable
    ?.let { transform(it) }
    ?.also { logger.debug("Transformed: $it") }
    ?: defaultValue
```

---

## Extension Functions

Extend types without inheritance — ideal for domain-specific operations on third-party types:

```kotlin
fun String.toSlug(): String = lowercase().replace(Regex("[^a-z0-9]+"), "-").trim('-')

fun LocalDate.isWeekend(): Boolean = dayOfWeek in setOf(DayOfWeek.SATURDAY, DayOfWeek.SUNDAY)

// Extension on a Spring type — keeps controllers clean
fun HttpServletRequest.bearerToken(): String? =
    getHeader("Authorization")?.removePrefix("Bearer ")?.takeIf { it.isNotBlank() }
```

---

## Coroutines

```kotlin
// Suspend function — equivalent to CompletableFuture but readable
suspend fun fetchUser(id: UserId): User = withContext(Dispatchers.IO) {
    userRepository.findById(id) ?: throw UserNotFoundException(id)
}

// Structured concurrency — both calls run in parallel
suspend fun loadDashboard(userId: UserId): Dashboard = coroutineScope {
    val user    = async { fetchUser(userId) }
    val orders  = async { orderService.findByUser(userId) }
    Dashboard(user.await(), orders.await())
}

// Flow for reactive streams (replaces Reactor Flux in Kotlin-first code)
fun streamEvents(): Flow<Event> = flow {
    repeat(10) {
        emit(generateEvent())
        delay(100)
    }
}

// Collect with lifecycle awareness in Spring WebFlux
fun streamHandler(): Flow<ServerSentEvent<Event>> =
    eventService.streamEvents()
        .map { ServerSentEvent.builder(it).build() }
```

---

## Functional Patterns

```kotlin
// Prefer expressions over statements
val label = if (count == 0) "empty" else "has $count items"

// Use fold/map/filter chains instead of imperative loops
val totals = orders
    .filter { it.status == PAID }
    .groupBy { it.customerId }
    .mapValues { (_, orders) -> orders.sumOf { it.total } }

// Destructuring in lambdas
orders.forEach { (id, total, status) -> println("$id: $total ($status)") }

// typealias for readability
typealias CustomerId = UUID
typealias OrderMap = Map<CustomerId, List<Order>>
```

---

## Delegation

```kotlin
// Property delegation — lazy initialization
val expensiveResource: Resource by lazy { Resource.create() }

// Interface delegation — composition over inheritance
class LoggingRepository(
    private val delegate: UserRepository
) : UserRepository by delegate {
    override fun save(user: User): User {
        logger.info("Saving user ${user.id}")
        return delegate.save(user)
    }
}
```

---

## Companion Objects vs Top-Level Functions

```kotlin
// Prefer top-level functions for utilities
fun generateId(): UserId = UserId(UUID.randomUUID())

// Companion objects for factory methods / constants on a class
data class Money(val amount: BigDecimal, val currency: Currency) {
    companion object {
        val ZERO = Money(BigDecimal.ZERO, Currency.getInstance("USD"))
        fun of(amount: String, currency: String) = Money(BigDecimal(amount), Currency.getInstance(currency))
    }
}
```

---

## Java Interop Essentials

```kotlin
// @JvmStatic — makes companion method callable as Java static
companion object {
    @JvmStatic fun create(): MyService = MyService()
}

// @JvmOverloads — generates Java overloads for default parameter functions
@JvmOverloads
fun connect(host: String, port: Int = 5432, ssl: Boolean = false) { ... }

// @JvmField — exposes backing field directly (no getter/setter)
@JvmField val MAX_RETRIES = 3
```

---

## Anti-Patterns to Avoid (Java habits)

| Java habit | Kotlin replacement |
|---|---|
| Getter/setter methods | Properties (`var`/`val`) |
| `null` returns from methods | `T?` return type with `?.` / `?:` |
| `Optional<T>` | `T?` with null-safety operators |
| `instanceof` + cast | `is` check + smart cast |
| `static` utility classes | Top-level functions |
| Builder pattern | Named parameters + default values |
| `void` return | `Unit` (or omit return type) |
