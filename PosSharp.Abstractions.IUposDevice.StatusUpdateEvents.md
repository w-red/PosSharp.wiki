#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions').[IUposDevice](PosSharp.Abstractions.IUposDevice.md 'PosSharp\.Abstractions\.IUposDevice')

## IUposDevice\.StatusUpdateEvents Property

Gets the sequence of status update events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposStatusUpdateEventArgs> StatusUpdateEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposStatusUpdateEventArgs](PosSharp.Abstractions.UposStatusUpdateEventArgs.md 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')