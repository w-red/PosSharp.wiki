<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposException Class

Exception thrown when a UPOS operation fails with a specific result code\.

```csharp
public class UposException : System.Exception
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception') &#129106; UposException

### Remarks
Initializes a new instance of the [UposException](PosSharp.Abstractions.UposException 'PosSharp\.Abstractions\.UposException') class\.

| Constructors | |
| :--- | :--- |
| [UposException\(string, UposErrorCode, int\)](PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int).md 'PosSharp\.Abstractions\.UposException\.UposException\(string, PosSharp\.Abstractions\.UposErrorCode, int\)') | Exception thrown when a UPOS operation fails with a specific result code\. |

| Properties | |
| :--- | :--- |
| [ErrorCode](PosSharp.Abstractions.UposException.ErrorCode 'PosSharp\.Abstractions\.UposException\.ErrorCode') | Gets the standard UPOS error code associated with this exception\. |
| [ExtendedErrorCode](PosSharp.Abstractions.UposException.ExtendedErrorCode 'PosSharp\.Abstractions\.UposException\.ExtendedErrorCode') | Gets the extended error code associated with this exception\. |
