#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposMediatorExtensions](PosSharp.Core.UposMediatorExtensions.md 'PosSharp\.Core\.UposMediatorExtensions')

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