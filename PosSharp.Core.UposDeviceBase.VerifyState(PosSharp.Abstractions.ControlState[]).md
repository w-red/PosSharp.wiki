#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.VerifyState\(ControlState\[\]\) Method

Verifies that the device is in one of the allowed states\.

```csharp
protected void VerifyState(params PosSharp.Abstractions.ControlState[] allowedStates);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.VerifyState(PosSharp.Abstractions.ControlState[]).allowedStates'></a>

`allowedStates` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')

The allowed states\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown when verification fails\.