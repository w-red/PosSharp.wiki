<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle 'PosSharp\.Core\.Lifecycle')

## StandardLifecycleHandler Class

Implements standard UPOS lifecycle rules\.

```csharp
public sealed class StandardLifecycleHandler : PosSharp.Core.Lifecycle.IUposLifecycleHandler
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; StandardLifecycleHandler

Implements [IUposLifecycleHandler](PosSharp.Core.Lifecycle.IUposLifecycleHandler 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler')

| Methods | |
| :--- | :--- |
| [ValidateTransition\(ControlState, ControlState\)](PosSharp.Core.Lifecycle.StandardLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).md 'PosSharp\.Core\.Lifecycle\.StandardLifecycleHandler\.ValidateTransition\(PosSharp\.Abstractions\.ControlState, PosSharp\.Abstractions\.ControlState\)') | Validates whether a transition to a specific state is allowed from the current state\. |
| [VerifyState\(ControlState, ControlState\)](PosSharp.Core.Lifecycle.StandardLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).md 'PosSharp\.Core\.Lifecycle\.StandardLifecycleHandler\.VerifyState\(PosSharp\.Abstractions\.ControlState, PosSharp\.Abstractions\.ControlState\)') | Validates whether an operation is allowed in the current state\. |
