---
name: jfr-profiler
description: >
  Use this skill for all JVM Flight Recorder (JFR) and JVM profiling tasks in Kotlin + Spring Boot
  projects. Triggers include: configuring JFR recording via JVM flags or the Java API, writing
  custom JFR events in Kotlin, analyzing JFR recordings in JDK Mission Control (JMC), profiling
  CPU hotspots, memory allocations, GC pressure, thread contention, I/O latency, Spring Boot
  actuator integration with JFR, continuous profiling in production, Async Profiler as a JFR
  alternative, interpreting flame graphs, diagnosing memory leaks, GC tuning, and correlating
  JFR data with Micrometer metrics. Also use when the user mentions JFR, JMC, flight recorder,
  profiling, flame graphs, allocation profiling, GC analysis, CPU sampling, or safepoint analysis.
  Proactively apply this skill whenever performance investigation or JVM observability is discussed.
---

# JVM Flight Recorder (JFR) Profiling Skill

Covers JFR 3.x (JDK 11+) with custom events in Kotlin, Spring Boot integration, and JMC analysis.

---

## Quick Start — Enable JFR on a Spring Boot App

### Via JVM flags (recommended for production)

```bash
# Start recording immediately, dump on exit
java \
  -XX:StartFlightRecording=filename=app.jfr,duration=60s,settings=profile \
  -XX:FlightRecorderOptions=stackdepth=128 \
  -jar my-service.jar

# Continuous recording with fixed max size (production safe)
java \
  -XX:StartFlightRecording=name=continuous,maxsize=256m,maxage=1h,settings=default \
  -jar my-service.jar
```

### Via `jcmd` (attach to running JVM — no restart needed)

```bash
# Find PID
jcmd                                    # list all JVM processes

# Start recording
jcmd <pid> JFR.start name=myrecording settings=profile duration=60s filename=/tmp/app.jfr

# Dump a running continuous recording
jcmd <pid> JFR.dump name=continuous filename=/tmp/snapshot.jfr

# Check recording status
jcmd <pid> JFR.check

# Stop and dump
jcmd <pid> JFR.stop name=myrecording filename=/tmp/app.jfr
```

### Via Spring Boot Actuator endpoint (custom)

```kotlin
@RestController
@RequestMapping("/actuator/jfr")
class JfrActuatorController {

    @PostMapping("/start")
    fun startRecording(@RequestParam duration: Long = 60): ResponseEntity<String> {
        val recording = Recording(Configuration.getConfiguration("profile"))
        recording.name = "on-demand-${System.currentTimeMillis()}"
        recording.duration = java.time.Duration.ofSeconds(duration)
        recording.toDisk = true
        recording.destination = Paths.get("/tmp/${recording.name}.jfr")
        recording.start()
        return ResponseEntity.ok("Recording started: ${recording.name}")
    }
}
```

---

## Recording Settings — `default` vs `profile`

| Setting | Overhead | Use case |
|---|---|---|
| `default` | < 1% CPU | Always-on production continuous recording |
| `profile` | 2–5% CPU | Performance investigation, staging environments |
| Custom `.jfc` | Configurable | Tune specific event thresholds — see below |

**Custom settings file** (tune allocation profiling thresholds):

```xml
<!-- custom-profile.jfc — place in src/main/resources/ -->
<configuration version="2.0">
  <event name="jdk.ObjectAllocationInNewTLAB">
    <setting name="enabled">true</setting>
    <setting name="stackTrace">true</setting>
    <setting name="threshold">0 B</setting>   <!-- capture all allocations -->
  </event>
  <event name="jdk.CPUSample">
    <setting name="enabled">true</setting>
    <setting name="period">10 ms</setting>    <!-- sample every 10ms (default 20ms) -->
  </event>
  <event name="jdk.GarbageCollection">
    <setting name="enabled">true</setting>
    <setting name="threshold">0 ms</setting>
  </event>
  <event name="jdk.ThreadSleep">
    <setting name="enabled">true</setting>
    <setting name="threshold">10 ms</setting>
  </event>
  <event name="jdk.SocketRead">
    <setting name="enabled">true</setting>
    <setting name="threshold">10 ms</setting>
  </event>
  <event name="jdk.SocketWrite">
    <setting name="enabled">true</setting>
    <setting name="threshold">10 ms</setting>
  </event>
</configuration>
```

Use: `-XX:StartFlightRecording=settings=/path/to/custom-profile.jfc`

---

## Custom JFR Events in Kotlin

Define domain-specific events that appear directly in JMC recordings alongside JVM events:

```kotlin
import jdk.jfr.*

// ─── 1. Define a custom event ────────────────────────────────────────────────

@Name("com.example.UseCase")           // event type name in JMC
@Label("Use Case Execution")           // human-readable label
@Description("Tracks business use case execution time and outcome")
@Category("Application", "Use Cases")  // grouping in JMC event browser
@StackTrace(true)                      // capture call stack at emission
class UseCaseEvent : Event() {

    @Label("Use Case Name")
    lateinit var useCaseName: String

    @Label("Input Size")
    var inputSize: Int = 0

    @Label("Success")
    var success: Boolean = true

    @Label("Error Message")
    var errorMessage: String? = null
}

// ─── 2. Emit the event in a use case ─────────────────────────────────────────

@Service
class CreateOrderUseCase(
    private val orderRepository: OrderRepository,
    private val inventoryPort: InventoryPort
) {
    fun execute(command: CreateOrderCommand): OrderResult {
        val event = UseCaseEvent().also {
            it.begin()                              // start timing
            it.useCaseName = "CreateOrder"
            it.inputSize = command.items.size
        }
        return try {
            val order = buildOrder(command)
            inventoryPort.reserve(order)
            val saved = orderRepository.save(order)
            event.success = true
            OrderResult.Success(saved)
        } catch (ex: Exception) {
            event.success = false
            event.errorMessage = ex.message
            OrderResult.Failure(ex)
        } finally {
            event.commit()                          // emit (only if recording active)
        }
    }
}
```

### Higher-level helper (avoid boilerplate)

```kotlin
// Inline extension to wrap any block with a JFR event
inline fun <T : Event, R> T.record(name: String? = null, block: T.() -> R): R {
    begin()
    return try {
        block()
    } finally {
        if (name != null && this::class.getDeclaredField("useCaseName").trySetAccessible()) {
            // only works if field exists — use direct assignment in practice
        }
        commit()
    }
}

// Usage
val event = UseCaseEvent()
val result = event.record {
    useCaseName = "FetchDashboard"
    // ... work
}
```

### Custom HTTP request event for outbound calls

```kotlin
@Name("com.example.HttpClientCall")
@Label("HTTP Client Call")
@Category("Application", "HTTP")
class HttpClientCallEvent : Event() {
    @Label("Method") lateinit var method: String
    @Label("URL") lateinit var url: String
    @Label("Status Code") var statusCode: Int = 0
    @Label("Response Size (bytes)") var responseSize: Long = 0L
}

// Wrap a RestTemplate / WebClient call
fun <T> recordHttpCall(method: String, url: String, call: () -> ResponseEntity<T>): ResponseEntity<T> {
    val event = HttpClientCallEvent().also { it.begin(); it.method = method; it.url = url }
    return call().also { response ->
        event.statusCode = response.statusCodeValue
        event.responseSize = response.headers.contentLength
        event.commit()
    }
}
```

---

## Gradle Setup for JFR in Tests

```kotlin
// build.gradle.kts
tasks.withType<Test> {
    useJUnitPlatform()
    jvmArgs(
        "-XX:StartFlightRecording=filename=build/reports/jfr/test-recording.jfr," +
        "settings=profile,dumponexit=true",
        "-XX:FlightRecorderOptions=stackdepth=128"
    )
}

// Ensure output directory exists
tasks.test {
    doFirst { mkdir("build/reports/jfr") }
}
```

---

## Spring Boot Integration

### application.yml — configure JFR via Spring Boot 3.2+ actuator

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, jfr  # expose JFR endpoint if custom actuator present
  jfr:
    enabled: true
```

### Register JFR periodic event for Micrometer metrics correlation

```kotlin
@Name("com.example.MetricsSnapshot")
@Label("Application Metrics Snapshot")
@Category("Application", "Metrics")
@Period("10 s")                          // emit automatically every 10 seconds
class MetricsSnapshotEvent : Event() {
    @Label("Active Requests") var activeRequests: Int = 0
    @Label("Heap Used MB") var heapUsedMb: Long = 0
    @Label("Thread Count") var threadCount: Int = 0
}

@Component
class MetricsFlightRecorder(
    private val meterRegistry: MeterRegistry
) {
    @Scheduled(fixedDelay = 10_000)
    fun emitSnapshot() {
        val event = MetricsSnapshotEvent()
        event.begin()
        event.heapUsedMb = Runtime.getRuntime().let { (it.totalMemory() - it.freeMemory()) / 1_048_576 }
        event.threadCount = Thread.activeCount()
        event.activeRequests = meterRegistry.find("http.server.requests").gauge()?.value()?.toInt() ?: 0
        event.commit()
    }
}
```

---

## JDK Mission Control (JMC) — Key Analysis Views

| View | Where to find it | What to look for |
|---|---|---|
| **Method Profiling** | Automated Analysis → Hot Methods | Top CPU-consuming methods; look for unexpected Spring proxy overhead |
| **Allocation Profiling** | Memory → Allocation | Classes allocating most heap; common offender: String, byte[], HttpEntity |
| **GC Analysis** | Memory → Garbage Collections | GC pause duration, frequency; G1 region evacuation failures |
| **Thread Analysis** | Threads → Thread Dumps | Lock contention, blocked threads, deadlocks |
| **I/O Profiling** | I/O → Socket/File Read/Write | Slow external calls, database roundtrips |
| **CPU Load** | Threads → CPU Load | JVM vs system CPU — gaps indicate I/O-bound workload |
| **Flame Graph** | Method Profiling → Flame Graph tab | Self-time hotspots; widest boxes are the bottleneck |
| **Lock Instances** | Threads → Lock Instances | Most contended monitors; `synchronized` vs `ReentrantLock` |
| **Safepoint Analysis** | JVM Internals → Safepoints | STW pauses; high `Time To Safepoint` = too many threads or slow safepoint |

---

## Async Profiler — Lightweight Alternative

Async Profiler samples at the OS level (perf events), bypasses JVM safepoints, and generates flame graphs directly:

```bash
# Download: https://github.com/async-profiler/async-profiler/releases

# Profile for 30s, output flame graph
./asprof -d 30 -f /tmp/flamegraph.html <pid>

# CPU + allocation combined
./asprof -e cpu,alloc -d 30 -f /tmp/combined.html <pid>

# Output JFR format (loadable in JMC)
./asprof -d 30 -o jfr -f /tmp/async.jfr <pid>

# Wall-clock profiling (includes I/O wait — great for reactive/coroutine apps)
./asprof -e wall -d 30 -f /tmp/wall.html <pid>
```

> **Use Async Profiler when:**
> - You need wall-clock profiling for coroutines/reactive code (JFR CPU samples miss sleeping coroutines)
> - You want allocation profiling with near-zero overhead
> - You need native frame profiling (C/C++ code called from JVM)

---

## Common JFR Findings and Fixes

| Symptom in JFR | Likely Cause | Fix |
|---|---|---|
| High allocation in `ObjectAllocationInNewTLAB` from DTO classes | Too many short-lived objects | Use value objects, reduce DTO copies in mapper chain |
| Long GC pauses > 200ms | Old gen filling up or humongous allocations | Tune `G1HeapRegionSize`, reduce large object allocations |
| High `MonitorEnter` contention | Shared mutable state, unintentional `synchronized` | Replace with `ConcurrentHashMap`, lock striping, or coroutine `Mutex` |
| `SocketRead` > 100ms on DB connections | Slow queries or pool exhaustion | Add `EXPLAIN ANALYZE`, tune Hikari `connectionTimeout` + `maximumPoolSize` |
| High `Time To Safepoint` | Many threads or native code not reaching safepoint | Reduce thread count, check JNI calls |
| CPU samples concentrated in Spring proxies | Excessive AOP / too many `@Around` advices | Profile whether advice is needed; consider compile-time weaving |
| Coroutine continuations not visible in CPU samples | JFR samples only runnable threads | Switch to Async Profiler wall-clock mode for coroutine analysis |

---

## Production-Safe Continuous Profiling Config

```bash
# Safe for production — < 1% overhead, 1h rolling window, max 256MB on disk
java \
  -XX:StartFlightRecording=name=production,\
settings=default,\
maxsize=256m,\
maxage=1h,\
disk=true,\
path-to-gc-roots=false \
  -XX:+UnlockDiagnosticVMOptions \
  -XX:FlightRecorderOptions=stackdepth=64,memorysize=64m \
  -jar my-service.jar
```

**Dump on demand** (from ops tooling, no restart):
```bash
jcmd <pid> JFR.dump name=production filename=/var/log/jfr/$(date +%Y%m%d-%H%M%S).jfr
```

---

## Reference Files

- `references/jmc-walkthrough.md` — step-by-step JMC analysis guide for Spring Boot recordings
- `references/gc-tuning.md` — G1GC / ZGC tuning based on JFR GC events
- `references/coroutine-profiling.md` — wall-clock profiling for Kotlin coroutines with Async Profiler
