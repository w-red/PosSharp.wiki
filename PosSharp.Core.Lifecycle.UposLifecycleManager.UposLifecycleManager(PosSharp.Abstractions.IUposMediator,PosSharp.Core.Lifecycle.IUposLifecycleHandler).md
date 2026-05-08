<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle 'PosSharp\.Core\.Lifecycle').[UposLifecycleManager](PosSharp.Core.Lifecycle.UposLifecycleManager 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager')

## UposLifecycleManager\(IUposMediator, IUposLifecycleHandler\) Constructor

Manages the lifecycle of a UPOS device by coordinating state transitions\.

```csharp
public UposLifecycleManager(PosSharp.Abstractions.IUposMediator mediator, PosSharp.Core.Lifecycle.IUposLifecycleHandler handler);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.UposLifecycleManager(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The mediator to update\.

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.UposLifecycleManager(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler).handler'></a>

`handler` [IUposLifecycleHandler](PosSharp.Core.Lifecycle.IUposLifecycleHandler 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler')

The handler for validation rules\.