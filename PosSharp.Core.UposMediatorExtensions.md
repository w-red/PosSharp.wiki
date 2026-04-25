#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## UposMediatorExtensions Class

Provides extension methods for [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator') to simplify state validation\.

```csharp
public static class UposMediatorExtensions
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposMediatorExtensions
### Methods

<a name='PosSharp.Core.UposMediatorExtensions.ValidateClaimed(thisPosSharp.Abstractions.IUposMediator)'></a>

## UposMediatorExtensions\.ValidateClaimed\(this IUposMediator\) Method

Validates that the device is at least in the [PosSharp\.Abstractions\.ControlState\.Claimed](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate.claimed 'PosSharp\.Abstractions\.ControlState\.Claimed') state\.

```csharp
public static void ValidateClaimed(this PosSharp.Abstractions.IUposMediator mediator);
```
#### Parameters

<a name='PosSharp.Core.UposMediatorExtensions.ValidateClaimed(thisPosSharp.Abstractions.IUposMediator).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The mediator to validate\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the device is not claimed\.

<a name='PosSharp.Core.UposMediatorExtensions.ValidateEnabled(thisPosSharp.Abstractions.IUposMediator)'></a>

## UposMediatorExtensions\.ValidateEnabled\(this IUposMediator\) Method

Validates that the device is at least in the [PosSharp\.Abstractions\.ControlState\.Enabled](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate.enabled 'PosSharp\.Abstractions\.ControlState\.Enabled') state\.

```csharp
public static void ValidateEnabled(this PosSharp.Abstractions.IUposMediator mediator);
```
#### Parameters

<a name='PosSharp.Core.UposMediatorExtensions.ValidateEnabled(thisPosSharp.Abstractions.IUposMediator).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The mediator to validate\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the device is not enabled\.

<a name='PosSharp.Core.UposMediatorExtensions.ValidateNotBusy(thisPosSharp.Abstractions.IUposMediator)'></a>

## UposMediatorExtensions\.ValidateNotBusy\(this IUposMediator\) Method

Validates that the device is not currently busy\.

```csharp
public static void ValidateNotBusy(this PosSharp.Abstractions.IUposMediator mediator);
```
#### Parameters

<a name='PosSharp.Core.UposMediatorExtensions.ValidateNotBusy(thisPosSharp.Abstractions.IUposMediator).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The mediator to validate\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the device is busy\.

<a name='PosSharp.Core.UposMediatorExtensions.ValidateOpen(thisPosSharp.Abstractions.IUposMediator)'></a>

## UposMediatorExtensions\.ValidateOpen\(this IUposMediator\) Method

Validates that the device is not in the [PosSharp\.Abstractions\.ControlState\.Closed](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate.closed 'PosSharp\.Abstractions\.ControlState\.Closed') state\.

```csharp
public static void ValidateOpen(this PosSharp.Abstractions.IUposMediator mediator);
```
#### Parameters

<a name='PosSharp.Core.UposMediatorExtensions.ValidateOpen(thisPosSharp.Abstractions.IUposMediator).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The mediator to validate\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown if the device is closed\.