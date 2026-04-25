#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposMediatorExtensions](PosSharp.Core.UposMediatorExtensions.md 'PosSharp\.Core\.UposMediatorExtensions')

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