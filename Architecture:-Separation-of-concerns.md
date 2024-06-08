### `Background`
One aspect of software architecture is making it as easy as possible to change the code.
Usually when building an application, requirements change from time to time.

### `Challenges faced`
When we do changes as per this requirement, it might lead to changes in many other parts of the codebase which is not good.

### `Approaching the challenge`
![layers drawio](https://github.com/devrath/RunTracer/assets/1456191/68d90400-c93e-40f5-a55a-7b1100135e6c)
* As a result we split the application into multiple parts called layers where each serves a specific purpose.
* So in Android, It is done by `presentation`, `domain` and `data` layers.


