See [[Lifecycle]].

Lifecycle hooks MUST be called in the correct order and at the right moments. Additionally, any reference to `AppLifecycle` MUST happen AFTER DI is initialized so that the static Logger reference can be retrieved.

Order:

- `AppLifecycle.AppStarting`
- `AppLifecycle.AppStarted`