<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposErrorEventArgs Class

Represents arguments for an ErrorEvent\.

```csharp
public sealed class UposErrorEventArgs : PosSharp.Abstractions.UposEventArgs
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.EventArgs](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs 'System\.EventArgs') &#129106; [UposEventArgs](PosSharp.Abstractions.UposEventArgs 'PosSharp\.Abstractions\.UposEventArgs') &#129106; UposErrorEventArgs

| Constructors | |
| :--- | :--- |
| [UposErrorEventArgs\(UposErrorCode, int, UposErrorLocus, UposErrorResponse\)](PosSharp.Abstractions.UposErrorEventArgs.UposErrorEventArgs(PosSharp.Abstractions.UposErrorCode,int,PosSharp.Abstractions.UposErrorLocus,PosSharp.Abstractions.UposErrorResponse).md 'PosSharp\.Abstractions\.UposErrorEventArgs\.UposErrorEventArgs\(PosSharp\.Abstractions\.UposErrorCode, int, PosSharp\.Abstractions\.UposErrorLocus, PosSharp\.Abstractions\.UposErrorResponse\)') | Represents arguments for an ErrorEvent\. |

| Properties | |
| :--- | :--- |
| [ErrorCode](PosSharp.Abstractions.UposErrorEventArgs.ErrorCode 'PosSharp\.Abstractions\.UposErrorEventArgs\.ErrorCode') | Gets the error code of the error event\. |
| [ErrorLocus](PosSharp.Abstractions.UposErrorEventArgs.ErrorLocus 'PosSharp\.Abstractions\.UposErrorEventArgs\.ErrorLocus') | Gets the locus of the error event\. |
| [ErrorResponse](PosSharp.Abstractions.UposErrorEventArgs.ErrorResponse 'PosSharp\.Abstractions\.UposErrorEventArgs\.ErrorResponse') | Gets the response to the error event\. |
| [ExtendedErrorCode](PosSharp.Abstractions.UposErrorEventArgs.ExtendedErrorCode 'PosSharp\.Abstractions\.UposErrorEventArgs\.ExtendedErrorCode') | Gets the extended error code of the error event\. |
