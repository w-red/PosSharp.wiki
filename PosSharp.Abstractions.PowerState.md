<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## PowerState Enum

Specifies the current power state of the device\.

```csharp
public enum PowerState
```
### Fields

<a name='PosSharp.Abstractions.PowerState.Unknown'></a>

`Unknown` 0

The power state is unknown or not supported\.

<a name='PosSharp.Abstractions.PowerState.Online'></a>

`Online` 2001

The device is powered on\.

<a name='PosSharp.Abstractions.PowerState.Off'></a>

`Off` 2002

The device is powered off\.

<a name='PosSharp.Abstractions.PowerState.Offline'></a>

`Offline` 2003

The device is powered on but offline\.

<a name='PosSharp.Abstractions.PowerState.OffOffline'></a>

`OffOffline` 2004

The device is powered off and offline\.