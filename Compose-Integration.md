> [!IMPORTANT]
> This module is a case of studies that shows how you can extend Kotlin Routing to your context.

> [!IMPORTANT]
> There are a lot of **navigation** libraries like Voyager, Jetpack Navigation, Decompose, etc. If your project is full Compose Multiplatform they are all you need for routing and navigating. Kotlin routing is general purpose and not a replacing to them.

Compose Multiplatform is a reality for kotlin developers and it is loved by them. Support to compose is required to any library that target kotlin frontend development.

So this module extend route handle to return a composable instead of just handle it.

```kotlin
sourceSets {
    androidMain.dependencies {
        implementation("dev.programadorthi.routing:compose:$version")
    }
}
```

## Setup the composable

By the way that Compose works you need to use the Routing composable:

```kotlin
val router = routing {
    // ...
}

@Composable
fun App() {
    Routing(
        routing = router,
        startUri = "/start",
    )
}
```

## Define composable handlers

```kotlin
val router = routing {
    composable(path = "/start") {
        YourComposable()
    }
}
```

`composable` is a route handler on the hood and you can name it, change the route method, get call infos, and other behaviors as any route handler have.

## Pop a composable

There is an extension function that need to be called to pop a composable.
It works getting the previous route and invoking it.

### Call the pop function

```kotlin
import dev.programadorthi.routing.compose.pop
// ...

router.pop()
```

### Pop with result

```kotlin
import dev.programadorthi.routing.compose.pop
// ...

val router = routing {
    composable(path = "/previous-route") {
        val poppedCall = LocalRouting.current.poppedCall
        val value = poppedCall?.popResult<AnyValueInstance>()
        YouComposable(poppedValue = value)
    }
}

router.pop(result = AnyValueInstance)
```







