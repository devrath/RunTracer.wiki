![png](https://github.com/devrath/RunTracer/assets/1456191/8245a9b4-9814-4e87-938f-7c09a3913801)
## `About DateKt`
* Datekt is a static code analysis tool for kotlin that is capable of identifying 
  * Code smells
  * Un-necessary complexity
  * Large class files
  * Poor coding practice
  * And other things that affect code quality

## `Project location`
[_`Documentation`_](https://detekt.dev/)

## `Steps to add the Gradle`
* Add to project-level build.gradle
```kotlin
dependencies {
    classpath "io.gitlab.arturbosch.detekt:detekt-gradle-plugin:1.23.1"
}
```
* Add plugin to module-level build.gradle
```kotlin
plugins {
    id 'io.gitlab.arturbosch.detekt'
}
```

## `How to run the plugin`
* In the terminal run the below command
```kotlin
./gradlew detekt
```

## `Useful projects for reference`
* [`Demo-App-Compose-News`](https://github.com/Kaaveh/ComposeNews)