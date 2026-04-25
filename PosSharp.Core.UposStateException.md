#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## UposStateException Class

Exception thrown when a UPOS device is in an invalid state for the requested operation\.

```csharp
public sealed class UposStateException : System.InvalidOperationException
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception') &#129106; [System\.SystemException](https://learn.microsoft.com/en-us/dotnet/api/system.systemexception 'System\.SystemException') &#129106; [System\.InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception 'System\.InvalidOperationException') &#129106; UposStateException
### Constructors

<a name='PosSharp.Core.UposStateException.UposStateException(PosSharp.Abstractions.ControlState,System.Collections.Generic.IReadOnlyList_PosSharp.Abstractions.ControlState_,PosSharp.Abstractions.UposErrorCode)'></a>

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

<a name='PosSharp.Core.UposStateException.UposStateException(string,PosSharp.Abstractions.UposErrorCode)'></a>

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
### Properties

<a name='PosSharp.Core.UposStateException.AllowedStates'></a>

## UposStateException\.AllowedStates Property

Gets the list of states that were allowed for the operation\.

```csharp
public System.Collections.Generic.IReadOnlyList<PosSharp.Abstractions.ControlState> AllowedStates { get; }
```

#### Property Value
[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='PosSharp.Core.UposStateException.CurrentState'></a>

## UposStateException\.CurrentState Property

Gets the state of the device at the time the exception was thrown\.

```csharp
public PosSharp.Abstractions.ControlState CurrentState { get; }
```

#### Property Value
[PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

<a name='PosSharp.Core.UposStateException.ErrorCode'></a>

## UposStateException\.ErrorCode Property

Gets the UPOS error code associated with this exception\.

```csharp
public PosSharp.Abstractions.UposErrorCode ErrorCode { get; }
```

#### Property Value
[PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')