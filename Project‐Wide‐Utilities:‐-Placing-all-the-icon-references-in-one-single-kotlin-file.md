**`How is it useful`**
* Instead of referencing them from the composable, We can refer to a single place and use this reference in the composables.
* Doing so we can find all the icons in one single place.

**`Where to place the code`**

<img width="554" alt="Screenshot 2024-07-23 at 11 45 05 PM" src="https://github.com/user-attachments/assets/55bf3180-c9c9-4537-8114-51e237b757eb">

**`Icons.kt`**
```kotlin
package com.istudio.core.presentation.designsystem

import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.res.vectorResource

val AnalyticsIcon: ImageVector
    @Composable
    get() = ImageVector.vectorResource(id = R.drawable.analytics)

val ArrowLeftIcon: ImageVector
    @Composable
    get() = ImageVector.vectorResource(id = R.drawable.arrow_left)
```