#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.OnEnableAsync\(CancellationToken\) Method

Called by [SetEnabledAsync\(bool, CancellationToken\)](PosSharp.Core.UposDeviceBase.SetEnabledAsync(bool,System.Threading.CancellationToken).md 'PosSharp\.Core\.UposDeviceBase\.SetEnabledAsync\(bool, System\.Threading\.CancellationToken\)') when enabling the device\.

```csharp
protected abstract System.Threading.Tasks.Task OnEnableAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnEnableAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.