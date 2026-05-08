<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[IUposDevice](PosSharp.Abstractions.IUposDevice 'PosSharp\.Abstractions\.IUposDevice')

## IUposDevice\.ErrorEvents Property

Gets the sequence of error events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposErrorEventArgs> ErrorEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposErrorEventArgs](PosSharp.Abstractions.UposErrorEventArgs 'PosSharp\.Abstractions\.UposErrorEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')