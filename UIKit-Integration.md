> [!IMPORTANT]
> This module is a case of studies that shows how you can extend Kotlin Routing to your context.

This module provides a way to work with UIKit UIViewControllers and route to them.

```kotlin
sourceSets {
    iosMain.dependencies {
        implementation("dev.programadorthi.routing:uikit:$version")
    }
}
```

## Install UIKit plugin

Installing the UIKit plugin needs to provide a [UINavigationController](https://developer.apple.com/documentation/uikit/uinavigationcontroller).

```kotlin
import dev.programadorthi.routing.darwin.UIKitPlugin
// ...

val router = routing {
    install(UIKitPlugin) {
        navigationController = YourUINavigationControllerInstance
    }
}
```

## Define controller handlers

```kotlin
val router = routing {
    controller(path = "...") {
        YourUIControllerInstance
    }
}
```

## Push a Controller

```kotlin
router.call(uri = "...", routeMethod = RouteMethod.Push)
```

## Replace a Controller

```kotlin
router.call(uri = "...", routeMethod = RouteMethod.Replace)
```

## Replace all Controllers

```kotlin
router.call(uri = "...", routeMethod = RouteMethod.ReplaceAll)
```

## Pop a Controller

```kotlin
router.popController()
// or animated
router.popController(animated = true)
```

Type-safe and other improvements are on the road.