Kotlin Routing is the Ktor Server routing system ported to be a multiplatform routing system. The project was inspired before Ktor Server be converted to be multiplatform but it routing system still a specific server behavior.

Please, don't think kotlin routing as a navigation library. There is some integrations to navigation libraries or you can connect your own behavior to a route, but think it as a routing system where you define a route and invoke it only.

A basic sample:
```kotlin
val router = routing {
    handle(path = "/hello") {
        // Handle the call to the routing "/hello"
    }
}

// And to call hello route
router.call(uri = "/hello")
```

This basic sample is not enough to show the power of Kotlin Routing.