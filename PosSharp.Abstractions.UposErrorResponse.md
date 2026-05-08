<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposErrorResponse Enum

Specifies the response to a device error\.

```csharp
public enum UposErrorResponse
```
### Fields

<a name='PosSharp.Abstractions.UposErrorResponse.None'></a>

`None` 0

No specific response or default\.

<a name='PosSharp.Abstractions.UposErrorResponse.Retry'></a>

`Retry` 1

The error should be ignored\.

<a name='PosSharp.Abstractions.UposErrorResponse.Clear'></a>

`Clear` 2

The error should be reported as clear\.