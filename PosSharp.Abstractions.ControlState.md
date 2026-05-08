<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## ControlState Enum

Represents the logical state of a UPOS device\.

```csharp
public enum ControlState
```
### Fields

<a name='PosSharp.Abstractions.ControlState.Closed'></a>

`Closed` 0

The device is closed and not initialized\.

<a name='PosSharp.Abstractions.ControlState.Idle'></a>

`Idle` 1

The device is open but not yet claimed\.

<a name='PosSharp.Abstractions.ControlState.Claimed'></a>

`Claimed` 2

The device is open and claimed, but not yet enabled\.

<a name='PosSharp.Abstractions.ControlState.Enabled'></a>

`Enabled` 3

The device is open, claimed, and enabled\.

<a name='PosSharp.Abstractions.ControlState.Busy'></a>

`Busy` 4

The device is currently executing an operation\.

<a name='PosSharp.Abstractions.ControlState.Error'></a>

`Error` 5

The device has encountered an unrecoverable error\.