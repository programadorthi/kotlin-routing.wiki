> [!IMPORTANT]
> This module is a case of studies that shows how you can extend Kotlin Routing to your context.

The [android](https://github.com/programadorthi/kotlin-routing/tree/main/integration/android) module provides plugin and handlers to manager starting an [Activity](https://developer.android.com/reference/android/app/Activity).

```kotlin
sourceSets {
    androidMain.dependencies {
        implementation("dev.programadorthi.routing:android:$version")
    }
}
```

## Install Android Activities

Installing the android activities plugin needs to provide the current [Context](https://developer.android.com/reference/android/content/Context).

```kotlin
val router = routing {
    install(AndroidActivities) {
        context = youCurrentContextInstance
    }
}
```

## Define activity handlers

```kotlin
val router = routing {
    activity(path = "...") {
        Intent(call.currentActivity, Activity::class.java)
    }
}
```

## Starting an Activity

```kotlin
router.call(uri = "...")
// or
router.pushActivity(path = "...")
```

## Replacing an Activity

```kotlin
router.replaceActivity(path = "...")
```

## Replacing all Activities

```kotlin
router.replaceAllActivity(path = "...")
```

## Pop an Activity

```kotlin
router.popActivity()
```

## Starting an Activity for Result

```kotlin
router.pushActivity(path = "...", requestCode = requestCode)
```

## Pop an Activity with Result

```kotlin
router.popActivity(result = Intent())
```

## Starting an Activity with ActivityOptions

```kotlin
router.pushActivity(
    path = "...",
    activityOptions = ActivityOptions.makeBasic().toBundle(),
)
```

## Type-safe Activity route

### Create a annotated type

```kotlin
@Resource("/articles")
class Articles()
```

### Install Resources

```kotlin
val router = routing {
    install(Resources)
    install(AndroidActivities) {
        context = youCurrentContextInstance
    }
}
```

### Define activity handlers﻿

```kotlin
val router = routing {
    // ...
    activity<Articles> {
        Intent(call.currentActivity, Activity::class.java)
    }
}
```

### Calling a resource activity

```kotlin
router.pushActivity(resource = Articles())
```

And, of course, if you need to get a result from an activity just follow [the official docs](https://developer.android.com/training/basics/intents/result).