<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.DirectIoEvents Property

Gets a stream of DirectIOEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposDirectIoEventArgs> DirectIoEvents { get; }
```

Implements [DirectIoEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.directioevents 'PosSharp\.Abstractions\.IUposEventSink\.DirectIoEvents'), [DirectIoEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.directioevents 'PosSharp\.Abstractions\.IUposDevice\.DirectIoEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposDirectIoEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposdirectioeventargs 'PosSharp\.Abstractions\.UposDirectIoEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')