#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator')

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