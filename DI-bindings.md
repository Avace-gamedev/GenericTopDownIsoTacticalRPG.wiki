The DI library used by the backend is [[Ninject|http://www.ninject.org/]]. See [[Kernel modules - DI|Dependency Injection]] for an explanation of how it is being used in this project.

The dependency injection MUST be initialized as soon as possible, most of the backend code uses DI in some way or another (e.g. the AppLifecycle module). Initialization is done using the `Injector.Initialize` method

In the unity implementation, DI is initialized using the `RuntimeInitializeOnLoadMethod` attribute right before `AppLifecycle.AppStarting` and `AppLifecycle.AppStarted` methods are called.

---

Interfaces that MUST be provided by bound by the engine-specific code:
- ILoggerProvider