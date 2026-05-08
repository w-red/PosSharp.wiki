<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposCommandResult Class

Represents the result of a UPOS command execution\.

```csharp
public sealed record UposCommandResult : System.IEquatable<PosSharp.Abstractions.UposCommandResult>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposCommandResult

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[UposCommandResult](PosSharp.Abstractions.UposCommandResult 'PosSharp\.Abstractions\.UposCommandResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

| Constructors | |
| :--- | :--- |
| [UposCommandResult\(UposErrorCode, int\)](PosSharp.Abstractions.UposCommandResult.UposCommandResult(PosSharp.Abstractions.UposErrorCode,int).md 'PosSharp\.Abstractions\.UposCommandResult\.UposCommandResult\(PosSharp\.Abstractions\.UposErrorCode, int\)') | Represents the result of a UPOS command execution\. |

| Properties | |
| :--- | :--- |
| [ExtendedCode](PosSharp.Abstractions.UposCommandResult.ExtendedCode 'PosSharp\.Abstractions\.UposCommandResult\.ExtendedCode') | The device\-specific extended result code\. |
| [IsSuccess](PosSharp.Abstractions.UposCommandResult.IsSuccess 'PosSharp\.Abstractions\.UposCommandResult\.IsSuccess') | Gets a value indicating whether the command was successful\. |
| [Ok](PosSharp.Abstractions.UposCommandResult.Ok 'PosSharp\.Abstractions\.UposCommandResult\.Ok') | Gets a successful command result\. |
| [ResultCode](PosSharp.Abstractions.UposCommandResult.ResultCode 'PosSharp\.Abstractions\.UposCommandResult\.ResultCode') | The standard UPOS result code\. |
