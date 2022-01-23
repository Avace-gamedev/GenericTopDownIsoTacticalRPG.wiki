The `AppLifecycle` module provides hooks that can be used anywhere in the application. 

A method marked with one of the `LifecycleHookAttribute` inheritors will be used by the `AppLifecycle` corresponding methods. That method MUST be static and have no parameters.

---

Hook order:
- Application starts
- DI is initialized
- `[OnAppStarting]` methods are called
- `[OnAppStarted]` methods are called
- ...
- Application stops