#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.OnReleaseAsync\(CancellationToken\) Method

Called by [ReleaseAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.ReleaseAsync(System.Threading.CancellationToken).md 'PosSharp\.Core\.UposDeviceBase\.ReleaseAsync\(System\.Threading\.CancellationToken\)') to perform device\-specific release logic\.

```csharp
protected abstract System.Threading.Tasks.Task OnReleaseAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnReleaseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.