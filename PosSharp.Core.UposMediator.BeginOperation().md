<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposMediator](PosSharp.Core.UposMediator 'PosSharp\.Core\.UposMediator')

## UposMediator\.BeginOperation\(\) Method

Begins a device operation, setting the [PosSharp\.Abstractions\.IUposMediator\.IsBusy](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.isbusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') property to true\.
            Returns a disposable that automatically resets the busy state when disposed\.

```csharp
public virtual System.IDisposable BeginOperation();
```

Implements [BeginOperation\(\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.beginoperation 'PosSharp\.Abstractions\.IUposMediator\.BeginOperation')

#### Returns
[System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')  
A disposable to end the operation\.