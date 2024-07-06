![Screenshot-Testing-A-Detailed-Guide](https://github.com/devrath/RunTracer/assets/1456191/0e57cfaa-d472-4837-ac66-cc30cc902698)

# `Refrences`
* [_`Android Developers`_](https://developer.android.com/studio/preview/compose-screenshot-testing)

# `Commands`

| Description              | Command                              |
|--------------------------|--------------------------------------|
| Generating Screenshots   | `./gradlew updateDebugScreenshotTest`|
| Validating Screenshots   | `./gradlew validateDebugScreenshotTest`|

# `Steps to integrate`

#### `Step-1` - `Add the dependencies in the version catalog`
```kotlin
androidx-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
screenshot = { id = "com.android.compose.screenshot", version.ref = "screenshot"}
``` 

#### `Step-2` - `Add the plugin and dependencies`
```kotlin
plugins {
    alias(libs.plugins.screenshot)
}

android {
    namespace = "com.istudio.core.presentation.designsystem"
    // Remove once screenshot api is stable
    experimentalProperties["android.experimental.enableScreenshotTest"] = true
}

dependencies {
    debugImplementation(libs.androidx.ui.tooling)
    // For screenshot testing
    screenshotTestImplementation(libs.androidx.ui.tooling)
}
```

# `How to use it`
#### `Step-1` - We need to create a new package called `screenshotTest`
<img width="247" alt="Screenshot 2024-07-06 at 9 22 09 PM" src="https://github.com/devrath/RunTracer/assets/1456191/4fc093bc-94fb-47af-a9e5-1a442bc421cd">

#### `Step-2` - Now create a file called `Previews.kt` where we add all the previews of compose
<img width="258" alt="Screenshot 2024-07-06 at 9 23 41 PM" src="https://github.com/devrath/RunTracer/assets/1456191/3c4f565d-f9c6-4d57-ab58-db6a3b5118d6">

#### `Step-3` - Now our `Previews.kt` file looks like this for one preview example
```kotlin
@file:OptIn(ExperimentalFoundationApi::class)

import androidx.compose.foundation.ExperimentalFoundationApi
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.text2.input.rememberTextFieldState
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import com.istudio.core.presentation.designsystem.RunTracerTheme
import com.istudio.core.presentation.designsystem.components.RunTracerPasswordTextField
import com.istudio.core.presentation.designsystem.preview.WindowSizeClassPreviews


@Preview
@Composable
private fun RunTracerTextFieldPreview() {
    RunTracerTheme {
        RunTracerPasswordTextField(
            state = rememberTextFieldState(),
            hint = "example@test.com",
            title = "Email",
            modifier = Modifier.fillMaxWidth(),
            isPasswordVisible = false,
            onTogglePasswordVisibility = {}
        )
    }
}
```

#### `Step-4` - We need to generate snapshots when we build the UI, This sets the baseline snapshot and this has to be done only once using the command 
`./gradlew updateDebugScreenshotTest`

#### `Step-5` - Once the build generated is successful in the terminal, an indication is shown.
<img width="670" alt="Screenshot 2024-07-06 at 9 27 19 PM" src="https://github.com/devrath/RunTracer/assets/1456191/367a8293-1a3a-4137-a942-eec2a9b6aa7c">

#### `Step-6` - Snapshots are generated in `debug [main]` as shown in the image below 
<img width="609" alt="Screenshot 2024-07-06 at 9 31 00 PM" src="https://github.com/devrath/RunTracer/assets/1456191/944ed70f-3548-47ad-9a1e-cfac7ed2e3b7">

#### `Step-7` - Now run the command to validate that the baseline snapshot is the same as the latest UI with 
`./gradlew validateDebugScreenshotTest`
#### `Step-8` - Now the results of the validation are seen in the location
<img width="569" alt="Screenshot 2024-07-06 at 9 33 53 PM" src="https://github.com/devrath/RunTracer/assets/1456191/a390027a-591d-465c-9cfb-5a0597393143">

#### `Step-9` - Contents of the generated validation result are below, You can see how many successes and failures and skipped results are there.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="PreviewsKt" tests="1" skipped="0" failures="0" errors="0" timestamp="2024-07-06T16:02:39" hostname="GU-KC9PPH6RLL.local" time="0.064">
  <properties/>
  <testcase name="RunTracerTextFieldPreview" classname="PreviewsKt" time="0.064"/>
  <system-out><![CDATA[]]></system-out>
  <system-err><![CDATA[]]></system-err>
</testsuite>
```