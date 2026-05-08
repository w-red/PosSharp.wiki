<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.OnClearOutputAsync\(CancellationToken\) Method

Called by [ClearOutputAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.ClearOutputAsync(System.Threading.CancellationToken).md 'PosSharp\.Core\.UposDeviceBase\.ClearOutputAsync\(System\.Threading\.CancellationToken\)') to clear output buffers\.

```csharp
protected abstract System.Threading.Tasks.Task OnClearOutputAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnClearOutputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.