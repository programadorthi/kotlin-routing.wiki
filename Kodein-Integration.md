> [!IMPORTANT]
> This module is a case of studies that shows how you can extend Kotlin Routing to your context.

[Kodein](https://github.com/kosi-libs/Kodein) module brings the power of dependency injection to get instances while handling to a route.

```kotlin
sourceSets {
    androidMain.dependencies {
        implementation("dev.programadorthi.routing:kodein:$version")
    }
}
```

## Install the Kodein plugin

Installing the `DIPlugin` tells the Routing how to provide a DI Graph to the routes that can get instances.

```kotlin
import dev.programadorthi.routing.kodein.DIPlugin
// ...

val router = routing {
    install(DIPlugin) {
        // declare your kodein binds here
    }
}
```

## Getting instances

```kotlin
import dev.programadorthi.routing.kodein.ext.instance
// ...

val router = routing {
    handle(path = "...") {
        val value: Type by instance()
    }
}
```

## Getting the DI instance

```kotlin
import dev.programadorthi.routing.kodein.closestDI
// ...

val router = routing {
    handle(path = "...") {
        closestDI() // lazy di instance
    }
}
```

## Isolated DI Graph

```kotlin
import dev.programadorthi.routing.kodein.DIPlugin
import dev.programadorthi.routing.kodein.subDI
// ...

val parent = routing {
    install(DIPlugin) {
        // declare your kodein binds here
    }
}

val feature = routing(parent = parent, ...) {
    subDI {
        // exclusive feature graph that extends parent graph
    }
}
```

## Reusing an existent graph

```kotlin
import dev.programadorthi.routing.kodein.DIPlugin
import org.kodein.di.DI
// ...

val externalDI: DI = // ...

val router = routing {
    install(DIPlugin) {
        extend(externalDI)
    }
}
```

