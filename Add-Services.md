Adding Services
===============

The [Startup](Startup-Class) class is where you add your configuration data as services. This is also where you register any other functionality that you want to enable for your function classses.

There are three different kinds of services you add - *Transient*, *Scoped* and *Singleton*. Each of these have [different lifetimes](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?#service-lifetimes).

You can basically add any class instance as service for use in your application. In our sample [`Startup`](Startup-Class) class we add our [configuration class instances](Configuration-Classes) as singleton services. The services are added as singleton, because all function invokations in our function application use the same configuration information.

To learn more, have a look at the full source code for the [`Startup`](https://github.com/MikaBerglund/Azure-Functions-Configuration/blob/master/FunctionApplication/Startup.cs) class.