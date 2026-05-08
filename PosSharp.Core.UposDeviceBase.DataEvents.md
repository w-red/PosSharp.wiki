<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.DataEvents Property

Gets a stream of DataEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposDataEventArgs> DataEvents { get; }
```

Implements [DataEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.dataevents 'PosSharp\.Abstractions\.IUposEventSink\.DataEvents'), [DataEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.dataevents 'PosSharp\.Abstractions\.IUposDevice\.DataEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposDataEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposdataeventargs 'PosSharp\.Abstractions\.UposDataEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')