Kotlin Routing provides the [Resources Plugin](https://github.com/programadorthi/kotlin-routing/tree/main/resources) that allows you to implement type-safe [routing](https://github.com/programadorthi/kotlin-routing/wiki/Routing). To accomplish this, you need to create a class that should act as a typed route and then annotate this class using the `@Resource` keyword. Note that the `@Resource` annotation has `@Serializable` behavior provided by the `kotlinx.serialization` library.

```kotlin
sourceSets {
    commonMain.dependencies {
        implementation("dev.programadorthi.routing:resources:$version")
    }
}
```

## Install Resources﻿

To install the Resources plugin to the application, pass it to the install function. The code snippets below show how to install Resources...

```kotlin
val router = routing {
    install(Resources)
    // ...
}
```

## Create resource classes﻿

The same as oficial docs [Create resource classes﻿](https://ktor.io/docs/server-resources.html#resource_classes)

## Define route handlers﻿

To define a route handler for a typed resource, you need to pass a resource class to a handle function. For example, a route handler below responds on the `/articles` path.

```kotlin
@Resource("/articles")
class Articles()

val router = routing {
    install(Resources)
    
    handle<Articles> { articles ->
        // handle any call to Articles
    }
}
```

The example below shows how to define route handlers for the Articles resource created in [Example: A resource for CRUD operations](https://ktor.io/docs/server-resources.html#example_crud). Note that inside the route handler you can access the Article as a parameter and obtain its property values.

```kotlin
val router = routing {
    install(Resources)
    
    handle<Articles> { article ->
        // Get all articles ...
    }
    handle<Articles.New> {
        // Show a page with fields for creating a new article ...
    }
    handle<Articles>(method = RouteMethod("SAVE")) {
        // Save an article ...
    }
    handle<Articles.Id> { article ->
        // Show an article with id ${article.id} ...
    }
    handle<Articles.Id.Edit> { article ->
        // Show a page with fields for editing an article ...
    }
    handle<Articles.Id>(method = RouteMethod("UPDATE")) { article ->
        // Update an article ...
    }
    handle<Articles.Id>(method = RouteMethod("DELETE")) { article ->
        // Delete an article ...
    }
}
```

## Build links from resources

The same as oficial docs [Build links from resources﻿](https://ktor.io/docs/server-resources.html#resource_links)

## Calling resources

### Calling by resource

```Kotlin
router.call(Articles())
```

### Calling by resource with body

```Kotlin
router.callWithBody(Articles(), bodyTypeInstance)
```

## Checking resource is available

```Kotlin
val router = routing { }

router.canHandleByResource<Articles.Id.Edit>()
// or
router.canHandleByResource<Articles.Id.Edit>(method = ...)
```

## Redirects

```Kotlin
val router = routing {
    handle("/hello") {
        call.redirectTo(resource = Articles.Id(id = 456))
        // or
        call.redirectTo(resource = Articles.Id(id = 456), method = ...)
    }
}
```

## On Demand resources

Routes can be registered on demand avoiding have to declare all of them on Routing instantiation:

```Kotlin
val router = routing { }

// on demand
router.handle<Articles.Id.Edit>(...) {
    // ...
}
```

## Unregister resources

```Kotlin
val router = routing { }

router.unregisterResource<Articles>()
```

## Limitations

- Any type-safe behavior combined with Nested routing does not support navigation from parent to child using the Type. You have to use path routing.
```kotlin
@Resource("/endpoint")
class Endpoint

val parent = routing { }

val router = routing(
    rootPath = "/child",
    parent = parent,
) {
    handle<Endpoint> {
        // ...
    }
}

// IT WORKS
router.call(Endpoint())

// IT DOES NOT WORK
parent.call(Endpoint())

// IT WORKS
parent.call(uri = "/child/endpoint")
```

