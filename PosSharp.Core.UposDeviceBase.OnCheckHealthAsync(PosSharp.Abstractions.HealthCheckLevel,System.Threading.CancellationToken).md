<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.OnCheckHealthAsync\(HealthCheckLevel, CancellationToken\) Method

Called by [CheckHealthAsync\(HealthCheckLevel, CancellationToken\)](PosSharp.Core.UposDeviceBase.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).md 'PosSharp\.Core\.UposDeviceBase\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel, System\.Threading\.CancellationToken\)') to perform health check logic\.

```csharp
protected abstract System.Threading.Tasks.Task<string> OnCheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel level, System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnCheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).level'></a>

`level` [PosSharp\.Abstractions\.HealthCheckLevel](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.healthchecklevel 'PosSharp\.Abstractions\.HealthCheckLevel')

Level of health check\.

<a name='PosSharp.Core.UposDeviceBase.OnCheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
Checking result text\.