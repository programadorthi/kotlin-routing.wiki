The [StatusPages](https://github.com/programadorthi/kotlin-routing/tree/main/status-pages) plugin allows your application appropriately handle any failure state based on a thrown exception.

```kotlin
sourceSets {
    commonMain.dependencies {
        implementation("dev.programadorthi.routing:status-pages:$version")
    }
}
```

## Exceptions﻿

The **exception** handler allows you to handle calls that result in a **Throwable** exception:

```kotlin
val router = routing {
    install(StatusPages) {
        exception<Throwable> { call, cause ->
            if (cause is AuthorizationException) {
                call.redirectToPath(path = "/login")
            } else {
                // ...
            }
        }
    }
}
```
