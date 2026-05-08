<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase Constructors

| Overloads | |
| :--- | :--- |
| [UposDeviceBase\(\)](PosSharp.Core.UposDeviceBase.#ctor.md#PosSharp.Core.UposDeviceBase.UposDeviceBase() 'PosSharp\.Core\.UposDeviceBase\.UposDeviceBase\(\)') | Initializes a new instance of the [UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase') class with default mediator and handler\. |
| [UposDeviceBase\(IUposMediator, IUposLifecycleHandler\)](PosSharp.Core.UposDeviceBase.#ctor.md#PosSharp.Core.UposDeviceBase.UposDeviceBase(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler) 'PosSharp\.Core\.UposDeviceBase\.UposDeviceBase\(PosSharp\.Abstractions\.IUposMediator, PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler\)') | Initializes a new instance of the [UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase') class with provided mediator and handler\. |

<a name='ctor.md#PosSharp.Core.UposDeviceBase.UposDeviceBase()'></a>

## UposDeviceBase\(\) Constructor

Initializes a new instance of the [UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase') class with default mediator and handler\.

```csharp
protected UposDeviceBase();
```

<a name='ctor.md#PosSharp.Core.UposDeviceBase.UposDeviceBase(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler)'></a>

## UposDeviceBase\(IUposMediator, IUposLifecycleHandler\) Constructor

Initializes a new instance of the [UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase') class with provided mediator and handler\.

```csharp
protected UposDeviceBase(PosSharp.Abstractions.IUposMediator mediator, PosSharp.Core.Lifecycle.IUposLifecycleHandler handler);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.UposDeviceBase(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The state mediator\.

<a name='PosSharp.Core.UposDeviceBase.UposDeviceBase(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler).handler'></a>

`handler` [IUposLifecycleHandler](PosSharp.Core.Lifecycle.IUposLifecycleHandler.md 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler')

The lifecycle validation handler\.