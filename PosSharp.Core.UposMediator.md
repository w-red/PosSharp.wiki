#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## UposMediator Class

A reactive implementation of the UPOS mediator\.

```csharp
public class UposMediator : PosSharp.Abstractions.IUposMediator, System.IDisposable
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposMediator

Implements [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator'), [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')

| Constructors | |
| :--- | :--- |
| [UposMediator\(\)](PosSharp.Core.UposMediator.UposMediator().md 'PosSharp\.Core\.UposMediator\.UposMediator\(\)') | Initializes a new instance of the [UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator') class\. |

| Properties | |
| :--- | :--- |
| [CheckHealthText](PosSharp.Core.UposMediator.CheckHealthText.md 'PosSharp\.Core\.UposMediator\.CheckHealthText') | Gets the check health results text\. |
| [CurrentState](PosSharp.Core.UposMediator.CurrentState.md 'PosSharp\.Core\.UposMediator\.CurrentState') | Gets the current value of the logical state\. |
| [CurrentStateInternal](PosSharp.Core.UposMediator.CurrentStateInternal.md 'PosSharp\.Core\.UposMediator\.CurrentStateInternal') | Gets the current logical state of the device\. |
| [DataCount](PosSharp.Core.UposMediator.DataCount.md 'PosSharp\.Core\.UposMediator\.DataCount') | Gets the number of data events currently queued\. |
| [DataCountInternal](PosSharp.Core.UposMediator.DataCountInternal.md 'PosSharp\.Core\.UposMediator\.DataCountInternal') | Gets the current count of queued data events\. |
| [IsBusy](PosSharp.Core.UposMediator.IsBusy.md 'PosSharp\.Core\.UposMediator\.IsBusy') | Gets a value indicating whether the device is currently busy performing an operation\. |
| [IsBusyValue](PosSharp.Core.UposMediator.IsBusyValue.md 'PosSharp\.Core\.UposMediator\.IsBusyValue') | Gets a value indicating whether the current value of the busy status is true\. |
| [LastError](PosSharp.Core.UposMediator.LastError.md 'PosSharp\.Core\.UposMediator\.LastError') | Gets the last error code encountered by the device\. |
| [LastErrorExtended](PosSharp.Core.UposMediator.LastErrorExtended.md 'PosSharp\.Core\.UposMediator\.LastErrorExtended') | Gets the extended result code of the last completed operation\. |
| [LastErrorExtendedInternal](PosSharp.Core.UposMediator.LastErrorExtendedInternal.md 'PosSharp\.Core\.UposMediator\.LastErrorExtendedInternal') | Gets the extended result code of the last completed operation\. |
| [LastErrorInternal](PosSharp.Core.UposMediator.LastErrorInternal.md 'PosSharp\.Core\.UposMediator\.LastErrorInternal') | Gets the last error code encountered by the device\. |
| [PowerState](PosSharp.Core.UposMediator.PowerState.md 'PosSharp\.Core\.UposMediator\.PowerState') | Gets the current power state of the device\. |
| [State](PosSharp.Core.UposMediator.State.md 'PosSharp\.Core\.UposMediator\.State') | Gets the current logical state of the device\. |

| Methods | |
| :--- | :--- |
| [BeginOperation\(\)](PosSharp.Core.UposMediator.BeginOperation().md 'PosSharp\.Core\.UposMediator\.BeginOperation\(\)') | Begins a device operation, setting the [PosSharp\.Abstractions\.IUposMediator\.IsBusy](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.isbusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') property to true\.             Returns a disposable that automatically resets the busy state when disposed\. |
| [Dispose\(\)](PosSharp.Core.UposMediator.Dispose.md#PosSharp.Core.UposMediator.Dispose() 'PosSharp\.Core\.UposMediator\.Dispose\(\)') | アンマネージ リソースの解放またはリセットに関連付けられているアプリケーション定義のタスクを実行します。 |
| [Dispose\(bool\)](PosSharp.Core.UposMediator.Dispose.md#PosSharp.Core.UposMediator.Dispose(bool) 'PosSharp\.Core\.UposMediator\.Dispose\(bool\)') | Releases the unmanaged resources used by the [UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator') and optionally releases the managed resources\. |
| [ReportError\(UposErrorCode, int\)](PosSharp.Core.UposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).md 'PosSharp\.Core\.UposMediator\.ReportError\(PosSharp\.Abstractions\.UposErrorCode, int\)') | Reports an error encountered by the device\. |
| [SetBusy\(bool\)](PosSharp.Core.UposMediator.SetBusy(bool).md 'PosSharp\.Core\.UposMediator\.SetBusy\(bool\)') | Sets the busy status of the device\. |
| [TryAcquireBusyLock\(\)](PosSharp.Core.UposMediator.TryAcquireBusyLock().md 'PosSharp\.Core\.UposMediator\.TryAcquireBusyLock\(\)') | Tries to acquire the busy lock atomically\. |
| [UpdateCheckHealthText\(string\)](PosSharp.Core.UposMediator.UpdateCheckHealthText(string).md 'PosSharp\.Core\.UposMediator\.UpdateCheckHealthText\(string\)') | Updates the health check text\. |
| [UpdateDataCount\(int\)](PosSharp.Core.UposMediator.UpdateDataCount(int).md 'PosSharp\.Core\.UposMediator\.UpdateDataCount\(int\)') | Updates the count of queued data events\. |
| [UpdatePowerState\(PowerState\)](PosSharp.Core.UposMediator.UpdatePowerState(PosSharp.Abstractions.PowerState).md 'PosSharp\.Core\.UposMediator\.UpdatePowerState\(PosSharp\.Abstractions\.PowerState\)') | Updates the current power state\. |
| [UpdateState\(ControlState\)](PosSharp.Core.UposMediator.UpdateState(PosSharp.Abstractions.ControlState).md 'PosSharp\.Core\.UposMediator\.UpdateState\(PosSharp\.Abstractions\.ControlState\)') | Updates the current state of the device\. |
