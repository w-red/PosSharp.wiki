#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.OnClearInputAsync\(CancellationToken\) Method

Called by [ClearInputAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.ClearInputAsync(System.Threading.CancellationToken).md 'PosSharp\.Core\.UposDeviceBase\.ClearInputAsync\(System\.Threading\.CancellationToken\)') to clear input buffers\.

```csharp
protected abstract System.Threading.Tasks.Task OnClearInputAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnClearInputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.