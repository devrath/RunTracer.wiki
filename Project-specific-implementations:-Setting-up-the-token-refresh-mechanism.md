* We need to configure the `Http-client` and how to refresh the token when the shot lived token expires.
* With `ktor` plugin it is easy since we can use an `auth-plugin` to achieve this. Here we define how we `load` & `refresh` the token and the plugin will do the rest.
