## `5 main principles`
### `Separation of concerns`
* We know that there is a dependency on the `presentation-layer` & `data-layer` to `domain-layer` but there is no dependency on `domain-layer` to other layers, Thus `domain-layer` is independent.
* In a single-module architecture, people could easily violate the rule but in multimodule architecture, it's hard to do so.  
* Thus in multi-module architecture, we can enforce strict separation of concerns so that people won't accidentally violate the principles.
### `Faster gradle builds`
* Gradle has something called `incremental building` in which it builds just those files that have changed. 
* `Example in single module` 📦 
  * If you make a small change like adding a `println()` statement on a file in the project that has just one `app` module, The gradle build is faster when compared to the changes of every file in the app module.
* `Example in a multi-module` 📦 📦 
  * In this case if you have not made any changes in a module, The gradle will not even go to that module to try to build the module since it understands from the config of the module.
  * It also will be able to build the modules in parallel. 
  * In a `layered  multi-module` say you make changes to the `data-layer` ==> Now the `data-module` will re-build and also the `app-module` will be re-built because the `data-module` is linked to the `app-module`.
  * In a `multi-module` gradle needs to _**change the module that was altered**_ and also the _**change the module that used the module that got changed**_