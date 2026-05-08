<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[IUposMediator](PosSharp.Abstractions.IUposMediator 'PosSharp\.Abstractions\.IUposMediator')

## IUposMediator\.BeginOperation\(\) Method

Begins a device operation, setting the [IsBusy](PosSharp.Abstractions.IUposMediator.IsBusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') property to true\.
            Returns a disposable that automatically resets the busy state when disposed\.

```csharp
System.IDisposable BeginOperation();
```

#### Returns
[System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')  
A disposable to end the operation\.