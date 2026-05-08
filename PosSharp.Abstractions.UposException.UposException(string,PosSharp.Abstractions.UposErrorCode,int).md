<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[UposException](PosSharp.Abstractions.UposException 'PosSharp\.Abstractions\.UposException')

## UposException\(string, UposErrorCode, int\) Constructor

Exception thrown when a UPOS operation fails with a specific result code\.

```csharp
public UposException(string message, PosSharp.Abstractions.UposErrorCode errorCode, int extendedErrorCode=0);
```
#### Parameters

<a name='PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int).message'></a>

`message` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The health check results text\.

<a name='PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int).errorCode'></a>

`errorCode` [UposErrorCode](PosSharp.Abstractions.UposErrorCode 'PosSharp\.Abstractions\.UposErrorCode')

The standard UPOS error code\.

<a name='PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int).extendedErrorCode'></a>

`extendedErrorCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The optional extended error code\.

### Remarks
Initializes a new instance of the [UposException](PosSharp.Abstractions.UposException 'PosSharp\.Abstractions\.UposException') class\.