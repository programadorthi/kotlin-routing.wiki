A compile-time routes generator.

```kotlin
import dev.programadorthi.routing.generated.configure

@Route(path = "/create")
fun something() {
    // ...
}

val router = routing {
    configure()
}

router.call(uri = "/create")
```

## Setup

Using [ksp](https://github.com/google/ksp)

`settings.gradle`

```groovy
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

`build.gradle`

```groovy
plugins {
    kotlin("multiplatform")
    id("com.google.devtools.ksp") version "2.0.10-1.0.24"
    id("dev.programadorthi.routing") version <routing-version>
}

kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation("dev.programadorthi.routing:ksp-core-annotations:<routing-version>")
                // other dependency as core, compose, voyager, etc.
            }
        }
    }
}
```

## Usage
> [!IMPORTANT]
> A function must be top-level 

```kotlin
@Route(path = "/create")
fun something() {
    // ...
}
```

### Path parameters
> By default function parameters must match to path parameters

```kotlin
@Route(path = "/create/{id}")
fun something(id: Int) {
    // ...
}
```

A custom name can be used applying annotation `@Path`

```kotlin
import dev.programadorthi.routing.annotation.Path

@Route(path = "/create/{id}")
fun something(@Path("id") userId: Int) {
    // ...
}
```

### Optional path parameter

```kotlin
@Route(path = "/create/{id?}")
fun something(id: Int?) {
    // ...
}
```

### Named route

```kotlin
@Route(path = "/path/{name}", name = "named")
fun something(name: String) {
    //...
}
```

### Receive a body

```kotlin
import dev.programadorthi.routing.annotation.Body

@Route("/with-body")
fun something(@Body user: User) {
    //...
}
```

Optional body

```kotlin
import dev.programadorthi.routing.annotation.Body

@Route("/with-body")
fun something(@Body user: User?) {
    //...
}
```

More ways to use `@Route` annotation checkout the [Routes sample](https://github.com/programadorthi/kotlin-routing/blob/main/samples/ksp-sample/src/commonMain/kotlin/dev/programadorthi/routing/sample/Routes.kt).

## Compose Integration

`@Composable` top-level function can be annotated as well to route to it.

`build.gradle`

```groovy
kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation("dev.programadorthi.routing:ksp-core-annotations:<routing-version>")
                implementation("dev.programadorthi.routing:compose:<routing-version>")
            }
        }
    }
}
```

> [!IMPORTANT]
> A composable function must be top-level 

```kotlin
@Route(path = "/create")
@Composable
fun something() {
    // ...
}
```

More ways to use `@Route` annotation with `@Composable` functions checkout the [Composables sample](https://github.com/programadorthi/kotlin-routing/blob/main/samples/ksp-sample/src/commonMain/kotlin/dev/programadorthi/routing/sample/Composables.kt).

## Voyager Integration

Voyager `Screen` can be annotated as well to route to it.

`build.gradle`

```groovy
kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation("dev.programadorthi.routing:ksp-core-annotations:<routing-version>")
                implementation("dev.programadorthi.routing:voyager:<routing-version>")
            }
        }
    }
}
```

Just apply the annotation to a `Screen` to handle it:

```kotlin
@Route("/screen")
class MyScreen : Screen {
    @Composable
    override fun Content() {
        //...
    }
}
```

### Multiple routes to the same Screen

```kotlin
@Route("/screen")
class MyScreen : Screen {

    @Route("/screen/{id}")
    constructor(id: Int) : this()

    @Route("/screen/user")
    constructor(@Body user: User?) : this()

    @Composable
    override fun Content() {
        //...
    }
}
```

More ways to use `@Route` annotation with `Screen` checkout the [Screens sample](https://github.com/programadorthi/kotlin-routing/blob/main/samples/ksp-sample/src/commonMain/kotlin/dev/programadorthi/routing/sample/Screens.kt).
