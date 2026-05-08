<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## IUposMediator Interface

Defines a mediator that coordinates state, busy status, and error reporting for a UPOS device\.

```csharp
public interface IUposMediator : System.IDisposable
```

Implements [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')

| Properties | |
| :--- | :--- |
| [CheckHealthText](PosSharp.Abstractions.IUposMediator.CheckHealthText 'PosSharp\.Abstractions\.IUposMediator\.CheckHealthText') | Gets the check health results text\. |
| [CurrentState](PosSharp.Abstractions.IUposMediator.CurrentState 'PosSharp\.Abstractions\.IUposMediator\.CurrentState') | Gets the current value of the logical state\. |
| [DataCount](PosSharp.Abstractions.IUposMediator.DataCount 'PosSharp\.Abstractions\.IUposMediator\.DataCount') | Gets the number of data events currently queued\. |
| [IsBusy](PosSharp.Abstractions.IUposMediator.IsBusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') | Gets a value indicating whether the device is currently busy performing an operation\. |
| [IsBusyValue](PosSharp.Abstractions.IUposMediator.IsBusyValue 'PosSharp\.Abstractions\.IUposMediator\.IsBusyValue') | Gets a value indicating whether the current value of the busy status is true\. |
| [LastError](PosSharp.Abstractions.IUposMediator.LastError 'PosSharp\.Abstractions\.IUposMediator\.LastError') | Gets the last error code encountered by the device\. |
| [LastErrorExtended](PosSharp.Abstractions.IUposMediator.LastErrorExtended 'PosSharp\.Abstractions\.IUposMediator\.LastErrorExtended') | Gets the extended result code of the last completed operation\. |
| [PowerState](PosSharp.Abstractions.IUposMediator.PowerState 'PosSharp\.Abstractions\.IUposMediator\.PowerState') | Gets the current power state of the device\. |
| [State](PosSharp.Abstractions.IUposMediator.State 'PosSharp\.Abstractions\.IUposMediator\.State') | Gets the current logical state of the device\. |

| Methods | |
| :--- | :--- |
| [BeginOperation\(\)](PosSharp.Abstractions.IUposMediator.BeginOperation().md 'PosSharp\.Abstractions\.IUposMediator\.BeginOperation\(\)') | Begins a device operation, setting the [IsBusy](PosSharp.Abstractions.IUposMediator.IsBusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') property to true\.             Returns a disposable that automatically resets the busy state when disposed\. |
| [ReportError\(UposErrorCode, int\)](PosSharp.Abstractions.IUposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).md 'PosSharp\.Abstractions\.IUposMediator\.ReportError\(PosSharp\.Abstractions\.UposErrorCode, int\)') | Reports an error encountered by the device\. |
| [SetBusy\(bool\)](PosSharp.Abstractions.IUposMediator.SetBusy(bool).md 'PosSharp\.Abstractions\.IUposMediator\.SetBusy\(bool\)') | Sets the busy status of the device\. |
| [UpdateCheckHealthText\(string\)](PosSharp.Abstractions.IUposMediator.UpdateCheckHealthText(string).md 'PosSharp\.Abstractions\.IUposMediator\.UpdateCheckHealthText\(string\)') | Updates the health check text\. |
| [UpdateDataCount\(int\)](PosSharp.Abstractions.IUposMediator.UpdateDataCount(int).md 'PosSharp\.Abstractions\.IUposMediator\.UpdateDataCount\(int\)') | Updates the count of queued data events\. |
| [UpdatePowerState\(PowerState\)](PosSharp.Abstractions.IUposMediator.UpdatePowerState(PosSharp.Abstractions.PowerState).md 'PosSharp\.Abstractions\.IUposMediator\.UpdatePowerState\(PosSharp\.Abstractions\.PowerState\)') | Updates the current power state\. |
| [UpdateState\(ControlState\)](PosSharp.Abstractions.IUposMediator.UpdateState(PosSharp.Abstractions.ControlState).md 'PosSharp\.Abstractions\.IUposMediator\.UpdateState\(PosSharp\.Abstractions\.ControlState\)') | Updates the current state of the device\. |
