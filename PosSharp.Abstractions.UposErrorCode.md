<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposErrorCode Enum

Represents standard UPOS result codes\.

```csharp
public enum UposErrorCode
```
### Fields

<a name='PosSharp.Abstractions.UposErrorCode.Success'></a>

`Success` 0

Operation completed successfully\.

<a name='PosSharp.Abstractions.UposErrorCode.Closed'></a>

`Closed` 101

The device is closed\. \(OPOS\_E\_CLOSED\)

<a name='PosSharp.Abstractions.UposErrorCode.Claimed'></a>

`Claimed` 102

The device is claimed by another instance\. \(OPOS\_E\_CLAIMED\)

<a name='PosSharp.Abstractions.UposErrorCode.NotOpen'></a>

`NotOpen` 103

The device is not open\. \(OPOS\_E\_NOTOPEN\)

<a name='PosSharp.Abstractions.UposErrorCode.Disabled'></a>

`Disabled` 104

The device is not enabled\. \(OPOS\_E\_DISABLED\)

<a name='PosSharp.Abstractions.UposErrorCode.NotClaimed'></a>

`NotClaimed` 105

The device is not claimed\. \(OPOS\_E\_NOTCLAIMED\)

<a name='PosSharp.Abstractions.UposErrorCode.Illegal'></a>

`Illegal` 106

Invalid parameter or property value\. \(OPOS\_E\_ILLEGAL\)

<a name='PosSharp.Abstractions.UposErrorCode.NoHardware'></a>

`NoHardware` 107

The physical hardware is not found\. \(OPOS\_E\_NOHARDWARE\)

<a name='PosSharp.Abstractions.UposErrorCode.Offline'></a>

`Offline` 108

The device is offline\. \(OPOS\_E\_OFFLINE\)

<a name='PosSharp.Abstractions.UposErrorCode.NoService'></a>

`NoService` 109

The service is not available\. \(OPOS\_E\_NOSERVICE\)

<a name='PosSharp.Abstractions.UposErrorCode.Failure'></a>

`Failure` 111

General hardware error\. \(OPOS\_E\_FAILURE\)

<a name='PosSharp.Abstractions.UposErrorCode.Timeout'></a>

`Timeout` 112

Operation timed out\. \(OPOS\_E\_TIMEOUT\)

<a name='PosSharp.Abstractions.UposErrorCode.Busy'></a>

`Busy` 113

Device is busy with another operation\. \(OPOS\_E\_BUSY\)

<a name='PosSharp.Abstractions.UposErrorCode.Extended'></a>

`Extended` 114

Device is in an error state\. \(OPOS\_E\_EXTENDED\)