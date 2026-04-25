#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposMediatorExtensions](PosSharp.Core.UposMediatorExtensions.md 'PosSharp\.Core\.UposMediatorExtensions')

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