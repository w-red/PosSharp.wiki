<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposMediatorExtensions](PosSharp.Core.UposMediatorExtensions.md 'PosSharp\.Core\.UposMediatorExtensions')

## UposMediatorExtensions\.ValidateEnabled\(this IUposMediator\) Method

Validates that the device is in the Enabled state\.

```csharp
public static void ValidateEnabled(this PosSharp.Abstractions.IUposMediator mediator);
```
#### Parameters

<a name='PosSharp.Core.UposMediatorExtensions.ValidateEnabled(thisPosSharp.Abstractions.IUposMediator).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The mediator\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
The device is not enabled\.