The main class of this SDK is the `SankhyaContext` that holds all pubic methods, including managing the `SankhyaWrapper` that is responsible for the *last mile* operations within the Sankhya's web services endpoints.

The `SankhyaContext` is the class that should be registered within your IoC container / Service container.
This SDK is based on [Crispy Waffle toolkit](https://github.com/guibranco/CrispyWaffle) and relies on it to resolve internal dependencies and other helpers. 

The simplest way to register `SankhyaContext` with *Crispy Waflle*:

```cs
var connectionSankhya = new Connection(); //Fill in your details
ServiceLocator.Register(() => new SankhyaContext(connectionSankhya), LifeStyle.Singleton);
```

[Connection](https://github.com/guibranco/CrispyWaffle/blob/main/Src/CrispyWaffle.Configuration/Connection.cs) class is a simple VO that carries the host, port and authentication details (username and password). 
