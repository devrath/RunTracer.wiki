There are 2 main challenges
* [_Dependency management_](https://github.com/devrath/RunTracer/wiki/Gradle-Management:-Gradle-challenges-in-multi-module-project#dependency-management)
* [_Config management_](https://github.com/devrath/RunTracer/wiki/Gradle-Management:-Gradle-challenges-in-multi-module-project#config-management)

## `Dependency Management`
* Say now we have a dependency say `material-dependency` added app module and also the same dependency is mentioned in 20 other modules.
* So there comes a scenario where we want to bump up the version. Here it becomes hard to go into each module and increase the version.
* Someone might miss some and might need to errors that are hard to spot.

## `Config Management`
