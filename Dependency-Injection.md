The DI library used by the backend is [[Ninject|http://www.ninject.org/]].

The easiest way to bind a service is to defined a `NinjectBindings` class that inherits from `NinjectModule` and use the `Bind<TInterface>().To<TType>()` pattern in its `Load` method (see [[Ninject documentation|https://github.com/ninject/Ninject/wiki/Modules-and-the-Kernel]]).
There are also other ways to provide instances for a service such as `Bind<TInterface>().ToConstant(instance)`, etc.. Please refer to Ninject documentation.

When `Injector.Initialize` is called, all such modules that are loaded in the current AppDomain (especially all the ones in the executing assembly) are used by Ninject to build its kernel. The ninject kernel itself is hidden as a private member of the `Injector` and should never be accessed.

`Injector` also provides a `Bind<TInterface, TType>` method that can be used to add a binding at any point of the execution.

Finally, a previously bound service can be accessed using the `Injector.Get<TInterface>()` method. This will retrieve an instance of the last type that was bound to `TInterface`, using the default [[scope|https://github.com/ninject/Ninject/wiki/Object-Scopes]] (Transient).