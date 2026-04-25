#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core\.Lifecycle](PosSharp.Core.Lifecycle.md 'PosSharp\.Core\.Lifecycle')

## UposLifecycleManager Class

Manages the lifecycle of a UPOS device by coordinating state transitions\.

```csharp
public sealed class UposLifecycleManager
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposLifecycleManager
### Constructors

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.UposLifecycleManager(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler)'></a>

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

`handler` [IUposLifecycleHandler](PosSharp.Core.Lifecycle.IUposLifecycleHandler.md 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler')

The handler for validation rules\.
### Properties

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.IsStateVerificationEnabled'></a>

## UposLifecycleManager\.IsStateVerificationEnabled Property

Gets or sets a value indicating whether state verification is enabled\.

```csharp
public bool IsStateVerificationEnabled { get; set; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
### Methods

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PostClaim()'></a>

## UposLifecycleManager\.PostClaim\(\) Method

Updates state after claiming the device\.

```csharp
public void PostClaim();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PostClose()'></a>

## UposLifecycleManager\.PostClose\(\) Method

Updates state after closing the device\.

```csharp
public void PostClose();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PostDisable()'></a>

## UposLifecycleManager\.PostDisable\(\) Method

Updates state after disabling the device\.

```csharp
public void PostDisable();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PostEnable()'></a>

## UposLifecycleManager\.PostEnable\(\) Method

Updates state after enabling the device\.

```csharp
public void PostEnable();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PostOpen()'></a>

## UposLifecycleManager\.PostOpen\(\) Method

Updates state after opening the device\.

```csharp
public void PostOpen();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PostRelease()'></a>

## UposLifecycleManager\.PostRelease\(\) Method

Updates state after releasing the device\.

```csharp
public void PostRelease();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PreClaim()'></a>

## UposLifecycleManager\.PreClaim\(\) Method

Validates requirements before claiming the device\.

```csharp
public void PreClaim();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PreClose()'></a>

## UposLifecycleManager\.PreClose\(\) Method

Validates requirements before closing the device\.

```csharp
public void PreClose();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PreDisable()'></a>

## UposLifecycleManager\.PreDisable\(\) Method

Validates requirements before disabling the device\.

```csharp
public void PreDisable();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PreEnable()'></a>

## UposLifecycleManager\.PreEnable\(\) Method

Validates requirements before enabling the device\.

```csharp
public void PreEnable();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PreOpen()'></a>

## UposLifecycleManager\.PreOpen\(\) Method

Validates requirements before opening the device\.

```csharp
public void PreOpen();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.PreRelease()'></a>

## UposLifecycleManager\.PreRelease\(\) Method

Validates requirements before releasing the device\.

```csharp
public void PreRelease();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.Reset()'></a>

## UposLifecycleManager\.Reset\(\) Method

Resets the device to the closed state\.

```csharp
public void Reset();
```

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.TransitionTo(PosSharp.Abstractions.ControlState)'></a>

## UposLifecycleManager\.TransitionTo\(ControlState\) Method

Transitions the device to the specified state\.

```csharp
public void TransitionTo(PosSharp.Abstractions.ControlState targetState);
```
#### Parameters

<a name='PosSharp.Core.Lifecycle.UposLifecycleManager.TransitionTo(PosSharp.Abstractions.ControlState).targetState'></a>

`targetState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The target state\.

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