### `Background`
One aspect of software architecture is making it as easy as possible to change the code.
Usually when building an application, requirements change from time to time.

### `Challenges faced`
When we make changes as per this requirement, it might lead to changes in many other parts of the codebase which is not good.

### `Approaching the challenge`
* As a result we split the application into multiple parts called layers where each serves a specific purpose.
* So in Android, It is done by `presentation`, `domain`, and `data` layers.
![layers drawio](https://github.com/devrath/RunTracer/assets/1456191/68d90400-c93e-40f5-a55a-7b1100135e6c)
* **Presentation Layer** 
  * Consists of somehow all the codes that involve presenting the UI to the user.
  * Things that involve `Activity`, `Fragment`, `View`, `Composable`.
  * It also includes `View-Model` that transforms the data that is hard to display into a meaningful way for the user.
* **Domain Layer** 
  * This is some logic specific to the domain of your app.
  * It is like for example, You can say _What should happen instead of how it happen_.
  * Say a password validation logic in an `e-commerce` app can be an example of this.
  * The logic of password validation is different for `e-commerce` app and the `banking` app since its specific to the domain.



