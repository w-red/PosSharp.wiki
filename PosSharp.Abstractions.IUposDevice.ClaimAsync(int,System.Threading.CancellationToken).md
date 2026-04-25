#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions').[IUposDevice](PosSharp.Abstractions.IUposDevice.md 'PosSharp\.Abstractions\.IUposDevice')

## IUposDevice\.ClaimAsync\(int, CancellationToken\) Method

Claims exclusive access to the device\.

```csharp
System.Threading.Tasks.Task ClaimAsync(int timeout, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.ClaimAsync(int,System.Threading.CancellationToken).timeout'></a>

`timeout` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Timeout in milliseconds\.

<a name='PosSharp.Abstractions.IUposDevice.ClaimAsync(int,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.