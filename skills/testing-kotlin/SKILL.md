---
name: testing-kotlin
description: >
  Use this skill for all testing tasks in Kotlin + Spring Boot projects. Triggers include: writing
  unit tests with MockK, writing Spring integration tests (@SpringBootTest, @WebMvcTest,
  @DataJpaTest), using Testcontainers with JUnit 5 and Spring Boot 3 integration, coroutine testing
  with kotlinx-coroutines-test, Kotest specs and matchers, testing WebFlux endpoints with
  WebTestClient, testing reactive flows, and structuring tests for clean and readable coverage.
  Also use when asked about test slices, test fixtures, @MockkBean, runTest, turbine for Flow testing,
  or TestRestTemplate. Proactively apply this skill whenever the user is writing or reviewing tests
  in a Kotlin or Spring Boot project.
---

# Testing Kotlin + Spring Boot

Covers unit testing (MockK / Kotest), Spring slices, WebFlux, and Testcontainers.

---

## Test Dependencies (build.gradle.kts)

```kotlin
testImplementation(libs.bundles.testing)
// bundles.testing = spring-boot-starter-test + mockk + kotest-runner-junit5 + kotest-assertions + kotest-spring
testImplementation(libs.bundles.testcontainers)
// bundles.testcontainers = testcontainers-junit + testcontainers-postgresql
testImplementation(libs.kotlinx.coroutines.test)
testImplementation(libs.spring.boot.testcontainers)  // Spring Boot 3.1+ Testcontainers integration
```

---

## Unit Tests with MockK

```kotlin
@ExtendWith(MockKExtension::class)
class UserServiceTest {

    @MockK
    private lateinit var userRepository: UserRepository

    @InjectMockKs
    private lateinit var userService: UserService

    @Test
    fun `findById returns user when found`() {
        val userId = UserId(UUID.randomUUID())
        val expected = User(id = userId, email = Email("a@b.com"), name = "Alice")

        every { userRepository.findById(userId.value) } returns Optional.of(expected)

        val result = userService.findById(userId)

        assertThat(result).isEqualTo(expected)
        verify(exactly = 1) { userRepository.findById(userId.value) }
    }

    @Test
    fun `findById returns null when not found`() {
        val userId = UserId(UUID.randomUUID())
        every { userRepository.findById(userId.value) } returns Optional.empty()

        assertThat(userService.findById(userId)).isNull()
    }
}
```

---

## Coroutine Unit Tests

```kotlin
@ExtendWith(MockKExtension::class)
class UserServiceCoroutineTest {

    @MockK
    private lateinit var userRepository: UserRepository

    private lateinit var userService: UserService

    @BeforeEach
    fun setUp() { userService = UserService(userRepository) }

    @Test
    fun `findById returns user`() = runTest {    // runTest replaces runBlocking in tests
        val userId = UserId(UUID.randomUUID())
        val expected = User(id = userId, email = Email("a@b.com"), name = "Alice")

        coEvery { userRepository.findById(userId.value) } returns expected

        assertThat(userService.findById(userId)).isEqualTo(expected)
        coVerify(exactly = 1) { userRepository.findById(userId.value) }
    }
}
```

> Use `coEvery` / `coVerify` for `suspend` functions, and `every` / `verify` for regular functions.
> Never use `runBlocking` in tests — use `runTest` which handles virtual time and coroutine test scope.

---

## Testing Flow with Turbine

```kotlin
// Add dependency: app.cash.turbine:turbine (check latest version)
@Test
fun `streamAll emits all users`() = runTest {
    val users = listOf(user("Alice"), user("Bob"))
    coEvery { userRepository.findAllAsFlow() } returns users.asFlow()

    userService.streamAll().test {   // Turbine's .test extension
        assertThat(awaitItem().name).isEqualTo("Alice")
        assertThat(awaitItem().name).isEqualTo("Bob")
        awaitComplete()
    }
}
```

---

## Spring MVC Slice — @WebMvcTest

```kotlin
@WebMvcTest(UserController::class)
class UserControllerTest(@Autowired val mockMvc: MockMvc) {

    @MockkBean                         // io.mockk:mockk — NOT @MockBean (Mockito)
    private lateinit var userService: UserService

    @Test
    fun `GET user by id returns 200 when found`() {
        val userId = UUID.randomUUID()
        val user = UserResponse(id = userId, email = "a@b.com", name = "Alice")

        every { userService.findById(UserId(userId)) } returns mockUser(userId)

        mockMvc.get("/api/users/$userId")
            .andExpect {
                status { isOk() }
                jsonPath("$.email") { value("a@b.com") }
                jsonPath("$.name") { value("Alice") }
            }
    }

    @Test
    fun `GET user by id returns 404 when not found`() {
        val userId = UUID.randomUUID()
        every { userService.findById(UserId(userId)) } returns null

        mockMvc.get("/api/users/$userId")
            .andExpect { status { isNotFound() } }
    }
}
```

---

## Spring WebFlux Slice — @WebFluxTest

```kotlin
@WebFluxTest(UserController::class)
class UserControllerWebFluxTest(@Autowired val client: WebTestClient) {

    @MockkBean
    private lateinit var userService: UserService

    @Test
    fun `GET user returns 200`() = runTest {
        val userId = UUID.randomUUID()
        coEvery { userService.findById(UserId(userId)) } returns mockUser(userId)

        client.get().uri("/api/users/$userId")
            .exchange()
            .expectStatus().isOk
            .expectBody<UserResponse>()
            .consumeWith { response ->
                assertThat(response.responseBody?.email).isEqualTo("a@b.com")
            }
    }
}
```

---

## Spring Data JPA Slice — @DataJpaTest

```kotlin
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE) // use real DB via TC
@Testcontainers
class UserRepositoryTest {

    companion object {
        @Container
        @JvmStatic
        val postgres = PostgreSQLContainer<Nothing>("postgres:16-alpine")
    }

    @Autowired
    private lateinit var userRepository: UserRepository

    @Test
    fun `findByEmail returns user when exists`() {
        val user = userRepository.save(User(email = "a@b.com", name = "Alice"))

        val found = userRepository.findByEmail("a@b.com")

        assertThat(found).isNotNull
        assertThat(found?.id).isEqualTo(user.id)
    }
}
```

---

## Testcontainers — Spring Boot 3.1+ Integration

Spring Boot 3.1+ can manage Testcontainers lifecycle via `@ServiceConnection`:

```kotlin
@SpringBootTest
@Testcontainers
class IntegrationTest {

    companion object {
        @Container
        @ServiceConnection               // Spring Boot auto-configures datasource from this
        val postgres = PostgreSQLContainer<Nothing>("postgres:16-alpine")

        @Container
        @ServiceConnection
        val redis = RedisContainer(DockerImageName.parse("redis:7-alpine"))
    }

    @Autowired
    private lateinit var userService: UserService

    @Test
    fun `full user creation flow`() {
        val created = userService.create(CreateUserRequest(email = "a@b.com", name = "Alice"))
        assertThat(created.id).isNotNull()
        assertThat(userService.findById(created.id)).isNotNull()
    }
}
```

---

## Reusable Container Config (Shared)

Avoid starting a new container per test class by using a shared companion pattern:

```kotlin
// src/test/kotlin/support/PostgresTestContainer.kt
object PostgresTestContainer {
    val instance: PostgreSQLContainer<Nothing> by lazy {
        PostgreSQLContainer<Nothing>("postgres:16-alpine").also { it.start() }
    }
}

// Use in multiple test classes without restart
@SpringBootTest
class AnotherIntegrationTest : AbstractIntegrationTest()

abstract class AbstractIntegrationTest {
    companion object {
        init { PostgresTestContainer.instance }
    }
}
```

---

## Kotest Specs

Kotest provides more expressive DSLs than JUnit 5:

```kotlin
class UserServiceSpec : DescribeSpec({
    val userRepository = mockk<UserRepository>()
    val userService = UserService(userRepository)

    describe("findById") {
        it("returns user when found") {
            val userId = UserId(UUID.randomUUID())
            every { userRepository.findById(userId.value) } returns Optional.of(mockUser(userId))

            userService.findById(userId) shouldNotBe null
        }

        it("returns null when not found") {
            val userId = UserId(UUID.randomUUID())
            every { userRepository.findById(userId.value) } returns Optional.empty()

            userService.findById(userId) shouldBe null
        }
    }
})
```

> Use `DescribeSpec` (BDD-style) or `FunSpec` (closest to JUnit) based on team preference.
> For Spring integration with Kotest, add `kotest-extensions-spring` and use `@SpringBootTest` with
> `SpringExtension`.

---

## Test Organization Conventions

```
src/test/kotlin/
├── unit/                    ← fast, no Spring context, MockK only
│   ├── service/
│   └── domain/
├── integration/             ← Spring slices or @SpringBootTest
│   ├── controller/          ← @WebMvcTest or @WebFluxTest
│   ├── repository/          ← @DataJpaTest + Testcontainers
│   └── api/                 ← @SpringBootTest full context + TC
└── support/
    ├── fixtures.kt          ← test data builders
    └── containers.kt        ← shared Testcontainers instances
```

---

## Test Naming Conventions

```kotlin
// Backtick names — use them. They read as natural language.
@Test
fun `createUser throws DuplicateEmailException when email already exists`()

@Test
fun `findAll returns empty page when no users match criteria`()
```

---

## MockK Quick Reference

| Situation | Syntax |
|---|---|
| Stub regular function | `every { mock.method() } returns value` |
| Stub suspend function | `coEvery { mock.method() } returns value` |
| Stub returning Unit | `every { mock.method() } just Runs` |
| Throw on stub | `every { mock.method() } throws MyException()` |
| Verify called | `verify { mock.method() }` |
| Verify suspend called | `coVerify { mock.method() }` |
| Verify never called | `verify(exactly = 0) { mock.method() }` |
| Capture argument | `val slot = slot<User>(); every { repo.save(capture(slot)) } returns ...` |
| Relaxed mock | `val mock = mockk<T>(relaxed = true)` |
| Spy | `val spy = spyk(realInstance)` |
