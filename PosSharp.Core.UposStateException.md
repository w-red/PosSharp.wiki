<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## UposStateException Class

Exception thrown when a UPOS device is in an invalid state for the requested operation\.

```csharp
public sealed class UposStateException : System.InvalidOperationException
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception') &#129106; [System\.SystemException](https://learn.microsoft.com/en-us/dotnet/api/system.systemexception 'System\.SystemException') &#129106; [System\.InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception 'System\.InvalidOperationException') &#129106; UposStateException

| Constructors | |
| :--- | :--- |
| [UposStateException\(ControlState, IReadOnlyList&lt;ControlState&gt;, UposErrorCode\)](PosSharp.Core.UposStateException.#ctor.md#PosSharp.Core.UposStateException.UposStateException(PosSharp.Abstractions.ControlState,System.Collections.Generic.IReadOnlyList_PosSharp.Abstractions.ControlState_,PosSharp.Abstractions.UposErrorCode) 'PosSharp\.Core\.UposStateException\.UposStateException\(PosSharp\.Abstractions\.ControlState, System\.Collections\.Generic\.IReadOnlyList\<PosSharp\.Abstractions\.ControlState\>, PosSharp\.Abstractions\.UposErrorCode\)') | Initializes a new instance of the [UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException') class\. |
| [UposStateException\(string, UposErrorCode\)](PosSharp.Core.UposStateException.#ctor.md#PosSharp.Core.UposStateException.UposStateException(string,PosSharp.Abstractions.UposErrorCode) 'PosSharp\.Core\.UposStateException\.UposStateException\(string, PosSharp\.Abstractions\.UposErrorCode\)') | Initializes a new instance of the [UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException') class\. |

| Properties | |
| :--- | :--- |
| [AllowedStates](PosSharp.Core.UposStateException.AllowedStates.md 'PosSharp\.Core\.UposStateException\.AllowedStates') | Gets the list of states that were allowed for the operation\. |
| [CurrentState](PosSharp.Core.UposStateException.CurrentState.md 'PosSharp\.Core\.UposStateException\.CurrentState') | Gets the state of the device at the time the exception was thrown\. |
| [ErrorCode](PosSharp.Core.UposStateException.ErrorCode.md 'PosSharp\.Core\.UposStateException\.ErrorCode') | Gets the UPOS error code associated with this exception\. |
