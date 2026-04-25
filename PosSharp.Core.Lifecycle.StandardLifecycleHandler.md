#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle.md 'PosSharp\.Core\.Lifecycle')

## StandardLifecycleHandler Class

Implements standard UPOS lifecycle rules\.

```csharp
public sealed class StandardLifecycleHandler : PosSharp.Core.Lifecycle.IUposLifecycleHandler
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; StandardLifecycleHandler

Implements [IUposLifecycleHandler](PosSharp.Core.Lifecycle.IUposLifecycleHandler.md 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler')
### Methods

<a name='PosSharp.Core.Lifecycle.StandardLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState)'></a>

## StandardLifecycleHandler\.ValidateTransition\(ControlState, ControlState\) Method

Validates whether a transition to a specific state is allowed from the current state\.

```csharp
public void ValidateTransition(PosSharp.Abstractions.ControlState currentState, PosSharp.Abstractions.ControlState targetState);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.StandardLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).currentState'></a>

`currentState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The current logical state\.

<a name='PosSharp.Core.Lifecycle.StandardLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).targetState'></a>

`targetState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The target logical state\.

Implements [ValidateTransition\(ControlState, ControlState\)](PosSharp.Core.Lifecycle.IUposLifecycleHandler.md#PosSharp.Core.Lifecycle.IUposLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState) 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler\.ValidateTransition\(PosSharp\.Abstractions\.ControlState, PosSharp\.Abstractions\.ControlState\)')

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the transition is invalid\.

<a name='PosSharp.Core.Lifecycle.StandardLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState)'></a>

## StandardLifecycleHandler\.VerifyState\(ControlState, ControlState\) Method

Validates whether an operation is allowed in the current state\.

```csharp
public void VerifyState(PosSharp.Abstractions.ControlState currentState, PosSharp.Abstractions.ControlState requiredState);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.StandardLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).currentState'></a>

`currentState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The current logical state\.

<a name='PosSharp.Core.Lifecycle.StandardLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).requiredState'></a>

`requiredState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The minimum state required for the operation\.

Implements [VerifyState\(ControlState, ControlState\)](PosSharp.Core.Lifecycle.IUposLifecycleHandler.md#PosSharp.Core.Lifecycle.IUposLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState) 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler\.VerifyState\(PosSharp\.Abstractions\.ControlState, PosSharp\.Abstractions\.ControlState\)')

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the current state does not meet requirements\.