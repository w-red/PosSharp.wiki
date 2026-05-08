<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[IUposDevice](PosSharp.Abstractions.IUposDevice 'PosSharp\.Abstractions\.IUposDevice')

## IUposDevice\.DirectIOAsync\(int, int, object, CancellationToken\) Method

Sends a direct command to the device\.

```csharp
System.Threading.Tasks.Task DirectIOAsync(int command, int data, object obj, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.DirectIOAsync(int,int,object,System.Threading.CancellationToken).command'></a>

`command` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The command to send\.

<a name='PosSharp.Abstractions.IUposDevice.DirectIOAsync(int,int,object,System.Threading.CancellationToken).data'></a>

`data` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Input/output data value\.

<a name='PosSharp.Abstractions.IUposDevice.DirectIOAsync(int,int,object,System.Threading.CancellationToken).obj'></a>

`obj` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

Input/output object\.

<a name='PosSharp.Abstractions.IUposDevice.DirectIOAsync(int,int,object,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.