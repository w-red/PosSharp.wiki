#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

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