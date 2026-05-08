<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## IUposDevice Interface

Basic interface for all UPOS devices, providing common lifecycle and state management\.

```csharp
public interface IUposDevice : System.IDisposable
```

Implements [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')

| Properties | |
| :--- | :--- |
| [AutoDisable](PosSharp.Abstractions.IUposDevice.AutoDisable 'PosSharp\.Abstractions\.IUposDevice\.AutoDisable') | Gets or sets a value indicating whether the device is automatically disabled after a data event is fired\. |
| [Capabilities](PosSharp.Abstractions.IUposDevice.Capabilities 'PosSharp\.Abstractions\.IUposDevice\.Capabilities') | Gets the frozen capabilities of the device\. |
| [CapPowerReporting](PosSharp.Abstractions.IUposDevice.CapPowerReporting 'PosSharp\.Abstractions\.IUposDevice\.CapPowerReporting') | Gets the power reporting capabilities of the device\. |
| [CheckHealthText](PosSharp.Abstractions.IUposDevice.CheckHealthText 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthText') | Gets a text description of the results of the last [CheckHealthAsync\(HealthCheckLevel, CancellationToken\)](PosSharp.Abstractions.IUposDevice.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel, System\.Threading\.CancellationToken\)') call\. |
| [DataCount](PosSharp.Abstractions.IUposDevice.DataCount 'PosSharp\.Abstractions\.IUposDevice\.DataCount') | Gets the number of data events currently queued\. |
| [DataEventEnabled](PosSharp.Abstractions.IUposDevice.DataEventEnabled 'PosSharp\.Abstractions\.IUposDevice\.DataEventEnabled') | Gets a value indicating whether data event notification is enabled\. |
| [DataEventEnabledProperty](PosSharp.Abstractions.IUposDevice.DataEventEnabledProperty 'PosSharp\.Abstractions\.IUposDevice\.DataEventEnabledProperty') | Gets a value indicating whether data event notification is enabled \(Reactive\)\. |
| [DataEvents](PosSharp.Abstractions.IUposDevice.DataEvents 'PosSharp\.Abstractions\.IUposDevice\.DataEvents') | Gets the sequence of data events fired by the device\. |
| [DeviceDescription](PosSharp.Abstractions.IUposDevice.DeviceDescription 'PosSharp\.Abstractions\.IUposDevice\.DeviceDescription') | Gets a description of the physical device\. |
| [DeviceName](PosSharp.Abstractions.IUposDevice.DeviceName 'PosSharp\.Abstractions\.IUposDevice\.DeviceName') | Gets the name of the physical device\. |
| [DirectIoEvents](PosSharp.Abstractions.IUposDevice.DirectIoEvents 'PosSharp\.Abstractions\.IUposDevice\.DirectIoEvents') | Gets the sequence of direct IO events fired by the device\. |
| [ErrorEvents](PosSharp.Abstractions.IUposDevice.ErrorEvents 'PosSharp\.Abstractions\.IUposDevice\.ErrorEvents') | Gets the sequence of error events fired by the device\. |
| [IsBusy](PosSharp.Abstractions.IUposDevice.IsBusy 'PosSharp\.Abstractions\.IUposDevice\.IsBusy') | Gets a value indicating whether the device is currently processing an operation\. |
| [IsBusyValue](PosSharp.Abstractions.IUposDevice.IsBusyValue 'PosSharp\.Abstractions\.IUposDevice\.IsBusyValue') | Gets a value indicating whether the device is currently processing an operation \(Synchronous\)\. |
| [IsClaimed](PosSharp.Abstractions.IUposDevice.IsClaimed 'PosSharp\.Abstractions\.IUposDevice\.IsClaimed') | Gets a value indicating whether the device is claimed\. |
| [IsEnabled](PosSharp.Abstractions.IUposDevice.IsEnabled 'PosSharp\.Abstractions\.IUposDevice\.IsEnabled') | Gets a value indicating whether the device is enabled\. |
| [IsOpen](PosSharp.Abstractions.IUposDevice.IsOpen 'PosSharp\.Abstractions\.IUposDevice\.IsOpen') | Gets a value indicating whether the device is open\. |
| [LastError](PosSharp.Abstractions.IUposDevice.LastError 'PosSharp\.Abstractions\.IUposDevice\.LastError') | Gets the result code of the last completed operation\. |
| [OutputCompleteEvents](PosSharp.Abstractions.IUposDevice.OutputCompleteEvents 'PosSharp\.Abstractions\.IUposDevice\.OutputCompleteEvents') | Gets the sequence of output complete events fired by the device\. |
| [PowerNotify](PosSharp.Abstractions.IUposDevice.PowerNotify 'PosSharp\.Abstractions\.IUposDevice\.PowerNotify') | Gets or sets the power notification mode\. |
| [PowerState](PosSharp.Abstractions.IUposDevice.PowerState 'PosSharp\.Abstractions\.IUposDevice\.PowerState') | Gets the current power state of the device\. |
| [ResultCodeExtended](PosSharp.Abstractions.IUposDevice.ResultCodeExtended 'PosSharp\.Abstractions\.IUposDevice\.ResultCodeExtended') | Gets the extended result code of the last completed operation\. |
| [ServiceObjectDescription](PosSharp.Abstractions.IUposDevice.ServiceObjectDescription 'PosSharp\.Abstractions\.IUposDevice\.ServiceObjectDescription') | Gets a description of the Service Object\. |
| [ServiceObjectVersion](PosSharp.Abstractions.IUposDevice.ServiceObjectVersion 'PosSharp\.Abstractions\.IUposDevice\.ServiceObjectVersion') | Gets the version of the Service Object\. |
| [State](PosSharp.Abstractions.IUposDevice.State 'PosSharp\.Abstractions\.IUposDevice\.State') | Gets the current logical state of the device\. |
| [StatusUpdateEvents](PosSharp.Abstractions.IUposDevice.StatusUpdateEvents 'PosSharp\.Abstractions\.IUposDevice\.StatusUpdateEvents') | Gets the sequence of status update events fired by the device\. |

| Methods | |
| :--- | :--- |
| [CheckHealthAsync\(HealthCheckLevel, CancellationToken\)](PosSharp.Abstractions.IUposDevice.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel, System\.Threading\.CancellationToken\)') | Tests the health of the device\. |
| [ClaimAsync\(int, CancellationToken\)](PosSharp.Abstractions.IUposDevice.ClaimAsync(int,System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.ClaimAsync\(int, System\.Threading\.CancellationToken\)') | Claims exclusive access to the device\. |
| [ClearInputAsync\(CancellationToken\)](PosSharp.Abstractions.IUposDevice.ClearInputAsync(System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.ClearInputAsync\(System\.Threading\.CancellationToken\)') | Clears all pending input data\. |
| [ClearOutputAsync\(CancellationToken\)](PosSharp.Abstractions.IUposDevice.ClearOutputAsync(System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.ClearOutputAsync\(System\.Threading\.CancellationToken\)') | Clears all pending buffered output data\. |
| [CloseAsync\(CancellationToken\)](PosSharp.Abstractions.IUposDevice.CloseAsync(System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.CloseAsync\(System\.Threading\.CancellationToken\)') | Closes communication with the device\. |
| [DirectIOAsync\(int, int, object, CancellationToken\)](PosSharp.Abstractions.IUposDevice.DirectIOAsync(int,int,object,System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.DirectIOAsync\(int, int, object, System\.Threading\.CancellationToken\)') | Sends a direct command to the device\. |
| [OpenAsync\(CancellationToken\)](PosSharp.Abstractions.IUposDevice.OpenAsync(System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.OpenAsync\(System\.Threading\.CancellationToken\)') | Attempts to open the device for communication\. |
| [ReleaseAsync\(CancellationToken\)](PosSharp.Abstractions.IUposDevice.ReleaseAsync(System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.ReleaseAsync\(System\.Threading\.CancellationToken\)') | Releases exclusive access to the device\. |
| [SetEnabledAsync\(bool, CancellationToken\)](PosSharp.Abstractions.IUposDevice.SetEnabledAsync(bool,System.Threading.CancellationToken).md 'PosSharp\.Abstractions\.IUposDevice\.SetEnabledAsync\(bool, System\.Threading\.CancellationToken\)') | Enables or disables the device\. |
