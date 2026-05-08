<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.StatusUpdateEvents Property

Gets a stream of StatusUpdateEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposStatusUpdateEventArgs> StatusUpdateEvents { get; }
```

Implements [StatusUpdateEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.statusupdateevents 'PosSharp\.Abstractions\.IUposEventSink\.StatusUpdateEvents'), [StatusUpdateEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.statusupdateevents 'PosSharp\.Abstractions\.IUposDevice\.StatusUpdateEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposStatusUpdateEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposstatusupdateeventargs 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')