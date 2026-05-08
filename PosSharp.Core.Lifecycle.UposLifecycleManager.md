<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle 'PosSharp\.Core\.Lifecycle')

## UposLifecycleManager Class

Manages the lifecycle of a UPOS device by coordinating state transitions\.

```csharp
public sealed class UposLifecycleManager
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposLifecycleManager

| Constructors | |
| :--- | :--- |
| [UposLifecycleManager\(IUposMediator, IUposLifecycleHandler\)](PosSharp.Core.Lifecycle.UposLifecycleManager.UposLifecycleManager(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler).md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.UposLifecycleManager\(PosSharp\.Abstractions\.IUposMediator, PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler\)') | Manages the lifecycle of a UPOS device by coordinating state transitions\. |

| Properties | |
| :--- | :--- |
| [IsStateVerificationEnabled](PosSharp.Core.Lifecycle.UposLifecycleManager.IsStateVerificationEnabled 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.IsStateVerificationEnabled') | Gets or sets a value indicating whether state verification is enabled\. |

| Methods | |
| :--- | :--- |
| [PostClaim\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PostClaim().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PostClaim\(\)') | Updates state after claiming the device\. |
| [PostClose\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PostClose().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PostClose\(\)') | Updates state after closing the device\. |
| [PostDisable\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PostDisable().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PostDisable\(\)') | Updates state after disabling the device\. |
| [PostEnable\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PostEnable().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PostEnable\(\)') | Updates state after enabling the device\. |
| [PostOpen\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PostOpen().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PostOpen\(\)') | Updates state after opening the device\. |
| [PostRelease\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PostRelease().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PostRelease\(\)') | Updates state after releasing the device\. |
| [PreClaim\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PreClaim().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PreClaim\(\)') | Validates requirements before claiming the device\. |
| [PreClose\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PreClose().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PreClose\(\)') | Validates requirements before closing the device\. |
| [PreDisable\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PreDisable().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PreDisable\(\)') | Validates requirements before disabling the device\. |
| [PreEnable\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PreEnable().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PreEnable\(\)') | Validates requirements before enabling the device\. |
| [PreOpen\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PreOpen().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PreOpen\(\)') | Validates requirements before opening the device\. |
| [PreRelease\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.PreRelease().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.PreRelease\(\)') | Validates requirements before releasing the device\. |
| [Reset\(\)](PosSharp.Core.Lifecycle.UposLifecycleManager.Reset().md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.Reset\(\)') | Resets the device to the closed state\. |
| [TransitionTo\(ControlState\)](PosSharp.Core.Lifecycle.UposLifecycleManager.TransitionTo(PosSharp.Abstractions.ControlState).md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.TransitionTo\(PosSharp\.Abstractions\.ControlState\)') | Transitions the device to the specified state\. |
| [VerifyState\(ControlState\)](PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState#PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState) 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.VerifyState\(PosSharp\.Abstractions\.ControlState\)') | Verifies that the device is in the required state\. |
| [VerifyState\(ControlState\[\]\)](PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState#PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState[]) 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.VerifyState\(PosSharp\.Abstractions\.ControlState\[\]\)') | Verifies that the device is in one of the allowed states\. |
