#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions').[IUposMediator](PosSharp.Abstractions.IUposMediator.md 'PosSharp\.Abstractions\.IUposMediator')

## IUposMediator\.BeginOperation\(\) Method

Begins a device operation, setting the [IsBusy](PosSharp.Abstractions.IUposMediator.IsBusy.md 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') property to true\.
            Returns a disposable that automatically resets the busy state when disposed\.

```csharp
System.IDisposable BeginOperation();
```

#### Returns
[System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')  
A disposable to end the operation\.