#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## UposDeviceBase Class

A generic base implementation of [PosSharp\.Abstractions\.IUposDevice](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice 'PosSharp\.Abstractions\.IUposDevice') that manages state transitions
            via a modular mediator and lifecycle manager\.

```csharp
public abstract class UposDeviceBase : PosSharp.Abstractions.IUposDevice, System.IDisposable, PosSharp.Abstractions.IUposEventSink
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposDeviceBase

Implements [PosSharp\.Abstractions\.IUposDevice](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice 'PosSharp\.Abstractions\.IUposDevice'), [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable'), [PosSharp\.Abstractions\.IUposEventSink](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink 'PosSharp\.Abstractions\.IUposEventSink')
### Constructors

<a name='PosSharp.Core.UposDeviceBase.UposDeviceBase()'></a>

## UposDeviceBase\(\) Constructor

Initializes a new instance of the [UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase') class with default mediator and handler\.

```csharp
protected UposDeviceBase();
```

<a name='PosSharp.Core.UposDeviceBase.UposDeviceBase(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler)'></a>

## UposDeviceBase\(IUposMediator, IUposLifecycleHandler\) Constructor

Initializes a new instance of the [UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase') class with provided mediator and handler\.

```csharp
protected UposDeviceBase(PosSharp.Abstractions.IUposMediator mediator, PosSharp.Core.Lifecycle.IUposLifecycleHandler handler);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.UposDeviceBase(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler).mediator'></a>

`mediator` [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

The state mediator\.

<a name='PosSharp.Core.UposDeviceBase.UposDeviceBase(PosSharp.Abstractions.IUposMediator,PosSharp.Core.Lifecycle.IUposLifecycleHandler).handler'></a>

`handler` [IUposLifecycleHandler](PosSharp.Core.Lifecycle.IUposLifecycleHandler.md 'PosSharp\.Core\.Lifecycle\.IUposLifecycleHandler')

The lifecycle validation handler\.
### Properties

<a name='PosSharp.Core.UposDeviceBase.AutoDisable'></a>

## UposDeviceBase\.AutoDisable Property

Gets or sets a value indicating whether the device is automatically disabled after a data event is fired\.

```csharp
public bool AutoDisable { get; set; }
```

Implements [AutoDisable](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.autodisable 'PosSharp\.Abstractions\.IUposDevice\.AutoDisable')

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.Capabilities'></a>

## UposDeviceBase\.Capabilities Property

Gets the frozen capabilities of the device\.

```csharp
public PosSharp.Abstractions.UposCapabilities Capabilities { get; }
```

Implements [Capabilities](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.capabilities 'PosSharp\.Abstractions\.IUposDevice\.Capabilities')

#### Property Value
[PosSharp\.Abstractions\.UposCapabilities](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposcapabilities 'PosSharp\.Abstractions\.UposCapabilities')

<a name='PosSharp.Core.UposDeviceBase.CapPowerReporting'></a>

## UposDeviceBase\.CapPowerReporting Property

Gets the power reporting capabilities of the device\.

```csharp
public virtual PosSharp.Abstractions.PowerReporting CapPowerReporting { get; }
```

Implements [CapPowerReporting](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.cappowerreporting 'PosSharp\.Abstractions\.IUposDevice\.CapPowerReporting')

#### Property Value
[PosSharp\.Abstractions\.PowerReporting](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.powerreporting 'PosSharp\.Abstractions\.PowerReporting')

<a name='PosSharp.Core.UposDeviceBase.CheckHealthText'></a>

## UposDeviceBase\.CheckHealthText Property

Gets a text description of the results of the last [PosSharp\.Abstractions\.IUposDevice\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel,System\.Threading\.CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.checkhealthasync#possharp-abstractions-iuposdevice-checkhealthasync(possharp-abstractions-healthchecklevel-system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel,System\.Threading\.CancellationToken\)') call\.

```csharp
public string CheckHealthText { get; }
```

Implements [CheckHealthText](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.checkhealthtext 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthText')

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Core.UposDeviceBase.DataCount'></a>

## UposDeviceBase\.DataCount Property

Gets the number of data events currently queued\.

```csharp
public int DataCount { get; }
```

Implements [DataCount](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.datacount 'PosSharp\.Abstractions\.IUposDevice\.DataCount')

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Core.UposDeviceBase.DataEventEnabled'></a>

## UposDeviceBase\.DataEventEnabled Property

Gets a value indicating whether data event notification is enabled\.

```csharp
public bool DataEventEnabled { get; set; }
```

Implements [DataEventEnabled](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.dataeventenabled 'PosSharp\.Abstractions\.IUposDevice\.DataEventEnabled')

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.DataEventEnabledProperty'></a>

## UposDeviceBase\.DataEventEnabledProperty Property

Gets a value indicating whether data event notification is enabled \(Reactive\)\.

```csharp
public R3.ReadOnlyReactiveProperty<bool> DataEventEnabledProperty { get; }
```

Implements [DataEventEnabledProperty](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.dataeventenabledproperty 'PosSharp\.Abstractions\.IUposDevice\.DataEventEnabledProperty')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposDeviceBase.DataEvents'></a>

## UposDeviceBase\.DataEvents Property

Gets a stream of DataEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposDataEventArgs> DataEvents { get; }
```

Implements [DataEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.dataevents 'PosSharp\.Abstractions\.IUposEventSink\.DataEvents'), [DataEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.dataevents 'PosSharp\.Abstractions\.IUposDevice\.DataEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposDataEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposdataeventargs 'PosSharp\.Abstractions\.UposDataEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Core.UposDeviceBase.DeviceDescription'></a>

## UposDeviceBase\.DeviceDescription Property

Gets a description of the physical device\.

```csharp
public virtual string DeviceDescription { get; }
```

Implements [DeviceDescription](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.devicedescription 'PosSharp\.Abstractions\.IUposDevice\.DeviceDescription')

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Core.UposDeviceBase.DeviceName'></a>

## UposDeviceBase\.DeviceName Property

Gets the name of the physical device\.

```csharp
public virtual string DeviceName { get; }
```

Implements [DeviceName](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.devicename 'PosSharp\.Abstractions\.IUposDevice\.DeviceName')

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Core.UposDeviceBase.DirectIoEvents'></a>

## UposDeviceBase\.DirectIoEvents Property

Gets a stream of DirectIOEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposDirectIoEventArgs> DirectIoEvents { get; }
```

Implements [DirectIoEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.directioevents 'PosSharp\.Abstractions\.IUposEventSink\.DirectIoEvents'), [DirectIoEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.directioevents 'PosSharp\.Abstractions\.IUposDevice\.DirectIoEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposDirectIoEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposdirectioeventargs 'PosSharp\.Abstractions\.UposDirectIoEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Core.UposDeviceBase.ErrorEvents'></a>

## UposDeviceBase\.ErrorEvents Property

Gets a stream of ErrorEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposErrorEventArgs> ErrorEvents { get; }
```

Implements [ErrorEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.errorevents 'PosSharp\.Abstractions\.IUposEventSink\.ErrorEvents'), [ErrorEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.errorevents 'PosSharp\.Abstractions\.IUposDevice\.ErrorEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposErrorEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerroreventargs 'PosSharp\.Abstractions\.UposErrorEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Core.UposDeviceBase.IsBusy'></a>

## UposDeviceBase\.IsBusy Property

Gets a value indicating whether the device is currently processing an operation\.

```csharp
public R3.ReadOnlyReactiveProperty<bool> IsBusy { get; }
```

Implements [IsBusy](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.isbusy 'PosSharp\.Abstractions\.IUposDevice\.IsBusy')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposDeviceBase.IsBusyValue'></a>

## UposDeviceBase\.IsBusyValue Property

Gets a value indicating whether the device is currently processing an operation \(Synchronous\)\.

```csharp
public bool IsBusyValue { get; }
```

Implements [IsBusyValue](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.isbusyvalue 'PosSharp\.Abstractions\.IUposDevice\.IsBusyValue')

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.IsClaimed'></a>

## UposDeviceBase\.IsClaimed Property

Gets a value indicating whether the device is claimed\.

```csharp
public bool IsClaimed { get; }
```

Implements [IsClaimed](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.isclaimed 'PosSharp\.Abstractions\.IUposDevice\.IsClaimed')

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.IsEnabled'></a>

## UposDeviceBase\.IsEnabled Property

Gets a value indicating whether the device is enabled\.

```csharp
public bool IsEnabled { get; }
```

Implements [IsEnabled](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.isenabled 'PosSharp\.Abstractions\.IUposDevice\.IsEnabled')

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.IsFlushing'></a>

## UposDeviceBase\.IsFlushing Property

Gets a value indicating whether buffered data events are currently being flushed\.

```csharp
protected bool IsFlushing { protected get; private set; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.IsOpen'></a>

## UposDeviceBase\.IsOpen Property

Gets a value indicating whether the device is open\.

```csharp
public bool IsOpen { get; }
```

Implements [IsOpen](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.isopen 'PosSharp\.Abstractions\.IUposDevice\.IsOpen')

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.IsStateVerificationEnabled'></a>

## UposDeviceBase\.IsStateVerificationEnabled Property

Gets or sets a value indicating whether state verification is enabled\.

```csharp
public bool IsStateVerificationEnabled { get; set; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Core.UposDeviceBase.LastError'></a>

## UposDeviceBase\.LastError Property

Gets the result code of the last completed operation\.

```csharp
public R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.UposErrorCode> LastError { get; }
```

Implements [LastError](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.lasterror 'PosSharp\.Abstractions\.IUposDevice\.LastError')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposDeviceBase.Lifecycle'></a>

## UposDeviceBase\.Lifecycle Property

Gets the lifecycle manager that validates state transitions\.

```csharp
protected PosSharp.Core.Lifecycle.UposLifecycleManager Lifecycle { protected get; }
```

#### Property Value
[UposLifecycleManager](PosSharp.Core.Lifecycle.UposLifecycleManager.md 'PosSharp\.Core\.Lifecycle\.UposLifecycleManager')

<a name='PosSharp.Core.UposDeviceBase.Mediator'></a>

## UposDeviceBase\.Mediator Property

Gets the mediator that coordinates state and operations\.

```csharp
protected PosSharp.Abstractions.IUposMediator Mediator { protected get; }
```

#### Property Value
[PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')

<a name='PosSharp.Core.UposDeviceBase.OutputCompleteEvents'></a>

## UposDeviceBase\.OutputCompleteEvents Property

Gets a stream of OutputCompleteEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposOutputCompleteEventArgs> OutputCompleteEvents { get; }
```

Implements [OutputCompleteEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.outputcompleteevents 'PosSharp\.Abstractions\.IUposEventSink\.OutputCompleteEvents'), [OutputCompleteEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.outputcompleteevents 'PosSharp\.Abstractions\.IUposDevice\.OutputCompleteEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposOutputCompleteEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposoutputcompleteeventargs 'PosSharp\.Abstractions\.UposOutputCompleteEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Core.UposDeviceBase.PowerNotify'></a>

## UposDeviceBase\.PowerNotify Property

Gets or sets the power notification mode\.

```csharp
public PosSharp.Abstractions.PowerNotify PowerNotify { get; set; }
```

Implements [PowerNotify](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.powernotify 'PosSharp\.Abstractions\.IUposDevice\.PowerNotify')

#### Property Value
[PosSharp\.Abstractions\.PowerNotify](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.powernotify 'PosSharp\.Abstractions\.PowerNotify')

<a name='PosSharp.Core.UposDeviceBase.PowerState'></a>

## UposDeviceBase\.PowerState Property

Gets the current power state of the device\.

```csharp
public PosSharp.Abstractions.PowerState PowerState { get; }
```

Implements [PowerState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.powerstate 'PosSharp\.Abstractions\.IUposDevice\.PowerState')

#### Property Value
[PosSharp\.Abstractions\.PowerState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.powerstate 'PosSharp\.Abstractions\.PowerState')

<a name='PosSharp.Core.UposDeviceBase.ResultCodeExtended'></a>

## UposDeviceBase\.ResultCodeExtended Property

Gets the extended result code of the last completed operation\.

```csharp
public int ResultCodeExtended { get; }
```

Implements [ResultCodeExtended](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.resultcodeextended 'PosSharp\.Abstractions\.IUposDevice\.ResultCodeExtended')

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Core.UposDeviceBase.ServiceObjectDescription'></a>

## UposDeviceBase\.ServiceObjectDescription Property

Gets a description of the Service Object\.

```csharp
public virtual string ServiceObjectDescription { get; }
```

Implements [ServiceObjectDescription](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.serviceobjectdescription 'PosSharp\.Abstractions\.IUposDevice\.ServiceObjectDescription')

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Core.UposDeviceBase.ServiceObjectVersion'></a>

## UposDeviceBase\.ServiceObjectVersion Property

Gets the version of the Service Object\.

```csharp
public virtual string ServiceObjectVersion { get; }
```

Implements [ServiceObjectVersion](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.serviceobjectversion 'PosSharp\.Abstractions\.IUposDevice\.ServiceObjectVersion')

#### Property Value
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='PosSharp.Core.UposDeviceBase.State'></a>

## UposDeviceBase\.State Property

Gets the current logical state of the device\.

```csharp
public R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.ControlState> State { get; }
```

Implements [State](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.state 'PosSharp\.Abstractions\.IUposDevice\.State')

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Core.UposDeviceBase.StatusUpdateEvents'></a>

## UposDeviceBase\.StatusUpdateEvents Property

Gets a stream of StatusUpdateEvents\.

```csharp
public R3.Observable<PosSharp.Abstractions.UposStatusUpdateEventArgs> StatusUpdateEvents { get; }
```

Implements [StatusUpdateEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposeventsink.statusupdateevents 'PosSharp\.Abstractions\.IUposEventSink\.StatusUpdateEvents'), [StatusUpdateEvents](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.statusupdateevents 'PosSharp\.Abstractions\.IUposDevice\.StatusUpdateEvents')

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[PosSharp\.Abstractions\.UposStatusUpdateEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposstatusupdateeventargs 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')
### Methods

<a name='PosSharp.Core.UposDeviceBase.AddDisposable(System.IDisposable)'></a>

## UposDeviceBase\.AddDisposable\(IDisposable\) Method

Adds a disposable to the extension disposable bag\.

```csharp
protected void AddDisposable(System.IDisposable disposable);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.AddDisposable(System.IDisposable).disposable'></a>

`disposable` [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')

The disposable to add\.

<a name='PosSharp.Core.UposDeviceBase.AddDisposables(System.IDisposable[])'></a>

## UposDeviceBase\.AddDisposables\(IDisposable\[\]\) Method

Adds multiple disposables to the extension disposable bag\.

```csharp
protected void AddDisposables(params System.IDisposable[] disposables);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.AddDisposables(System.IDisposable[]).disposables'></a>

`disposables` [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')

The disposables to add\.

<a name='PosSharp.Core.UposDeviceBase.BeginOperation()'></a>

## UposDeviceBase\.BeginOperation\(\) Method

Begins a device operation, setting the [IsBusy](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.IsBusy 'PosSharp\.Core\.UposDeviceBase\.IsBusy') property to true\.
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

<a name='PosSharp.Core.UposDeviceBase.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken)'></a>

## UposDeviceBase\.CheckHealthAsync\(HealthCheckLevel, CancellationToken\) Method

Tests the health of the device\.

```csharp
public System.Threading.Tasks.Task CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel level, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).level'></a>

`level` [PosSharp\.Abstractions\.HealthCheckLevel](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.healthchecklevel 'PosSharp\.Abstractions\.HealthCheckLevel')

The level of health check to perform\.

<a name='PosSharp.Core.UposDeviceBase.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [CheckHealthAsync\(HealthCheckLevel, CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.checkhealthasync#possharp-abstractions-iuposdevice-checkhealthasync(possharp-abstractions-healthchecklevel-system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel,System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.ClaimAsync(int,System.Threading.CancellationToken)'></a>

## UposDeviceBase\.ClaimAsync\(int, CancellationToken\) Method

Claims exclusive access to the device\.

```csharp
public System.Threading.Tasks.Task ClaimAsync(int timeout, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.ClaimAsync(int,System.Threading.CancellationToken).timeout'></a>

`timeout` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Timeout in milliseconds\.

<a name='PosSharp.Core.UposDeviceBase.ClaimAsync(int,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [ClaimAsync\(int, CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.claimasync#possharp-abstractions-iuposdevice-claimasync(system-int32-system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.ClaimAsync\(System\.Int32,System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.ClearInputAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.ClearInputAsync\(CancellationToken\) Method

Clears all pending input data\.

```csharp
public System.Threading.Tasks.Task ClearInputAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.ClearInputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [ClearInputAsync\(CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.clearinputasync#possharp-abstractions-iuposdevice-clearinputasync(system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.ClearInputAsync\(System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.ClearOutputAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.ClearOutputAsync\(CancellationToken\) Method

Clears all pending buffered output data\.

```csharp
public System.Threading.Tasks.Task ClearOutputAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.ClearOutputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [ClearOutputAsync\(CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.clearoutputasync#possharp-abstractions-iuposdevice-clearoutputasync(system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.ClearOutputAsync\(System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.CloseAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.CloseAsync\(CancellationToken\) Method

Closes communication with the device\.

```csharp
public System.Threading.Tasks.Task CloseAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.CloseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [CloseAsync\(CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.closeasync#possharp-abstractions-iuposdevice-closeasync(system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.CloseAsync\(System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.DirectIOAsync(int,int,object,System.Threading.CancellationToken)'></a>

## UposDeviceBase\.DirectIOAsync\(int, int, object, CancellationToken\) Method

Sends a direct command to the device\.

```csharp
public System.Threading.Tasks.Task DirectIOAsync(int command, int data, object obj, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.DirectIOAsync(int,int,object,System.Threading.CancellationToken).command'></a>

`command` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The command to send\.

<a name='PosSharp.Core.UposDeviceBase.DirectIOAsync(int,int,object,System.Threading.CancellationToken).data'></a>

`data` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Input/output data value\.

<a name='PosSharp.Core.UposDeviceBase.DirectIOAsync(int,int,object,System.Threading.CancellationToken).obj'></a>

`obj` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

Input/output object\.

<a name='PosSharp.Core.UposDeviceBase.DirectIOAsync(int,int,object,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [DirectIOAsync\(int, int, object, CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.directioasync#possharp-abstractions-iuposdevice-directioasync(system-int32-system-int32-system-object-system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.DirectIOAsync\(System\.Int32,System\.Int32,System\.Object,System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.Dispose()'></a>

## UposDeviceBase\.Dispose\(\) Method

Performs application\-defined tasks associated with freeing, releasing, or resetting unmanaged resources\.

```csharp
public void Dispose();
```

Implements [Dispose\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable.dispose 'System\.IDisposable\.Dispose')

<a name='PosSharp.Core.UposDeviceBase.Dispose(bool)'></a>

## UposDeviceBase\.Dispose\(bool\) Method

Releases unmanaged and \- optionally \- managed resources\.

```csharp
protected virtual void Dispose(bool disposing);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.Dispose(bool).disposing'></a>

`disposing` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

`true` to release both managed and unmanaged resources; `false` to release only unmanaged resources\.

<a name='PosSharp.Core.UposDeviceBase.FlushDataEvents()'></a>

## UposDeviceBase\.FlushDataEvents\(\) Method

Flushes buffered data events to subscribers\.

```csharp
protected void FlushDataEvents();
```

<a name='PosSharp.Core.UposDeviceBase.InitializeCapabilities(System.Collections.Generic.IDictionary_string,object_)'></a>

## UposDeviceBase\.InitializeCapabilities\(IDictionary\<string,object\>\) Method

Initializes the device capabilities with a frozen collection\.

```csharp
protected void InitializeCapabilities(System.Collections.Generic.IDictionary<string,object> caps);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.InitializeCapabilities(System.Collections.Generic.IDictionary_string,object_).caps'></a>

`caps` [System\.Collections\.Generic\.IDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')

The capabilities to freeze\.

<a name='PosSharp.Core.UposDeviceBase.OnCheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnCheckHealthAsync\(HealthCheckLevel, CancellationToken\) Method

Called by [CheckHealthAsync\(HealthCheckLevel, CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.CheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.CheckHealthAsync\(PosSharp\.Abstractions\.HealthCheckLevel, System\.Threading\.CancellationToken\)') to perform health check logic\.

```csharp
protected abstract System.Threading.Tasks.Task<string> OnCheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel level, System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnCheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).level'></a>

`level` [PosSharp\.Abstractions\.HealthCheckLevel](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.healthchecklevel 'PosSharp\.Abstractions\.HealthCheckLevel')

Level of health check\.

<a name='PosSharp.Core.UposDeviceBase.OnCheckHealthAsync(PosSharp.Abstractions.HealthCheckLevel,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')  
Checking result text\.

<a name='PosSharp.Core.UposDeviceBase.OnClaimAsync(int,System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnClaimAsync\(int, CancellationToken\) Method

Called by [ClaimAsync\(int, CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.ClaimAsync(int,System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.ClaimAsync\(int, System\.Threading\.CancellationToken\)') to perform device\-specific claim logic\.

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

<a name='PosSharp.Core.UposDeviceBase.OnClearInputAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnClearInputAsync\(CancellationToken\) Method

Called by [ClearInputAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.ClearInputAsync(System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.ClearInputAsync\(System\.Threading\.CancellationToken\)') to clear input buffers\.

```csharp
protected abstract System.Threading.Tasks.Task OnClearInputAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnClearInputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OnClearOutputAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnClearOutputAsync\(CancellationToken\) Method

Called by [ClearOutputAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.ClearOutputAsync(System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.ClearOutputAsync\(System\.Threading\.CancellationToken\)') to clear output buffers\.

```csharp
protected abstract System.Threading.Tasks.Task OnClearOutputAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnClearOutputAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OnCloseAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnCloseAsync\(CancellationToken\) Method

Called by [CloseAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.CloseAsync(System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.CloseAsync\(System\.Threading\.CancellationToken\)') to perform device\-specific close logic\.

```csharp
protected abstract System.Threading.Tasks.Task OnCloseAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnCloseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OnDirectIOAsync(int,int,object,System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnDirectIOAsync\(int, int, object, CancellationToken\) Method

Called by [DirectIOAsync\(int, int, object, CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.DirectIOAsync(int,int,object,System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.DirectIOAsync\(int, int, object, System\.Threading\.CancellationToken\)') to perform device\-specific command logic\.

```csharp
protected abstract System.Threading.Tasks.Task OnDirectIOAsync(int command, int data, object obj, System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnDirectIOAsync(int,int,object,System.Threading.CancellationToken).command'></a>

`command` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Command ID\.

<a name='PosSharp.Core.UposDeviceBase.OnDirectIOAsync(int,int,object,System.Threading.CancellationToken).data'></a>

`data` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Input/output data\.

<a name='PosSharp.Core.UposDeviceBase.OnDirectIOAsync(int,int,object,System.Threading.CancellationToken).obj'></a>

`obj` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

Input/output object\.

<a name='PosSharp.Core.UposDeviceBase.OnDirectIOAsync(int,int,object,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OnDisableAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnDisableAsync\(CancellationToken\) Method

Called by [SetEnabledAsync\(bool, CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.SetEnabledAsync(bool,System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.SetEnabledAsync\(bool, System\.Threading\.CancellationToken\)') when disabling the device\.

```csharp
protected abstract System.Threading.Tasks.Task OnDisableAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnDisableAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OnEnableAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnEnableAsync\(CancellationToken\) Method

Called by [SetEnabledAsync\(bool, CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.SetEnabledAsync(bool,System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.SetEnabledAsync\(bool, System\.Threading\.CancellationToken\)') when enabling the device\.

```csharp
protected abstract System.Threading.Tasks.Task OnEnableAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnEnableAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OnOpenAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnOpenAsync\(CancellationToken\) Method

Called by [OpenAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.OpenAsync(System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.OpenAsync\(System\.Threading\.CancellationToken\)') to perform device\-specific open logic\.

```csharp
protected abstract System.Threading.Tasks.Task OnOpenAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnOpenAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OnReleaseAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OnReleaseAsync\(CancellationToken\) Method

Called by [ReleaseAsync\(CancellationToken\)](PosSharp.Core.UposDeviceBase.md#PosSharp.Core.UposDeviceBase.ReleaseAsync(System.Threading.CancellationToken) 'PosSharp\.Core\.UposDeviceBase\.ReleaseAsync\(System\.Threading\.CancellationToken\)') to perform device\-specific release logic\.

```csharp
protected abstract System.Threading.Tasks.Task OnReleaseAsync(System.Threading.CancellationToken ct);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OnReleaseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancellation token\.

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.OpenAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.OpenAsync\(CancellationToken\) Method

Attempts to open the device for communication\.

```csharp
public System.Threading.Tasks.Task OpenAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.OpenAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [OpenAsync\(CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.openasync#possharp-abstractions-iuposdevice-openasync(system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.OpenAsync\(System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.PublishDataEvent(PosSharp.Abstractions.UposDataEventArgs)'></a>

## UposDeviceBase\.PublishDataEvent\(UposDataEventArgs\) Method

Publishes a DataEvent to subscribers or buffers it if notification is disabled\.

```csharp
protected void PublishDataEvent(PosSharp.Abstractions.UposDataEventArgs args);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.PublishDataEvent(PosSharp.Abstractions.UposDataEventArgs).args'></a>

`args` [PosSharp\.Abstractions\.UposDataEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposdataeventargs 'PosSharp\.Abstractions\.UposDataEventArgs')

The event arguments\.

<a name='PosSharp.Core.UposDeviceBase.PublishDirectIoEvent(PosSharp.Abstractions.UposDirectIoEventArgs)'></a>

## UposDeviceBase\.PublishDirectIoEvent\(UposDirectIoEventArgs\) Method

Publishes a DirectIOEvent to subscribers\.

```csharp
protected void PublishDirectIoEvent(PosSharp.Abstractions.UposDirectIoEventArgs args);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.PublishDirectIoEvent(PosSharp.Abstractions.UposDirectIoEventArgs).args'></a>

`args` [PosSharp\.Abstractions\.UposDirectIoEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposdirectioeventargs 'PosSharp\.Abstractions\.UposDirectIoEventArgs')

The event arguments\.

<a name='PosSharp.Core.UposDeviceBase.PublishErrorEvent(PosSharp.Abstractions.UposErrorEventArgs)'></a>

## UposDeviceBase\.PublishErrorEvent\(UposErrorEventArgs\) Method

Publishes an ErrorEvent to subscribers\.

```csharp
protected void PublishErrorEvent(PosSharp.Abstractions.UposErrorEventArgs args);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.PublishErrorEvent(PosSharp.Abstractions.UposErrorEventArgs).args'></a>

`args` [PosSharp\.Abstractions\.UposErrorEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerroreventargs 'PosSharp\.Abstractions\.UposErrorEventArgs')

The event arguments\.

<a name='PosSharp.Core.UposDeviceBase.PublishOutputCompleteEvent(PosSharp.Abstractions.UposOutputCompleteEventArgs)'></a>

## UposDeviceBase\.PublishOutputCompleteEvent\(UposOutputCompleteEventArgs\) Method

Publishes an OutputCompleteEvent to subscribers\.

```csharp
protected void PublishOutputCompleteEvent(PosSharp.Abstractions.UposOutputCompleteEventArgs args);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.PublishOutputCompleteEvent(PosSharp.Abstractions.UposOutputCompleteEventArgs).args'></a>

`args` [PosSharp\.Abstractions\.UposOutputCompleteEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposoutputcompleteeventargs 'PosSharp\.Abstractions\.UposOutputCompleteEventArgs')

The event arguments\.

<a name='PosSharp.Core.UposDeviceBase.PublishStatusUpdateEvent(PosSharp.Abstractions.UposStatusUpdateEventArgs)'></a>

## UposDeviceBase\.PublishStatusUpdateEvent\(UposStatusUpdateEventArgs\) Method

Publishes a StatusUpdateEvent to subscribers\.

```csharp
protected void PublishStatusUpdateEvent(PosSharp.Abstractions.UposStatusUpdateEventArgs args);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.PublishStatusUpdateEvent(PosSharp.Abstractions.UposStatusUpdateEventArgs).args'></a>

`args` [PosSharp\.Abstractions\.UposStatusUpdateEventArgs](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposstatusupdateeventargs 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs')

The event arguments\.

<a name='PosSharp.Core.UposDeviceBase.ReleaseAsync(System.Threading.CancellationToken)'></a>

## UposDeviceBase\.ReleaseAsync\(CancellationToken\) Method

Releases exclusive access to the device\.

```csharp
public System.Threading.Tasks.Task ReleaseAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.ReleaseAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [ReleaseAsync\(CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.releaseasync#possharp-abstractions-iuposdevice-releaseasync(system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.ReleaseAsync\(System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.SetEnabledAsync(bool,System.Threading.CancellationToken)'></a>

## UposDeviceBase\.SetEnabledAsync\(bool, CancellationToken\) Method

Enables or disables the device\.

```csharp
public System.Threading.Tasks.Task SetEnabledAsync(bool enabled, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.SetEnabledAsync(bool,System.Threading.CancellationToken).enabled'></a>

`enabled` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') to enable; [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') to disable\.

<a name='PosSharp.Core.UposDeviceBase.SetEnabledAsync(bool,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

A token to cancel the operation\.

Implements [SetEnabledAsync\(bool, CancellationToken\)](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice.setenabledasync#possharp-abstractions-iuposdevice-setenabledasync(system-boolean-system-threading-cancellationtoken) 'PosSharp\.Abstractions\.IUposDevice\.SetEnabledAsync\(System\.Boolean,System\.Threading\.CancellationToken\)')

#### Returns
[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')  
A task representing the asynchronous operation\.

<a name='PosSharp.Core.UposDeviceBase.ThrowIfDisposed()'></a>

## UposDeviceBase\.ThrowIfDisposed\(\) Method

Throws an [System\.ObjectDisposedException](https://learn.microsoft.com/en-us/dotnet/api/system.objectdisposedexception 'System\.ObjectDisposedException') if the device is disposed\.

```csharp
protected void ThrowIfDisposed();
```

<a name='PosSharp.Core.UposDeviceBase.TryBeginFlushing()'></a>

## UposDeviceBase\.TryBeginFlushing\(\) Method

Tries to acquire the flushing lock atomically\.

```csharp
protected bool TryBeginFlushing();
```

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
True if the lock was acquired; otherwise, false\.

<a name='PosSharp.Core.UposDeviceBase.UpdatePowerState(PosSharp.Abstractions.PowerState)'></a>

## UposDeviceBase\.UpdatePowerState\(PowerState\) Method

Updates the current power state and fires an event if notification is enabled\.

```csharp
protected void UpdatePowerState(PosSharp.Abstractions.PowerState newState);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.UpdatePowerState(PosSharp.Abstractions.PowerState).newState'></a>

`newState` [PosSharp\.Abstractions\.PowerState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.powerstate 'PosSharp\.Abstractions\.PowerState')

The new power state\.

<a name='PosSharp.Core.UposDeviceBase.VerifyState(PosSharp.Abstractions.ControlState[])'></a>

## UposDeviceBase\.VerifyState\(ControlState\[\]\) Method

Verifies that the device is in one of the allowed states\.

```csharp
protected void VerifyState(params PosSharp.Abstractions.ControlState[] allowedStates);
```
#### Parameters

<a name='PosSharp.Core.UposDeviceBase.VerifyState(PosSharp.Abstractions.ControlState[]).allowedStates'></a>

`allowedStates` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')

The allowed states\.

#### Exceptions

[UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException')  
Thrown when verification fails\.