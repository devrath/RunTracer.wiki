![paparazzi-background-75krg7qfw2h20u6g](https://github.com/devrath/RunTracer/assets/1456191/3076d9e8-5fd1-4bc0-aa18-2e81b3325d8b)

# `References`
* [`GitHub`](https://github.com/cashapp/paparazzi)
* [`Web-Site`](https://cashapp.github.io/paparazzi/)

# `Commands`
| Description              | Module                               | Command                              |
|--------------------------|--------------------------------------|--------------------------------------|
| Generating Screenshots   | core:presentation:designsystem       | `./gradlew core:presentation:designsystem:recordPaparazziDebug` |
| Validating Screenshots   | core:presentation:designsystem       | `./gradlew core:presentation:designsystem:verifyPaparazziDebug` |

# `How to integrate the library`
#### `Step-1`- `Add the dependencies in config`
```kotlin
paparazzi-version = "1.3.4"
paparazzi = { id = "app.cash.paparazzi", version.ref = "paparazzi-version" }
```
#### `Step-2`- `Add the plugin in project level gradle`
```kotlin
plugins {
     alias(libs.plugins.paparazzi) apply false
}
```
#### `Step-3`- `Add the plugin in module level gradle where we are writing tests`
```kotlin
plugins {
    alias(libs.plugins.paparazzi)
}
```
#### `Step-4`- `Add the test file in the unit test folder`
<img width="394" alt="Screenshot 2024-07-07 at 11 46 47 AM" src="https://github.com/devrath/RunTracer/assets/1456191/665c2464-334b-4eb0-b925-bc7cc02ff1dc">

#### `Step-5`- `Add the tests`
```kotlin
class Pixel6ProTest {

    @get:Rule
    val pixel6pro = Paparazzi(deviceConfig = DeviceConfig.PIXEL_6_PRO)

    @Test
    fun `Test in Pixel6Pro for the widget RunTracerActionButton`() { pixel6pro.snapshot {
        RunTracerActionButton(
            text = "Sign up",
            isLoading = false,
            enabled = false,
            onClick = {}
        )
    } }

    @Test
    fun `Test in Pixel6Pro for the widget RunTracerOutlinedActionButton`() { pixel6pro.snapshot {
        RunTracerOutlinedActionButton(
            text = "Sign In",
            isLoading = false,
            onClick = {}
        )
    } }

    @Test
    fun `Test in Pixel6Pro for the widget RunTracerPasswordRequirement`() { pixel6pro.snapshot {
        RunTracerPasswordRequirement(
            text = "Length of the password",
            isValid = true
        )
    } }

    @Test
    fun `Test in Pixel6Pro for the widget RunTracerPasswordTextField`() { pixel6pro.snapshot {
        RunTracerPasswordTextField(
            state = rememberTextFieldState(),
            hint = "example@test.com",
            title = "Email",
            modifier = Modifier.fillMaxWidth(),
            isPasswordVisible = true,
            onTogglePasswordVisibility = {}
        )
    } }
}
```
# `Where the snapshots are generated`
<img width="410" alt="Screenshot 2024-07-07 at 11 55 50 AM" src="https://github.com/devrath/RunTracer/assets/1456191/ba88af0d-661c-46fb-aa2e-b93aa3ae4e89">

# `Where the Output are generated`
```kotlin
> Task :core:presentation:designsystem:testDebugUnitTest
See the Paparazzi report at: file:///Users/devrathad/Documents/Personal/github/RunTracer/Code/core/presentation/designsystem/build/reports/paparazzi/debug/index.html
```
<img width="387" alt="Screenshot 2024-07-07 at 11 58 14 AM" src="https://github.com/devrath/RunTracer/assets/1456191/58cf07af-e304-4e9b-a1a3-0899b92b3e35">





