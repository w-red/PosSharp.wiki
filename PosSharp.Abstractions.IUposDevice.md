#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## IUposDevice Interface

Basic interface for all UPOS devices, providing common lifecycle and state management\.

```csharp
public interface IUposDevice : System.IDisposable
```

Implements [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')
### Properties

<a name='PosSharp.Abstractions.IUposDevice.AutoDisable'></a>

## IUposDevice\.AutoDisable Property

Gets or sets a value indicating whether the device is automatically disabled after a data event is fired\.

```csharp
bool AutoDisable { get; set; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.IUposDevice.Capabilities'></a>

## IUposDevice\.Capabilities Property

Gets the frozen capabilities of the device\.

```csharp
PosSharp.Abstractions.UposCapabilities Capabilities { get; }
```

#### Property Value
[UposCapabilities](PosSharp.Abstractions.UposCapabilities.md 'PosSharp\.Abstractions\.UposCapabilities')

<a name='PosSharp.Abstractions.IUposDevice.CapPowerReporting'></a>

## IUposDevice\.CapPowerReporting Property

Gets the power reporting capabilities of the device\.

```csharp
PosSharp.Abstractions.PowerReporting CapPowerReporting { get; }
```

#### Property Value
[PowerReporting](PosSharp.Abstractions.PowerReporting.md 'PosSharp\.Abstractions\.PowerReporting')

<a name='PosSharp.Abstractions.IUposDevice.CheckHealthText'></a>

## IUposDevice\.CheckHealthText Property

Gets a text description of the results of the last [CheckHealthAsync\(HealthCheckLevel, CancellationToken\)](PosSharp.Abstractions.IUposDevice.md#PosSharp.Abstractions.IUposDevice.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken) 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel, System\.Threading\.CancellationToken\)') call\.

```csharp
string CheckHealthText { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Abstractions.IUposDevice.DataCount'></a>

## IUposDevice\.DataCount Property

Gets the number of data events currently queued\.

```csharp
int DataCount { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.IUposDevice.DataEventEnabled'></a>

## IUposDevice\.DataEventEnabled Property

Gets a value indicating whether data event notification is enabled\.

```csharp
bool DataEventEnabled { get; set; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.IUposDevice.DataEventEnabledProperty'></a>

## IUposDevice\.DataEventEnabledProperty Property

Gets a value indicating whether data event notification is enabled \(Reactive\)\.

```csharp
R3.ReadOnlyReactiveProperty<bool> DataEventEnabledProperty { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposDevice.DataEvents'></a>

## IUposDevice\.DataEvents Property

Gets the sequence of data events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposDataEventArgs> DataEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposDataEventArgs](PosSharp.Abstractions.UposDataEventArgs.md 'PosSharp\.Abstractions\.UposDataEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposDevice.DeviceDescription'></a>

## IUposDevice\.DeviceDescription Property

Gets a description of the physical device\.

```csharp
string DeviceDescription { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Abstractions.IUposDevice.DeviceName'></a>

## IUposDevice\.DeviceName Property

Gets the name of the physical device\.

```csharp
string DeviceName { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Abstractions.IUposDevice.DirectIoEvents'></a>

## IUposDevice\.DirectIoEvents Property

Gets the sequence of direct IO events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposDirectIoEventArgs> DirectIoEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposDirectIoEventArgs](PosSharp.Abstractions.UposDirectIoEventArgs.md 'PosSharp\.Abstractions\.UposDirectIoEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposDevice.ErrorEvents'></a>

## IUposDevice\.ErrorEvents Property

Gets the sequence of error events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposErrorEventArgs> ErrorEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposErrorEventArgs](PosSharp.Abstractions.UposErrorEventArgs.md 'PosSharp\.Abstractions\.UposErrorEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposDevice.IsBusy'></a>

## IUposDevice\.IsBusy Property

Gets a value indicating whether the device is currently processing an operation\.

```csharp
R3.ReadOnlyReactiveProperty<bool> IsBusy { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposDevice.IsBusyValue'></a>

## IUposDevice\.IsBusyValue Property

Gets a value indicating whether the device is currently processing an operation \(Synchronous\)\.

```csharp
bool IsBusyValue { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.IUposDevice.IsClaimed'></a>

## IUposDevice\.IsClaimed Property

Gets a value indicating whether the device is claimed\.

```csharp
bool IsClaimed { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.IUposDevice.IsEnabled'></a>

## IUposDevice\.IsEnabled Property

Gets a value indicating whether the device is enabled\.

```csharp
bool IsEnabled { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.IUposDevice.IsOpen'></a>

## IUposDevice\.IsOpen Property

Gets a value indicating whether the device is open\.

```csharp
bool IsOpen { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.IUposDevice.LastError'></a>

## IUposDevice\.LastError Property

Gets the result code of the last completed operation\.

```csharp
R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.UposErrorCode> LastError { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposDevice.OutputCompleteEvents'></a>

## IUposDevice\.OutputCompleteEvents Property

Gets the sequence of output complete events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposOutputCompleteEventArgs> OutputCompleteEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposOutputCompleteEventArgs](PosSharp.Abstractions.UposOutputCompleteEventArgs.md 'PosSharp\.Abstractions\.UposOutputCompleteEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposDevice.PowerNotify'></a>

## IUposDevice\.PowerNotify Property

Gets or sets the power notification mode\.

```csharp
PosSharp.Abstractions.PowerNotify PowerNotify { get; set; }
```

#### Property Value
[PowerNotify](PosSharp.Abstractions.PowerNotify.md 'PosSharp\.Abstractions\.PowerNotify')

<a name='PosSharp.Abstractions.IUposDevice.PowerState'></a>

## IUposDevice\.PowerState Property

Gets the current power state of the device\.

```csharp
PosSharp.Abstractions.PowerState PowerState { get; }
```

#### Property Value
[PowerState](PosSharp.Abstractions.PowerState.md 'PosSharp\.Abstractions\.PowerState')

<a name='PosSharp.Abstractions.IUposDevice.ResultCodeExtended'></a>

## IUposDevice\.ResultCodeExtended Property

Gets the extended result code of the last completed operation\.

```csharp
int ResultCodeExtended { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.IUposDevice.ServiceObjectDescription'></a>

## IUposDevice\.ServiceObjectDescription Property

Gets a description of the Service Object\.

```csharp
string ServiceObjectDescription { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Abstractions.IUposDevice.ServiceObjectVersion'></a>

## IUposDevice\.ServiceObjectVersion Property

Gets the version of the Service Object\.

```csharp
string ServiceObjectVersion { get; }
```

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Abstractions.IUposDevice.State'></a>

## IUposDevice\.State Property

Gets the current logical state of the device\.

```csharp
R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.ControlState> State { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[ControlState](PosSharp.Abstractions.ControlState.md 'PosSharp\.Abstractions\.ControlState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposDevice.StatusUpdateEvents'></a>

## IUposDevice\.StatusUpdateEvents Property

Gets the sequence of status update events fired by the device\.

```csharp
R3.Observable<PosSharp.Abstractions.UposStatusUpdateEventArgs> StatusUpdateEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposStatusUpdateEventArgs](PosSharp.Abstractions.UposStatusUpdateEventArgs.md 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')
### Methods

<a name='PosSharp.Abstractions.IUposDevice.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken)'></a>

## IUposDevice\.CheckHealthAsync\(HealthCheckLevel, CancellationToken\) Method

Tests the health of the device\.

```csharp
System.Threading.Tasks.Task CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel level, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).level'></a>

`level` [HealthCheckLevel](PosSharp.Abstractions.HealthCheckLevel.md 'PosSharp\.Abstractions\.HealthCheckLevel')

The level of health check to perform\.

<a name='PosSharp.Abstractions.IUposDevice.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Abstractions.IUposDevice.ClaimAsync(int,System.Threading.CancellationToken)'></a>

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

<a name='PosSharp.Abstractions.IUposDevice.ClearInputAsync(System.Threading.CancellationToken)'></a>

## IUposDevice\.ClearInputAsync\(CancellationToken\) Method

Clears all pending input data\.

```csharp
System.Threading.Tasks.Task ClearInputAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.ClearInputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Abstractions.IUposDevice.ClearOutputAsync(System.Threading.CancellationToken)'></a>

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

<a name='PosSharp.Abstractions.IUposDevice.CloseAsync(System.Threading.CancellationToken)'></a>

## IUposDevice\.CloseAsync\(CancellationToken\) Method

Closes communication with the device\.

```csharp
System.Threading.Tasks.Task CloseAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.CloseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Abstractions.IUposDevice.DirectIOAsync(int,int,object,System.Threading.CancellationToken)'></a>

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

<a name='PosSharp.Abstractions.IUposDevice.OpenAsync(System.Threading.CancellationToken)'></a>

## IUposDevice\.OpenAsync\(CancellationToken\) Method

Attempts to open the device for communication\.

```csharp
System.Threading.Tasks.Task OpenAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.OpenAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Abstractions.IUposDevice.ReleaseAsync(System.Threading.CancellationToken)'></a>

## IUposDevice\.ReleaseAsync\(CancellationToken\) Method

Releases exclusive access to the device\.

```csharp
System.Threading.Tasks.Task ReleaseAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.ReleaseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Abstractions.IUposDevice.SetEnabledAsync(bool,System.Threading.CancellationToken)'></a>

## IUposDevice\.SetEnabledAsync\(bool, CancellationToken\) Method

Enables or disables the device\.

```csharp
System.Threading.Tasks.Task SetEnabledAsync(bool enabled, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Abstractions.IUposDevice.SetEnabledAsync(bool,System.Threading.CancellationToken).enabled'></a>

`enabled` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') to enable; [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') to disable\.

<a name='PosSharp.Abstractions.IUposDevice.SetEnabledAsync(bool,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.