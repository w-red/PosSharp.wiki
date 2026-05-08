<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[IUposDevice](PosSharp.Abstractions.IUposDevice 'PosSharp\.Abstractions\.IUposDevice')

## IUposDevice\.CheckHealthText Property

Gets a text description of the results of the last [CheckHealthAsync\(HealthCheckLevel, CancellationToken\)](PosSharp.Abstractions.IUposDevice.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel, System\.Threading\.CancellationToken\)') call\.

```csharp
string CheckHealthText { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')