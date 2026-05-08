<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.OnClaimAsync\(int, CancellationToken\) Method

Called by [ClaimAsync\(int, CancellationToken\)](PosSharp.Core.UposDeviceBase.ClaimAsync(int,System.Threading.CancellationToken).md 'PosSharp\.Core\.UposDeviceBase\.ClaimAsync\(int, System\.Threading\.CancellationToken\)') to perform device\-specific claim logic\.

```csharp
protected abstract System.Threading.Tasks.Task OnClaimAsync(int timeout, System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnClaimAsync(int,System.Threading.CancellationToken).timeout'></a>

`timeout` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Timeout in milliseconds\.

<a name='PosSharp.Core.UposDeviceBase.OnClaimAsync(int,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.