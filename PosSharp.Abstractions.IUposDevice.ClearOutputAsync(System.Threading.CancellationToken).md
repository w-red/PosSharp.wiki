#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions').[IUposDevice](PosSharp.Abstractions.IUposDevice.md 'PosSharp\.Abstractions\.IUposDevice')

## IUposDevice\.ClearOutputAsync\(CancellationToken\) Method

Clears all pending buffered output data\.

```csharp
System.Threading.Tasks.Task ClearOutputAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.ClearOutputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.