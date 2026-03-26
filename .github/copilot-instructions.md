# GitHub Copilot Instructions

This is a **Kotlin + Spring Boot** project using **Gradle with Version Catalog** and **Kotlin DSL**.
Apply the guidelines below to every suggestion and code generation task.

---

## Language & Style

- Write idiomatic **Kotlin 2.x** — never generate Java-style Kotlin.
- Prefer `val` over `var`; use `var` only when mutation is intentional.
- Use **data classes** for value objects and DTOs.
- Use **sealed classes/interfaces** for domain result types — never return `null` to signal a domain failure; use `sealed` or `Result<T>`.
- Use **value classes** (`@JvmInline value class`) to wrap primitives like IDs and emails for type safety.
- Use **extension functions** to keep domain classes clean of framework concerns.
- Use **named parameters** and **default values** instead of builder patterns or overloaded constructors.
- Never use `!!` (non-null assertion) — use safe-call `?.`, Elvis `?:`, `requireNotNull`, or `checkNotNull`.

---

## Build & Dependencies

- All dependencies and versions go in `gradle/libs.versions.toml`. Never hardcode version strings in `build.gradle.kts`.
- Always use `alias(libs.plugins.*)` syntax for plugins.
- Always use `libs.*` accessor syntax for dependencies.
- Use `bundles` in the catalog to group related dependencies (e.g., `libs.bundles.testing`).
- Use `platform()` or `enforcedPlatform()` for BOM imports, not direct version declarations.
- Always use Kotlin DSL (`build.gradle.kts`) — never generate Groovy DSL.
- For multi-module projects, extract shared build logic into convention plugins in `buildSrc`.

---

## Spring Boot

- Always use **constructor injection** — never field injection (`@Autowired` on fields).
- Apply `kotlin-spring` plugin so Spring-proxied classes are open by default.
- Use `data class` for request/response bodies and configuration properties.
- Do **not** use `data class` for JPA entities — use regular classes with `equals`/`hashCode` on the primary key only.
- Apply `kotlin-jpa` plugin for JPA entity modules (generates no-arg constructor).
- Use `@ConfigurationProperties` + `@Validated` data classes for typed configuration. Never inject `@Value` individual fields.
- Use `@RestControllerAdvice` for global exception handling. Map domain exceptions to HTTP status in one place.

---

## MVC vs WebFlux

- **Spring MVC** (blocking): normal functions, `@Transactional`, `JpaRepository`.
- **Spring WebFlux** (reactive): `suspend` functions in controllers, `CoroutineCrudRepository`, `Flow<T>` for streams.
- Never mix blocking JDBC calls inside a WebFlux coroutine handler without `withContext(Dispatchers.IO)`.
- Use `coRouter { }` for functional routing in WebFlux.

---

## Coroutines

- Mark I/O functions as `suspend` — never block inside a coroutine with `Thread.sleep` or blocking JDBC without `Dispatchers.IO`.
- Use `coroutineScope { }` + `async { }` for parallel operations.
- Return `Flow<T>` instead of `Flux<T>` for reactive streams in Kotlin code.
- Use `kotlinx-coroutines-reactor` bridge when integrating with Reactor-based libraries.

---

## Testing

- Use **MockK** (`io.mockk:mockk`) for mocking — never Mockito in Kotlin code.
- Use `@MockkBean` (not `@MockBean`) in Spring tests.
- Use `coEvery` / `coVerify` for stubbing/verifying `suspend` functions.
- Use `runTest` (from `kotlinx-coroutines-test`) — never `runBlocking` in tests.
- Use **Testcontainers** with `@ServiceConnection` (Spring Boot 3.1+) for integration tests against real databases.
- Use `@WebMvcTest` / `@WebFluxTest` / `@DataJpaTest` slices — avoid full `@SpringBootTest` for unit-level tests.
- Name test functions using backtick strings: `` `createUser returns 201 when email is unique` ``.

---

## Code Structure

```
src/
├── main/kotlin/com/example/
│   ├── domain/          # pure domain models, no framework dependencies
│   ├── application/     # use cases / services
│   ├── infrastructure/  # repositories, external clients
│   └── web/             # controllers, DTOs, mappers
└── test/kotlin/
    ├── unit/
    ├── integration/
    └── support/         # fixtures, shared containers
```

---

## What NOT to Generate

- ❌ Groovy Gradle scripts
- ❌ `Optional<T>` — use Kotlin nullable `T?`
- ❌ Lombok annotations — use Kotlin data classes
- ❌ Mockito imports — use MockK
- ❌ `runBlocking` in test functions — use `runTest`
- ❌ `@Autowired` field injection
- ❌ Hardcoded version strings in `build.gradle.kts`
- ❌ `!!` null assertions

---

## Performance Testing (Gatling)

- All load tests live in `src/gatling/kotlin/simulations/` using Kotlin DSL — never Groovy or Java.
- Every simulation must declare explicit `global().responseTime().percentile(95)` and `successfulRequests().percent()` assertions.
- Simulation class names encode the profile type: `SmokeSimulation`, `AverageLoadSimulation`, `StressSimulation`, `SpikeSimulation`.
- Scenario step names match HTTP method + path exactly (`"POST /api/orders"`) for readable reports.
- All feeders use explicit strategies: `.circular()` for auth credentials, `.random()` for business data.
- Never write a simulation without assertions — a simulation without assertions is not a test.
- Load profiles use `Duration.ofSeconds()` / `Duration.ofMinutes()` — not bare integer literals.

---

## JVM Profiling (JFR)

- Custom JFR events live in `src/main/kotlin/observability/jfr/` — one class per event type.
- Every use case and repository method should emit a corresponding JFR event in production code.
- Custom events must include `@Name`, `@Label`, `@Category`, and `@StackTrace(true)` annotations.
- Always call `event.begin()` before the operation and `event.commit()` in a `finally` block.
- Production JFR config: `settings=default, maxsize=256m, maxage=1h` — continuous, < 1% overhead.
- For coroutine profiling, note that JFR CPU samples miss suspended coroutines — always pair with Async Profiler wall-clock mode.
- JFR event classes must extend `jdk.jfr.Event` — never instantiate them without an active recording check.
