#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle.md 'PosSharp\.Core\.Lifecycle')

## IUposLifecycleHandler Interface

Defines rules for UPOS device state transitions\.

```csharp
public interface IUposLifecycleHandler
```

Derived  
&#8627; [StandardLifecycleHandler](PosSharp.Core.Lifecycle.StandardLifecycleHandler.md 'PosSharp\.Core\.Lifecycle\.StandardLifecycleHandler')

| Methods | |
| :--- | :--- |
| [ValidateTransition\(ControlState, ControlState\)](PosSharp.Core.Lifecycle.IUposLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).md 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler\.ValidateTransition\(PosSharp\.Abstractions\.ControlState, PosSharp\.Abstractions\.ControlState\)') | Validates whether a transition to a specific state is allowed from the current state\. |
| [VerifyState\(ControlState, ControlState\)](PosSharp.Core.Lifecycle.IUposLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).md 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler\.VerifyState\(PosSharp\.Abstractions\.ControlState, PosSharp\.Abstractions\.ControlState\)') | Validates whether an operation is allowed in the current state\. |
