<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposCommonCodes Class

Provides common status codes used across multiple UPOS device categories\.

```csharp
public static class UposCommonCodes
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposCommonCodes

| Fields | |
| :--- | :--- |
| [PowerIneligible](PosSharp.Abstractions.UposCommonCodes.PowerIneligible 'PosSharp\.Abstractions\.UposCommonCodes\.PowerIneligible') | StatusUpdateEvent: Power status \- The device is powered on, but it is in a low\-power state\. |
| [PowerOffline](PosSharp.Abstractions.UposCommonCodes.PowerOffline 'PosSharp\.Abstractions\.UposCommonCodes\.PowerOffline') | StatusUpdateEvent: Power status \- The device is powered off or detached\. |
| [PowerOfflineUnspecified](PosSharp.Abstractions.UposCommonCodes.PowerOfflineUnspecified 'PosSharp\.Abstractions\.UposCommonCodes\.PowerOfflineUnspecified') | StatusUpdateEvent: Power status \- The device is powered on, but its power state cannot be determined\. |
| [PowerOnline](PosSharp.Abstractions.UposCommonCodes.PowerOnline 'PosSharp\.Abstractions\.UposCommonCodes\.PowerOnline') | StatusUpdateEvent: Power status \- The device is powered on\. |
