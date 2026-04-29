#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## UposMediator Class

A reactive implementation of the UPOS mediator\.

### Remarks
The `UposMediator` utilizes [AtomicState\<TState\>](PosSharp.Core.AtomicState_Generic.md) for its internal state management\. This ensures that state transitions \(e.g\., changing the device state or busy status\) are performed atomically and thread\-safely without the need for manual locking\.

```csharp
public class UposMediator : PosSharp.Abstractions.IUposMediator, System.IDisposable
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposMediator

Implements [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator'), [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')
### Constructors

<a name='PosSharp.Core.UposMediator.UposMediator()'></a>

## UposMediator\(\) Constructor

Initializes a new instance of the [UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator') class\.

```csharp
public UposMediator();
```
### Properties

<a name='PosSharp.Core.UposMediator.CheckHealthText'></a>

## UposMediator\.CheckHealthText Property

Gets the check health results text\.

```csharp
public virtual R3.ReadOnlyReactiveProperty<string> CheckHealthText { get; }
```

Implements [CheckHealthText](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.checkhealthtext 'PosSharp\.Abstractions\.IUposMediator\.CheckHealthText')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposMediator.CurrentState'></a>

## UposMediator\.CurrentState Property

Gets the current value of the logical state\.

```csharp
public virtual PosSharp.Abstractions.ControlState CurrentState { get; }
```

Implements [CurrentState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.currentstate 'PosSharp\.Abstractions\.IUposMediator\.CurrentState')

#### Property Value
[PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

<a name='PosSharp.Core.UposMediator.CurrentStateInternal'></a>

## UposMediator\.CurrentStateInternal Property

Gets the current logical state of the device\.

```csharp
protected PosSharp.Abstractions.ControlState CurrentStateInternal { protected get; protected set; }
```

#### Property Value
[PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

<a name='PosSharp.Core.UposMediator.DataCount'></a>

## UposMediator\.DataCount Property

Gets the number of data events currently queued\.

```csharp
public virtual R3.ReadOnlyReactiveProperty<int> DataCount { get; }
```

Implements [DataCount](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.datacount 'PosSharp\.Abstractions\.IUposMediator\.DataCount')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposMediator.DataCountInternal'></a>

## UposMediator\.DataCountInternal Property

Gets the current count of queued data events\.

```csharp
protected int DataCountInternal { protected get; protected set; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Core.UposMediator.IsBusy'></a>

## UposMediator\.IsBusy Property

Gets a value indicating whether the device is currently busy performing an operation\.

```csharp
public virtual R3.ReadOnlyReactiveProperty<bool> IsBusy { get; }
```

Implements [IsBusy](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.isbusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposMediator.IsBusyValue'></a>

## UposMediator\.IsBusyValue Property

Gets a value indicating whether the current value of the busy status is true\.

```csharp
public virtual bool IsBusyValue { get; private set; }
```

Implements [IsBusyValue](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.isbusyvalue 'PosSharp\.Abstractions\.IUposMediator\.IsBusyValue')

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposMediator.LastError'></a>

## UposMediator\.LastError Property

Gets the last error code encountered by the device\.

```csharp
public virtual R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.UposErrorCode> LastError { get; }
```

Implements [LastError](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.lasterror 'PosSharp\.Abstractions\.IUposMediator\.LastError')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposMediator.LastErrorExtended'></a>

## UposMediator\.LastErrorExtended Property

Gets the extended result code of the last completed operation\.

```csharp
public virtual R3.ReadOnlyReactiveProperty<int> LastErrorExtended { get; }
```

Implements [LastErrorExtended](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.lasterrorextended 'PosSharp\.Abstractions\.IUposMediator\.LastErrorExtended')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposMediator.LastErrorExtendedInternal'></a>

## UposMediator\.LastErrorExtendedInternal Property

Gets the extended result code of the last completed operation\.

```csharp
protected int LastErrorExtendedInternal { protected get; protected set; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Core.UposMediator.LastErrorInternal'></a>

## UposMediator\.LastErrorInternal Property

Gets the last error code encountered by the device\.

```csharp
protected PosSharp.Abstractions.UposErrorCode LastErrorInternal { protected get; protected set; }
```

#### Property Value
[PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')

<a name='PosSharp.Core.UposMediator.PowerState'></a>

## UposMediator\.PowerState Property

Gets the current power state of the device\.

```csharp
public virtual R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.PowerState> PowerState { get; }
```

Implements [PowerState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.powerstate 'PosSharp\.Abstractions\.IUposMediator\.PowerState')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[PosSharp\.Abstractions\.PowerState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.powerstate 'PosSharp\.Abstractions\.PowerState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposMediator.State'></a>

## UposMediator\.State Property

Gets the current logical state of the device\.

```csharp
public virtual R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.ControlState> State { get; }
```

Implements [State](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.state 'PosSharp\.Abstractions\.IUposMediator\.State')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')
### Methods

<a name='PosSharp.Core.UposMediator.BeginOperation()'></a>

## UposMediator\.BeginOperation\(\) Method

Begins a device operation, setting the [PosSharp\.Abstractions\.IUposMediator\.IsBusy](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.isbusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') property to true\.
            Returns a disposable that automatically resets the busy state when disposed\.

```csharp
public virtual System.IDisposable BeginOperation();
```

Implements [BeginOperation\(\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.beginoperation 'PosSharp\.Abstractions\.IUposMediator\.BeginOperation')

#### Returns
[System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')  
A disposable to end the operation\.

<a name='PosSharp.Core.UposMediator.Dispose()'></a>

## UposMediator\.Dispose\(\) Method

アンマネージ リソースの解放またはリセットに関連付けられているアプリケーション定義のタスクを実行します。

```csharp
public void Dispose();
```

Implements [Dispose\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable.dispose 'System\.IDisposable\.Dispose')

<a name='PosSharp.Core.UposMediator.Dispose(bool)'></a>

## UposMediator\.Dispose\(bool\) Method

Releases the unmanaged resources used by the [UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator') and optionally releases the managed resources\.

```csharp
protected virtual void Dispose(bool disposing);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.Dispose(bool).disposing'></a>

`disposing` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

true to release both managed and unmanaged resources; false to release only unmanaged resources\.

<a name='PosSharp.Core.UposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int)'></a>

## UposMediator\.ReportError\(UposErrorCode, int\) Method

Reports an error encountered by the device\.

```csharp
public virtual void ReportError(PosSharp.Abstractions.UposErrorCode errorCode, int extendedCode=0);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).errorCode'></a>

`errorCode` [PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')

The error code\.

<a name='PosSharp.Core.UposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).extendedCode'></a>

`extendedCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The optional extended error code\.

Implements [ReportError\(UposErrorCode, int\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.reporterror#possharp-abstractions-iuposmediator-reporterror(possharp-abstractions-uposerrorcode-system-int32) 'PosSharp\.Abstractions\.IUposMediator\.ReportError\(PosSharp\.Abstractions\.UposErrorCode,System\.Int32\)')

<a name='PosSharp.Core.UposMediator.SetBusy(bool)'></a>

## UposMediator\.SetBusy\(bool\) Method

Sets the busy status of the device\.

```csharp
public virtual void SetBusy(bool isBusy);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.SetBusy(bool).isBusy'></a>

`isBusy` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

True if busy; otherwise, false\.

Implements [SetBusy\(bool\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.setbusy#possharp-abstractions-iuposmediator-setbusy(system-boolean) 'PosSharp\.Abstractions\.IUposMediator\.SetBusy\(System\.Boolean\)')

<a name='PosSharp.Core.UposMediator.TryAcquireBusyLock()'></a>

## UposMediator\.TryAcquireBusyLock\(\) Method

Tries to acquire the busy lock atomically\.

```csharp
protected bool TryAcquireBusyLock();
```

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
True if the lock was acquired; otherwise, false\.

<a name='PosSharp.Core.UposMediator.UpdateCheckHealthText(string)'></a>

## UposMediator\.UpdateCheckHealthText\(string\) Method

Updates the health check text\.

```csharp
public virtual void UpdateCheckHealthText(string text);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.UpdateCheckHealthText(string).text'></a>

`text` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The result text\.

Implements [UpdateCheckHealthText\(string\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.updatecheckhealthtext#possharp-abstractions-iuposmediator-updatecheckhealthtext(system-string) 'PosSharp\.Abstractions\.IUposMediator\.UpdateCheckHealthText\(System\.String\)')

<a name='PosSharp.Core.UposMediator.UpdateDataCount(int)'></a>

## UposMediator\.UpdateDataCount\(int\) Method

Updates the count of queued data events\.

```csharp
public virtual void UpdateDataCount(int count);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.UpdateDataCount(int).count'></a>

`count` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The new count\.

Implements [UpdateDataCount\(int\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.updatedatacount#possharp-abstractions-iuposmediator-updatedatacount(system-int32) 'PosSharp\.Abstractions\.IUposMediator\.UpdateDataCount\(System\.Int32\)')

<a name='PosSharp.Core.UposMediator.UpdatePowerState(PosSharp.Abstractions.PowerState)'></a>

## UposMediator\.UpdatePowerState\(PowerState\) Method

Updates the current power state\.

```csharp
public virtual void UpdatePowerState(PosSharp.Abstractions.PowerState powerState);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.UpdatePowerState(PosSharp.Abstractions.PowerState).powerState'></a>

`powerState` [PosSharp\.Abstractions\.PowerState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.powerstate 'PosSharp\.Abstractions\.PowerState')

The new power state\.

Implements [UpdatePowerState\(PowerState\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.updatepowerstate#possharp-abstractions-iuposmediator-updatepowerstate(possharp-abstractions-powerstate) 'PosSharp\.Abstractions\.IUposMediator\.UpdatePowerState\(PosSharp\.Abstractions\.PowerState\)')

<a name='PosSharp.Core.UposMediator.UpdateState(PosSharp.Abstractions.ControlState)'></a>

## UposMediator\.UpdateState\(ControlState\) Method

Updates the current state of the device\.

```csharp
public virtual void UpdateState(PosSharp.Abstractions.ControlState state);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.UpdateState(PosSharp.Abstractions.ControlState).state'></a>

`state` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

The new state\.

Implements [UpdateState\(ControlState\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator.updatestate#possharp-abstractions-iuposmediator-updatestate(possharp-abstractions-controlstate) 'PosSharp\.Abstractions\.IUposMediator\.UpdateState\(PosSharp\.Abstractions\.ControlState\)')