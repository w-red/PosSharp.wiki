<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[IUposDevice](PosSharp.Abstractions.IUposDevice 'PosSharp\.Abstractions\.IUposDevice')

## IUposDevice\.DirectIoEvents Property

Gets the sequence of direct IO events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposDirectIoEventArgs> DirectIoEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposDirectIoEventArgs](PosSharp.Abstractions.UposDirectIoEventArgs 'PosSharp\.Abstractions\.UposDirectIoEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')