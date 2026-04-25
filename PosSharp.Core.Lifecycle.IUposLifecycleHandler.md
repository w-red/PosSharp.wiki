#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle.md 'PosSharp\.Core\.Lifecycle')

## IUposLifecycleHandler Interface

Defines rules for UPOS device state transitions\.

```csharp
public interface IUposLifecycleHandler
```

Derived  
&#8627; [StandardLifecycleHandler](PosSharp.Core.Lifecycle.StandardLifecycleHandler.md 'PosSharp\.Core\.Lifecycle\.StandardLifecycleHandler')
### Methods

<a name='PosSharp.Core.Lifecycle.IUposLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState)'></a>

## IUposLifecycleHandler\.ValidateTransition\(ControlState, ControlState\) Method

Validates whether a transition to a specific state is allowed from the current state\.

```csharp
void ValidateTransition(PosSharp.Abstractions.ControlState currentState, PosSharp.Abstractions.ControlState targetState);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.IUposLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).currentState'></a>

`currentState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The current logical state\.

<a name='PosSharp.Core.Lifecycle.IUposLifecycleHandler.ValidateTransition(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).targetState'></a>

`targetState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The target logical state\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the transition is invalid\.

<a name='PosSharp.Core.Lifecycle.IUposLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState)'></a>

## IUposLifecycleHandler\.VerifyState\(ControlState, ControlState\) Method

Validates whether an operation is allowed in the current state\.

```csharp
void VerifyState(PosSharp.Abstractions.ControlState currentState, PosSharp.Abstractions.ControlState requiredState);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.IUposLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).currentState'></a>

`currentState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The current logical state\.

<a name='PosSharp.Core.Lifecycle.IUposLifecycleHandler.VerifyState(PosSharp.Abstractions.ControlState,PosSharp.Abstractions.ControlState).requiredState'></a>

`requiredState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The minimum state required for the operation\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the current state does not meet requirements\.