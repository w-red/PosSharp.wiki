<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.PublishDataEvent\(UposDataEventArgs\) Method

Publishes a DataEvent to subscribers or buffers it if notification is disabled\.

```csharp
protected void PublishDataEvent(PosSharp.Abstractions.UposDataEventArgs args);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.PublishDataEvent(PosSharp.Abstractions.UposDataEventArgs).args'></a>

`args` [PosSharp\.Abstractions\.UposDataEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposdataeventargs 'PosSharp\.Abstractions\.UposDataEventArgs')

The event arguments\.