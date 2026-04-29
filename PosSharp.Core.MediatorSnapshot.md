#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## MediatorSnapshot Record

Represents an internal state snapshot of the `UposMediator`\.

```csharp
public sealed record MediatorSnapshot : IEquatable<MediatorSnapshot>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; MediatorSnapshot

### Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `State` | [ControlState](PosSharp.Abstractions.ControlState.md) | Current logical state of the device\. |
| `IsBusy` | `bool` | Indicates if the device is currently executing an operation\. |
| `LastError` | [UposErrorCode](PosSharp.Abstractions.UposErrorCode.md) | The last error code occurred\. |
| `LastErrorExtended` | `int` | The last extended error code occurred\. |
| `DataCount` | `int` | Number of data events currently queued\. |

## Initial Property

Gets the default initial state\.

```csharp
public static PosSharp.Core.MediatorSnapshot Initial { get; }
```
