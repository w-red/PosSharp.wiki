#### [PosSharp.Abstractions](PosSharp.Abstractions.md 'PosSharp.Abstractions')

## UposErrorCode Enum

Represents standard UPOS result codes.

```csharp
public enum UposErrorCode
```
### Fields

<a name='PosSharp.Abstractions.UposErrorCode.Success'></a>

`Success` 0

Operation completed successfully.

<a name='PosSharp.Abstractions.UposErrorCode.Closed'></a>

`Closed` 101

The device is closed. (OPOS_E_CLOSED)

<a name='PosSharp.Abstractions.UposErrorCode.Claimed'></a>

`Claimed` 102

The device is claimed by another instance. (OPOS_E_CLAIMED)

<a name='PosSharp.Abstractions.UposErrorCode.NotOpen'></a>

`NotOpen` 103

The device is not open. (OPOS_E_NOTOPEN)

<a name='PosSharp.Abstractions.UposErrorCode.Disabled'></a>

`Disabled` 104

The device is not enabled. (OPOS_E_DISABLED)

<a name='PosSharp.Abstractions.UposErrorCode.NotClaimed'></a>

`NotClaimed` 105

The device is not claimed. (OPOS_E_NOTCLAIMED)

<a name='PosSharp.Abstractions.UposErrorCode.Illegal'></a>

`Illegal` 106

Invalid parameter or property value. (OPOS_E_ILLEGAL)

<a name='PosSharp.Abstractions.UposErrorCode.NoHardware'></a>

`NoHardware` 107

The physical hardware is not found. (OPOS_E_NOHARDWARE)

<a name='PosSharp.Abstractions.UposErrorCode.Offline'></a>

`Offline` 108

The device is offline. (OPOS_E_OFFLINE)

<a name='PosSharp.Abstractions.UposErrorCode.NoService'></a>

`NoService` 109

The service is not available. (OPOS_E_NOSERVICE)

<a name='PosSharp.Abstractions.UposErrorCode.Failure'></a>

`Failure` 111

General hardware error. (OPOS_E_FAILURE)

<a name='PosSharp.Abstractions.UposErrorCode.Timeout'></a>

`Timeout` 112

Operation timed out. (OPOS_E_TIMEOUT)

<a name='PosSharp.Abstractions.UposErrorCode.Busy'></a>

`Busy` 113

Device is busy with another operation. (OPOS_E_BUSY)

<a name='PosSharp.Abstractions.UposErrorCode.Extended'></a>

`Extended` 114

Device is in an error state. (OPOS_E_EXTENDED)

