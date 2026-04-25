#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions').[UposCommandResult](PosSharp.Abstractions.UposCommandResult.md 'PosSharp\.Abstractions\.UposCommandResult')

## UposCommandResult\(UposErrorCode, int\) Constructor

Represents the result of a UPOS command execution\.

```csharp
public UposCommandResult(PosSharp.Abstractions.UposErrorCode ResultCode, int ExtendedCode=0);
```
#### Parameters

<a name='PosSharp.Abstractions.UposCommandResult.UposCommandResult(PosSharp.Abstractions.UposErrorCode,int).ResultCode'></a>

`ResultCode` [UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')

The standard UPOS result code\.

<a name='PosSharp.Abstractions.UposCommandResult.UposCommandResult(PosSharp.Abstractions.UposErrorCode,int).ExtendedCode'></a>

`ExtendedCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The device\-specific extended result code\.