#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## UposMediatorExtensions Class

Provides extension methods for [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator') to simplify state validation\.

```csharp
public static class UposMediatorExtensions
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposMediatorExtensions

| Methods | |
| :--- | :--- |
| [ValidateClaimed\(this IUposMediator\)](PosSharp.Core.UposMediatorExtensions.ValidateClaimed(thisPosSharp.Abstractions.IUposMediator).md 'PosSharp\.Core\.UposMediatorExtensions\.ValidateClaimed\(this PosSharp\.Abstractions\.IUposMediator\)') | Validates that the device is at least in the [PosSharp\.Abstractions\.ControlState\.Claimed](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate.claimed 'PosSharp\.Abstractions\.ControlState\.Claimed') state\. |
| [ValidateEnabled\(this IUposMediator\)](PosSharp.Core.UposMediatorExtensions.ValidateEnabled(thisPosSharp.Abstractions.IUposMediator).md 'PosSharp\.Core\.UposMediatorExtensions\.ValidateEnabled\(this PosSharp\.Abstractions\.IUposMediator\)') | Validates that the device is at least in the [PosSharp\.Abstractions\.ControlState\.Enabled](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate.enabled 'PosSharp\.Abstractions\.ControlState\.Enabled') state\. |
| [ValidateNotBusy\(this IUposMediator\)](PosSharp.Core.UposMediatorExtensions.ValidateNotBusy(thisPosSharp.Abstractions.IUposMediator).md 'PosSharp\.Core\.UposMediatorExtensions\.ValidateNotBusy\(this PosSharp\.Abstractions\.IUposMediator\)') | Validates that the device is not currently busy\. |
| [ValidateOpen\(this IUposMediator\)](PosSharp.Core.UposMediatorExtensions.ValidateOpen(thisPosSharp.Abstractions.IUposMediator).md 'PosSharp\.Core\.UposMediatorExtensions\.ValidateOpen\(this PosSharp\.Abstractions\.IUposMediator\)') | Validates that the device is not in the [PosSharp\.Abstractions\.ControlState\.Closed](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate.closed 'PosSharp\.Abstractions\.ControlState\.Closed') state\. |
