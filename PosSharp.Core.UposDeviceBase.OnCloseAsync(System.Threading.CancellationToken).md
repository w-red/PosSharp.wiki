#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.OnCloseAsync\(CancellationToken\) Method

Called by [CloseAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.CloseAsync(System.Threading.CancellationToken).md 'PosSharp\.Core\.UposDeviceBase\.CloseAsync\(System\.Threading\.CancellationToken\)') to perform device\-specific close logic\.

```csharp
protected abstract System.Threading.Tasks.Task OnCloseAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnCloseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.