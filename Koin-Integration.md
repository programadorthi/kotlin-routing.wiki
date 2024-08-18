> [!IMPORTANT]
> This module is a case of studies that shows how you can extend Kotlin Routing to your context.

[Koin](https://github.com/InsertKoinIO/koin) module brings the power of dependency injection to get instances while handling to a route.

```kotlin
sourceSets {
    androidMain.dependencies {
        implementation("dev.programadorthi.routing:koin:$version")
    }
}
```

## Install the Koin plugin

Installing the `Koin` tells the Routing how to provide a DI Graph to the routes that can get instances.

```kotlin
import dev.programadorthi.routing.koin.Koin
// ...

val router = routing {
    install(Koin) {
        setup {
            // add your Koin modules here
        }
    }
}
```

## Getting instances

```kotlin
import dev.programadorthi.routing.koin.ext.inject
// ...

val router = routing {
    handle(path = "...") {
        val value: Type by inject()
    }
}
```

## Getting the DI instance

```kotlin
import dev.programadorthi.routing.koin.ext.getKoin
// ...

val router = routing {
    handle(path = "...") {
        getKoin() // Koin instance
    }
}
```

## Sharing same graph

```kotlin
import dev.programadorthi.routing.koin.ext.getKoin
import dev.programadorthi.routing.koin.Koin
// ...

val parent = routing {
    install(Koin) {
        setup {
            // add your Koin modules here
        }
    }
}

val feature = routing(parent = parent, ...) {
    // Getting parent Koin instance and loading feature modules
    getKoin().loadModules(...)
}
```

## Reusing an existent graph

```kotlin
import dev.programadorthi.routing.koin.KoinIsolated
import org.koin.core.context.startKoin
// ...

val externalDI = startKoin {
    // ...
}

val router = routing {
    install(KoinIsolated) {
        setup(koinApplication = externalDI) {}
    }
}
```

## Isolated graphs

```kotlin
import dev.programadorthi.routing.koin.Koin
import dev.programadorthi.routing.koin.KoinIsolated
// ...

val parent = routing {
    install(Koin) {
        setup {
            // parent graph don't know about feature graph
        }
    }
}

val feature = routing(parent = parent, ...) {
    install(KoinIsolated) {
        setup {
            // feature graph don't know about parent graph
        }
    }
}
```

