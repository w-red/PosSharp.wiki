<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposMediator](PosSharp.Core.UposMediator 'PosSharp\.Core\.UposMediator')

## UposMediator\.ReportError\(UposErrorCode, int\) Method

Reports an error encountered by the device\.

```csharp
public virtual void ReportError(PosSharp.Abstractions.UposErrorCode errorCode, int extendedCode=0);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).errorCode'></a>

`errorCode` [PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')

The error code\.

<a name='PosSharp.Core.UposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).extendedCode'></a>

`extendedCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The optional extended error code\.

Implements [ReportError\(UposErrorCode, int\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.reporterror#possharp-abstractions-iuposmediator-reporterror(possharp-abstractions-uposerrorcode-system-int32) 'PosSharp\.Abstractions\.IUposMediator\.ReportError\(PosSharp\.Abstractions\.UposErrorCode,System\.Int32\)')