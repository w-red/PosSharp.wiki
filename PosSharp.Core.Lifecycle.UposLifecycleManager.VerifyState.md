<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle.md 'PosSharp\.Core\.Lifecycle').[UposLifecycleManager](PosSharp.Core.Lifecycle.UposLifecycleManager.md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager')

## UposLifecycleManager\.VerifyState Method

| Overloads | |
| :--- | :--- |
| [VerifyState\(ControlState\)](PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState.md#PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState) 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.VerifyState\(PosSharp\.Abstractions\.ControlState\)') | Verifies that the device is in the required state\. |
| [VerifyState\(ControlState\[\]\)](PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState.md#PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState[]) 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager\.VerifyState\(PosSharp\.Abstractions\.ControlState\[\]\)') | Verifies that the device is in one of the allowed states\. |

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState)'></a>

## UposLifecycleManager\.VerifyState\(ControlState\) Method

Verifies that the device is in the required state\.

```csharp
public void VerifyState(PosSharp.Abstractions.ControlState requiredState);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState).requiredState'></a>

`requiredState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The required state\.

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState[])'></a>

## UposLifecycleManager\.VerifyState\(ControlState\[\]\) Method

Verifies that the device is in one of the allowed states\.

```csharp
public void VerifyState(params PosSharp.Abstractions.ControlState[] allowedStates);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.VerifyState(PosSharp.Abstractions.ControlState[]).allowedStates'></a>

`allowedStates` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')

The allowed states\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown when verification fails\.