<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase')

## UposDeviceBase\.BeginOperation\(\) Method

Begins a device operation, setting the [IsBusy](PosSharp.Core.UposDeviceBase.IsBusy.md 'PosSharp\.Core\.UposDeviceBase\.IsBusy') property to true\.
Returns a disposable that automatically resets the busy state when disposed\.

```csharp
protected System.IDisposable BeginOperation();
```

#### Returns
[System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')  
A disposable to end the operation\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
The device is not enabled or already busy\.