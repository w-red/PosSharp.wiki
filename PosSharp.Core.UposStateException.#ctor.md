<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')

## UposStateException Constructors

| Overloads | |
| :--- | :--- |
| [UposStateException\(ControlState, IReadOnlyList&lt;ControlState&gt;, UposErrorCode\)](PosSharp.Core.UposStateException.#ctor.md#PosSharp.Core.UposStateException.UposStateException(PosSharp.Abstractions.ControlState,System.Collections.Generic.IReadOnlyList_PosSharp.Abstractions.ControlState_,PosSharp.Abstractions.UposErrorCode) 'PosSharp\.Core\.UposStateException\.UposStateException\(PosSharp\.Abstractions\.ControlState, System\.Collections\.Generic\.IReadOnlyList\<PosSharp\.Abstractions\.ControlState\>, PosSharp\.Abstractions\.UposErrorCode\)') | Initializes a new instance of the [UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException') class\. |
| [UposStateException\(string, UposErrorCode\)](PosSharp.Core.UposStateException.#ctor.md#PosSharp.Core.UposStateException.UposStateException(string,PosSharp.Abstractions.UposErrorCode) 'PosSharp\.Core\.UposStateException\.UposStateException\(string, PosSharp\.Abstractions\.UposErrorCode\)') | Initializes a new instance of the [UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException') class\. |

<a name='ctor.md#PosSharp.Core.UposStateException.UposStateException(PosSharp.Abstractions.ControlState,System.Collections.Generic.IReadOnlyList_PosSharp.Abstractions.ControlState_,PosSharp.Abstractions.UposErrorCode)'></a>

## UposStateException\(ControlState, IReadOnlyList\<ControlState\>, UposErrorCode\) Constructor

Initializes a new instance of the [UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException') class\.

```csharp
public UposStateException(PosSharp.Abstractions.ControlState currentState, System.Collections.Generic.IReadOnlyList<PosSharp.Abstractions.ControlState> allowedStates, PosSharp.Abstractions.UposErrorCode errorCode=PosSharp.Abstractions.UposErrorCode.Failure);
```
#### Parameters

<a name='PosSharp.Core.UposStateException.UposStateException(PosSharp.Abstractions.ControlState,System.Collections.Generic.IReadOnlyList_PosSharp.Abstractions.ControlState_,PosSharp.Abstractions.UposErrorCode).currentState'></a>

`currentState` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The current state of the device\.

<a name='PosSharp.Core.UposStateException.UposStateException(PosSharp.Abstractions.ControlState,System.Collections.Generic.IReadOnlyList_PosSharp.Abstractions.ControlState_,PosSharp.Abstractions.UposErrorCode).allowedStates'></a>

`allowedStates` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The states that would have been valid for the operation\.

<a name='PosSharp.Core.UposStateException.UposStateException(PosSharp.Abstractions.ControlState,System.Collections.Generic.IReadOnlyList_PosSharp.Abstractions.ControlState_,PosSharp.Abstractions.UposErrorCode).errorCode'></a>

`errorCode` [PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')

The UPOS error code associated with this state exception\.

<a name='ctor.md#PosSharp.Core.UposStateException.UposStateException(string,PosSharp.Abstractions.UposErrorCode)'></a>

## UposStateException\(string, UposErrorCode\) Constructor

Initializes a new instance of the [UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException') class\.

```csharp
public UposStateException(string message, PosSharp.Abstractions.UposErrorCode errorCode=PosSharp.Abstractions.UposErrorCode.Failure);
```
#### Parameters

<a name='PosSharp.Core.UposStateException.UposStateException(string,PosSharp.Abstractions.UposErrorCode).message'></a>

`message` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The exception message\.

<a name='PosSharp.Core.UposStateException.UposStateException(string,PosSharp.Abstractions.UposErrorCode).errorCode'></a>

`errorCode` [PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')

The UPOS error code associated with this state exception\.