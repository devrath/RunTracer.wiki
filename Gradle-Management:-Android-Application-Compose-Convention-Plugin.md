## `Compose blocks to replace`
```kotlin
 buildFeatures {
    compose = true
 }
 composeOptions {
    kotlinCompilerExtensionVersion = "1.5.1"
 }
```

## `Define the convention`
**AndroidCompose.kt**
```kotlin
internal fun Project.configureAndroidCompose(
    commonExtension: CommonExtension<*, *, *, *, *, *>
) {
    commonExtension.run {
        buildFeatures {
            compose = true
        }

        composeOptions {
            kotlinCompilerExtensionVersion = libs
                .findVersion("composeCompiler")
                .get()
                .toString()
            //kotlinCompilerExtensionVersion = "1.5.1"
        }

        dependencies {
            val bom = libs.findLibrary("androidx.compose.bom").get()
            "implementation"(platform(bom))
            "androidTestImplementation"(platform(bom))
            "debugImplementation"(platform(bom))
            //"debugImplementation"(libs.findLibrary("androidx.compose.ui.tooling.preview").get())
        }
    }
}
```
## `Register the convention`
Add the code block in `build-logic` build gradle
```kotlin
// Other code

gradlePlugin {
    plugins {
        // other registrations of convention
        register("androidApplicationCompose") {
            id = "runtracer.android.application.compose"
            implementationClass = "AndroidApplicationComposeConventionPlugin"
        }
    }
}
```

