---
name: gradle-version-catalog
description: >
  Use this skill for any task involving Gradle build scripts with Kotlin DSL (build.gradle.kts) and
  Gradle Version Catalogs (libs.versions.toml). Triggers include: setting up or editing a version
  catalog, adding dependencies or plugins to build.gradle.kts, configuring multi-module Gradle projects,
  troubleshooting dependency resolution, BOMs, platform dependencies, convention plugins, and buildSrc
  or composite builds. Also use when migrating from Groovy DSL or legacy dependency strings to
  Kotlin DSL + catalog. If the user mentions any of: Gradle, build.gradle.kts, libs.versions.toml,
  version catalog, buildSrc, convention plugin, dependency management — use this skill immediately.
---

# Gradle Version Catalog + Kotlin DSL Skill

## Core Principles

- **Always** use `libs.versions.toml` as the single source of truth for versions.
- **Always** use Kotlin DSL (`build.gradle.kts`, `settings.gradle.kts`) — never Groovy.
- **Never** hardcode version strings inside `build.gradle.kts`; all versions belong in the catalog.
- Prefer `api` vs `implementation` intentionally; default to `implementation` unless API leakage is required.
- Use `platform()` / `enforcedPlatform()` for BOM imports (Spring Boot BOM, Spring Cloud BOM).

---

## Standard Project Layout

```
root/
├── gradle/
│   └── libs.versions.toml          ← single version catalog
├── buildSrc/                        ← convention plugins (optional)
│   ├── build.gradle.kts
│   └── src/main/kotlin/
│       └── my-spring-conventions.gradle.kts
├── settings.gradle.kts
├── build.gradle.kts                 ← root build (plugins block only, apply false)
└── app/
    └── build.gradle.kts
```

---

## libs.versions.toml — Canonical Template

```toml
[versions]
kotlin            = "2.0.21"
spring-boot       = "3.3.5"
spring-dependency = "1.1.6"
coroutines        = "1.8.1"
kotest            = "5.9.1"
mockk             = "1.13.12"
testcontainers    = "1.20.2"
jackson           = "2.17.2"
arrow             = "1.2.4"

[libraries]
# Kotlin
kotlin-stdlib               = { module = "org.jetbrains.kotlin:kotlin-stdlib" }
kotlin-reflect              = { module = "org.jetbrains.kotlin:kotlin-reflect" }
kotlinx-coroutines-core     = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-core",     version.ref = "coroutines" }
kotlinx-coroutines-reactor  = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-reactor",  version.ref = "coroutines" }
kotlinx-coroutines-test     = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-test",     version.ref = "coroutines" }

# Spring — version managed via BOM, no version.ref here
spring-boot-starter-web       = { module = "org.springframework.boot:spring-boot-starter-web" }
spring-boot-starter-webflux   = { module = "org.springframework.boot:spring-boot-starter-webflux" }
spring-boot-starter-data-jpa  = { module = "org.springframework.boot:spring-boot-starter-data-jpa" }
spring-boot-starter-validation = { module = "org.springframework.boot:spring-boot-starter-validation" }
spring-boot-starter-test      = { module = "org.springframework.boot:spring-boot-starter-test" }
spring-boot-testcontainers    = { module = "org.springframework.boot:spring-boot-testcontainers" }

# Testcontainers
testcontainers-junit      = { module = "org.testcontainers:junit-jupiter" }
testcontainers-postgresql = { module = "org.testcontainers:postgresql" }

# Testing
mockk                = { module = "io.mockk:mockk",                   version.ref = "mockk" }
kotest-runner-junit5 = { module = "io.kotest:kotest-runner-junit5",   version.ref = "kotest" }
kotest-assertions    = { module = "io.kotest:kotest-assertions-core", version.ref = "kotest" }
kotest-spring        = { module = "io.kotest.extensions:kotest-extensions-spring", version = "1.3.0" }

# Jackson
jackson-module-kotlin = { module = "com.fasterxml.jackson.module:jackson-module-kotlin", version.ref = "jackson" }

# Arrow (FP)
arrow-core = { module = "io.arrow-kt:arrow-core", version.ref = "arrow" }

[bundles]
coroutines     = ["kotlinx-coroutines-core", "kotlinx-coroutines-reactor"]
testing        = ["spring-boot-starter-test", "mockk", "kotest-runner-junit5", "kotest-assertions", "kotest-spring"]
testcontainers = ["testcontainers-junit", "testcontainers-postgresql"]

[plugins]
kotlin-jvm        = { id = "org.jetbrains.kotlin.jvm",               version.ref = "kotlin" }
kotlin-spring     = { id = "org.jetbrains.kotlin.plugin.spring",     version.ref = "kotlin" }
kotlin-jpa        = { id = "org.jetbrains.kotlin.plugin.jpa",        version.ref = "kotlin" }
spring-boot       = { id = "org.springframework.boot",               version.ref = "spring-boot" }
spring-dependency = { id = "io.spring.dependency-management",        version.ref = "spring-dependency" }
```

---

## settings.gradle.kts

```kotlin
rootProject.name = "my-service"

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { mavenCentral() }
}

include(":app")
// include(":domain", ":infrastructure")
```

> The version catalog at `gradle/libs.versions.toml` is auto-discovered by Gradle 7.4+.
> Only add an explicit `versionCatalogs { }` block if you need a custom path or multiple catalogs.

---

## Root build.gradle.kts

```kotlin
plugins {
    alias(libs.plugins.kotlin.jvm)        apply false
    alias(libs.plugins.kotlin.spring)     apply false
    alias(libs.plugins.kotlin.jpa)        apply false
    alias(libs.plugins.spring.boot)       apply false
    alias(libs.plugins.spring.dependency) apply false
}
```

---

## Module build.gradle.kts (Spring Boot app)

```kotlin
plugins {
    alias(libs.plugins.kotlin.jvm)
    alias(libs.plugins.kotlin.spring)
    alias(libs.plugins.kotlin.jpa)        // only for JPA modules
    alias(libs.plugins.spring.boot)
    alias(libs.plugins.spring.dependency)
}

group = "com.example"
version = "0.0.1-SNAPSHOT"

kotlin {
    jvmToolchain(21)
    compilerOptions {
        freeCompilerArgs.addAll("-Xjsr305=strict")
    }
}

dependencyManagement {
    imports {
        mavenBom(org.springframework.boot.gradle.plugin.SpringBootPlugin.BOM_COORDINATES)
    }
}

dependencies {
    implementation(libs.kotlin.stdlib)
    implementation(libs.kotlin.reflect)
    implementation(libs.spring.boot.starter.web)      // swap for webflux if reactive
    implementation(libs.jackson.module.kotlin)
    implementation(libs.bundles.coroutines)

    testImplementation(libs.bundles.testing)
    testImplementation(libs.bundles.testcontainers)
    testImplementation(libs.kotlinx.coroutines.test)
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

---

## Convention Plugins (buildSrc) — Multi-Module Projects

**buildSrc/build.gradle.kts**
```kotlin
plugins { `kotlin-dsl` }
repositories { mavenCentral() }
dependencies {
    implementation("org.jetbrains.kotlin:kotlin-gradle-plugin:2.0.21")
    implementation("org.springframework.boot:spring-boot-gradle-plugin:3.3.5")
    implementation("io.spring.gradle:dependency-management-plugin:1.1.6")
}
```

**buildSrc/src/main/kotlin/my-spring-conventions.gradle.kts**
```kotlin
plugins {
    id("org.jetbrains.kotlin.jvm")
    id("org.jetbrains.kotlin.plugin.spring")
    id("org.springframework.boot")
    id("io.spring.dependency-management")
}
kotlin {
    jvmToolchain(21)
    compilerOptions { freeCompilerArgs.addAll("-Xjsr305=strict") }
}
tasks.withType<Test> { useJUnitPlatform() }
```

Each sub-module then only needs: `plugins { id("my-spring-conventions") }`

---

## Common Gotchas

| Issue | Fix |
|---|---|
| `Unresolved reference: libs` in build script | Ensure catalog file is at `gradle/libs.versions.toml` (auto-discovered) |
| Plugin version conflicts with Spring BOM | Declare plugins with `apply false` on root; apply only in leaf modules |
| BOM not overriding transitive version | Use `enforcedPlatform()` instead of `platform()` |
| `kotlin.jvmToolchain` vs `javaVersion` | Always prefer `jvmToolchain(21)` — sets compiler target + JDK consistently |
| `buildSrc` vs composite build | `buildSrc` is simpler for convention plugins; use composite builds for shared libraries |
| Testcontainers version mismatch with Spring Boot | Import `testcontainers-bom` via `enforcedPlatform` or rely on Spring Boot BOM which manages TC |
