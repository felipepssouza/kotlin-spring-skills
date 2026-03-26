---
name: gatling-performance
description: >
  Use this skill for all Gatling load and performance testing tasks in Kotlin + Spring Boot projects.
  Triggers include: writing Gatling simulations in Kotlin DSL, configuring load profiles (ramp-up,
  constant, spike, stress, soak), setting up Gatling with Gradle, defining scenarios and feeders,
  using checks and assertions, configuring reports, integrating Gatling with CI/CD, interpreting
  Gatling HTML reports and percentile metrics, and tuning JVM settings for test execution.
  Also use when asked about throughput, latency, p95/p99 percentiles, response time SLAs,
  concurrent users, requests per second, or performance regression gates. If the user mentions
  Gatling, load testing, stress testing, performance testing, or simulation — use this skill immediately.
---

# Gatling Performance Testing Skill

Covers Gatling 3.x with **Kotlin DSL** for Spring Boot services.

---

## Gradle Setup

Add to `gradle/libs.versions.toml`:

```toml
[versions]
gatling = "3.11.5"

[libraries]
gatling-app          = { module = "io.gatling:gatling-app",                     version.ref = "gatling" }
gatling-charts       = { module = "io.gatling.highcharts:gatling-charts-highcharts", version.ref = "gatling" }

[plugins]
gatling = { id = "io.gatling.gradle", version.ref = "gatling" }
```

**build.gradle.kts** (Gatling module or `:load-tests` submodule):

```kotlin
plugins {
    alias(libs.plugins.kotlin.jvm)
    alias(libs.plugins.gatling)
}

gatling {
    // JVM options for the Gatling process
    jvmArgs = listOf(
        "-server",
        "-Xmx1G",
        "-XX:+UseG1GC",
        "-XX:+ParallelRefProcEnabled",
        "-XX:MaxInlineLevel=20",
        "-XX:MaxTrivialSize=12"
    )
    // Logging level during simulation
    logLevel = "WARN"
}

dependencies {
    gatling(libs.gatling.app)
    gatling(libs.gatling.charts)
}
```

Run with: `./gradlew gatlingRun` or a specific simulation: `./gradlew gatlingRun-simulations.UserJourneySimulation`

---

## Project Layout

```
src/
└── gatling/
    ├── kotlin/
    │   └── simulations/
    │       ├── UserJourneySimulation.kt      ← main simulation
    │       ├── CreateOrderSimulation.kt
    │       └── spikes/
    │           └── SpikeLoadSimulation.kt
    └── resources/
        ├── gatling.conf                      ← Gatling config
        ├── logback-test.xml
        └── data/
            ├── users.csv                     ← feeders
            └── orders.json
```

---

## Anatomy of a Simulation

```kotlin
package simulations

import io.gatling.javaapi.core.*
import io.gatling.javaapi.core.CoreDsl.*
import io.gatling.javaapi.http.HttpDsl.*
import java.time.Duration

class UserJourneySimulation : Simulation() {

    // 1 ─ HTTP Protocol
    private val httpProtocol = http
        .baseUrl("http://localhost:8080")
        .acceptHeader("application/json")
        .contentTypeHeader("application/json")
        .userAgentHeader("Gatling/Performance-Test")
        .connectionHeader("keep-alive")
        .warmUp("http://localhost:8080/actuator/health")  // warm up before load

    // 2 ─ Feeder (external data source)
    private val userFeeder = csv("data/users.csv").circular()

    // 3 ─ Reusable chain steps
    private val authenticate = exec(
        http("POST /auth/token")
            .post("/auth/token")
            .body(StringBody("""{"username":"#{username}","password":"#{password}"}"""))
            .check(
                status().`is`(200),
                jsonPath("$.token").saveAs("authToken")
            )
    )

    // 4 ─ Scenario
    private val userJourney = scenario("User Journey")
        .feed(userFeeder)
        .exec(authenticate)
        .pause(1)
        .exec(
            http("GET /api/users/me")
                .get("/api/users/me")
                .header("Authorization", "Bearer #{authToken}")
                .check(status().`is`(200))
        )
        .pause(Duration.ofMillis(500), Duration.ofSeconds(2))  // random pause
        .exec(
            http("POST /api/orders")
                .post("/api/orders")
                .header("Authorization", "Bearer #{authToken}")
                .body(StringBody("""{"productId":"#{productId}","quantity":1}"""))
                .check(
                    status().`is`(201),
                    jsonPath("$.orderId").saveAs("orderId")
                )
        )

    // 5 ─ Load profile + assertions
    init {
        setUp(
            userJourney.injectOpen(
                nothingFor(5),                    // let app warm up
                atOnceUsers(5),                   // smoke: 5 users instantly
                rampUsers(50).during(30),         // ramp to 50 over 30s
                constantUsersPerSec(10.0).during(60),  // sustain 10 rps for 60s
                rampUsersPerSec(10.0).to(50.0).during(60) // ramp RPS
            )
        )
            .protocols(httpProtocol)
            .assertions(
                global().responseTime().percentile(95).lt(500),   // p95 < 500ms
                global().responseTime().percentile(99).lt(1000),  // p99 < 1s
                global().successfulRequests().percent().gte(99.0),// 99% success
                global().requestsPerSec().gte(10.0)               // min throughput
            )
    }
}
```

---

## Load Profile Patterns

### Smoke Test — verify basic functionality
```kotlin
injectOpen(atOnceUsers(1))
```

### Average Load — normal expected traffic
```kotlin
injectOpen(
    nothingFor(10),
    rampUsers(50).during(60),
    constantUsersPerSec(10.0).during(300)
)
```

### Stress Test — push beyond capacity to find breaking point
```kotlin
injectOpen(
    rampUsersPerSec(1.0).to(100.0).during(Duration.ofMinutes(10))
)
```

### Spike Test — sudden burst, then return to normal
```kotlin
injectOpen(
    constantUsersPerSec(10.0).during(60),
    atOnceUsers(200),                         // spike
    constantUsersPerSec(10.0).during(120)     // recovery
)
```

### Soak Test — sustained load to reveal memory leaks / resource exhaustion
```kotlin
injectOpen(
    rampUsers(30).during(60),
    constantUsersPerSec(5.0).during(Duration.ofHours(2))
)
```

### Closed Model (fixed concurrency) — when connection pool size matters
```kotlin
injectClosed(
    constantConcurrentUsers(20).during(120),
    rampConcurrentUsers(20).to(100).during(60)
)
```

---

## Feeders

```kotlin
// CSV — circular repeats from beginning
val csvFeeder = csv("data/users.csv").circular()

// JSON
val jsonFeeder = jsonFile("data/orders.json").random()

// Programmatic — generate data inline
val idFeeder = generateContiguousIds().map { id -> mapOf("userId" to id) }

// Custom Kotlin feeder
val customFeeder: FeederBuilder<String> = feed(
    generateSequence { mapOf("traceId" to java.util.UUID.randomUUID().toString()) }.iterator()
)
```

**users.csv format:**
```csv
username,password,productId
alice,pass123,PROD-001
bob,pass456,PROD-002
```

---

## Checks and Assertions Reference

```kotlin
// Status code
.check(status().`is`(200))
.check(status().in(200, 201, 204))

// JSON path — extract and save
.check(jsonPath("$.id").saveAs("userId"))
.check(jsonPath("$.items.size()").ofInt().gte(1))

// Response body contains
.check(bodyString().contains("orderId"))

// Header
.check(header("Content-Type").is("application/json"))

// Response time (per-request check — distinct from global assertions)
.check(responseTimeInMillis().lte(2000))

// Global simulation assertions
global().responseTime().max().lt(2000)
global().responseTime().mean().lt(300)
global().responseTime().percentile(95).lt(500)
global().responseTime().percentile(99).lt(1000)
global().failedRequests().count().lt(5L)
global().successfulRequests().percent().gte(99.5)
global().requestsPerSec().gte(50.0)

// Per-request group assertions
forAll().responseTime().percentile(95).lt(800)
details("POST /api/orders").responseTime().percentile(99).lt(1500)
```

---

## Session Variables and Conditional Logic

```kotlin
val scenario = scenario("Conditional Flow")
    .feed(userFeeder)
    .exec(authenticate)
    .doIf { session -> session.getString("role") == "admin" } {
        exec(http("GET /admin/dashboard").get("/admin/dashboard")
            .check(status().`is`(200)))
    }
    .doIfOrElse { session -> session.getBoolean("hasPremium") == true } {
        exec(http("GET /premium-content").get("/premium-content"))
    } {
        exec(http("GET /basic-content").get("/basic-content"))
    }
    .repeat(3) {
        exec(http("GET /api/products").get("/api/products"))
            .pause(1)
    }
```

---

## WebSocket Support (for WebFlux SSE / WS endpoints)

```kotlin
val wsScenario = scenario("WebSocket Load")
    .exec(
        ws("Connect WS").connect("/ws/events")
    )
    .pause(1)
    .exec(
        ws("Send message")
            .sendText("""{"type":"subscribe","channel":"orders"}""")
            .await(10) {
                ws.checkTextMessage("check event")
                    .check(jsonPath("$.type").`is`("order.created"))
            }
    )
    .exec(ws("Close WS").close())
```

---

## gatling.conf Tuning

```hocon
gatling {
  core {
    outputDirectoryBaseName = "results"
    runDescription = "API Load Test"
    encoding = "utf-8"
    elFileBodiesCacheMaxCapacity = 200
  }
  http {
    maxConnectionsPerHost = 6
    shareConnections = false
    warmUpUrl = "http://localhost:8080/actuator/health"
    ssl {
      useOpenSsl = true
    }
  }
  data {
    writers = [console, file, graphite]
    console {
      light = false
      writePeriod = 5
    }
  }
}
```

---

## CI/CD Integration (GitHub Actions)

```yaml
- name: Start application
  run: ./gradlew bootRun &
  
- name: Wait for health
  run: |
    for i in {1..30}; do
      curl -sf http://localhost:8080/actuator/health && break
      sleep 2
    done

- name: Run load tests
  run: ./gradlew gatlingRun

- name: Upload Gatling report
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: gatling-report
    path: build/reports/gatling/
```

---

## Reading Gatling Reports — Key Metrics

| Metric | What it means | Typical SLA |
|---|---|---|
| **p50 (median)** | 50% of requests completed within this time | < 200ms |
| **p95** | 95% of requests completed within this time | < 500ms |
| **p99** | 99% of requests completed within this time | < 1000ms |
| **Max** | Worst single request — indicates tail latency issues | < 2000ms |
| **Mean** | Average — misleading if distribution is skewed; use percentiles | Reference only |
| **Throughput (RPS)** | Actual requests per second delivered | ≥ target load |
| **KO %** | Percentage of failed requests | < 1% |
| **Active users** | Concurrent users at each second — shapes the load curve | Match expected concurrency |

> **Red flags in reports:**
> - p99 >> p95 (long tail latency — likely I/O bottleneck or GC pauses)
> - Throughput drops before user count peaks (app is saturated)
> - KO% rises with user count (connection pool exhaustion or timeout misconfiguration)
> - Mean response time climbs linearly with users (no queuing, just slow processing)

---

## Reference Files

- `references/gradle-multimodule.md` — setting up a dedicated `:load-tests` Gradle submodule
- `references/report-interpretation.md` — detailed guide to reading Gatling HTML reports
- `references/ci-thresholds.md` — recommended SLA thresholds per endpoint category
