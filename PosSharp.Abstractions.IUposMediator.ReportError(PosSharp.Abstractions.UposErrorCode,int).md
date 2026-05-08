<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[IUposMediator](PosSharp.Abstractions.IUposMediator 'PosSharp\.Abstractions\.IUposMediator')

## IUposMediator\.ReportError\(UposErrorCode, int\) Method

Reports an error encountered by the device\.

```csharp
void ReportError(PosSharp.Abstractions.UposErrorCode errorCode, int extendedCode=0);
```
#### Parameters

<a name='PosSharp.Abstractions.IUposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).errorCode'></a>

`errorCode` [UposErrorCode](PosSharp.Abstractions.UposErrorCode 'PosSharp\.Abstractions\.UposErrorCode')

The error code\.

<a name='PosSharp.Abstractions.IUposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).extendedCode'></a>

`extendedCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The optional extended error code\.