> [!IMPORTANT]
> This module is a case of studies that shows how you can extend Kotlin Routing to your context.

Maybe you need a routing system to provide HTML DOM elements in a WEB application.

```kotlin
sourceSets {
    androidMain.dependencies {
        implementation("dev.programadorthi.routing:javascript:$version")
    }
}
```

## Setup the application

To get DOM Element based on routing you need to render based in the Routing instance.

```kotlin
import dev.programadorthi.routing.javascript.render
// ...

val router = routing {
    // ...
}

fun main() {
    render(
        routing = router,
        root = document.getElementById("root") ?: document.create.div(),
        initial = document.create.h1 {
            +"I am the initial content"
        }
    )
}
```

## Define javascript handlers

```kotlin
import dev.programadorthi.routing.javascript.jsRoute
// ...

val router = routing {
    jsRoute(path = "/page1") {
        // return a HTML element
    }
}
```

## Push an Element

```kotlin
router.call(uri = "...")

// or
import dev.programadorthi.routing.javascript.push
// ...
router.push(path = "...")

// or by name
import dev.programadorthi.routing.javascript.pushNamed
// ...
router.pushNamed(name = "...")
```

## Replacing an Element

```kotlin
import dev.programadorthi.routing.javascript.replace
// ...
router.replace(path = "...")

// or by name
import dev.programadorthi.routing.javascript.replaceNamed
// ...
router.replaceNamed(name = "...")
```

## Replacing all Elements

```kotlin
import dev.programadorthi.routing.javascript.replaceAll
// ...
router.replaceAll(path = "...")

// or by name
import dev.programadorthi.routing.javascript.replaceAllNamed
// ...
router.replaceAllNamed(name = "...")
```

## Pop an Element

```kotlin
import dev.programadorthi.routing.javascript.pop
// ...
router.pop()
```

## Neglect a route

Sometimes you need to navigate to a route but avoid put it on the stack and avoid a back navigation.

```kotlin
router.push(..., neglect = true)
```
