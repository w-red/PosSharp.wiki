<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.ErrorEvents Property

Gets a stream of ErrorEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposErrorEventArgs> ErrorEvents { get; }
```

Implements [ErrorEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.errorevents 'PosSharp\.Abstractions\.IUposEventSink\.ErrorEvents'), [ErrorEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.errorevents 'PosSharp\.Abstractions\.IUposDevice\.ErrorEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposErrorEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerroreventargs 'PosSharp\.Abstractions\.UposErrorEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')