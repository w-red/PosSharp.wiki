#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## IUposMediator Interface

Defines a mediator that coordinates state, busy status, and error reporting for a UPOS device\.

```csharp
public interface IUposMediator : System.IDisposable
```

Implements [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')
### Properties

<a name='PosSharp.Abstractions.IUposMediator.CheckHealthText'></a>

## IUposMediator\.CheckHealthText Property

Gets the check health results text\.

```csharp
R3.ReadOnlyReactiveProperty<string> CheckHealthText { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposMediator.CurrentState'></a>

## IUposMediator\.CurrentState Property

Gets the current value of the logical state\.

```csharp
PosSharp.Abstractions.ControlState CurrentState { get; }
```

#### Property Value
[ControlState](PosSharp.Abstractions.ControlState.md 'PosSharp\.Abstractions\.ControlState')

<a name='PosSharp.Abstractions.IUposMediator.DataCount'></a>

## IUposMediator\.DataCount Property

Gets the number of data events currently queued\.

```csharp
R3.ReadOnlyReactiveProperty<int> DataCount { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposMediator.IsBusy'></a>

## IUposMediator\.IsBusy Property

Gets a value indicating whether the device is currently busy performing an operation\.

```csharp
R3.ReadOnlyReactiveProperty<bool> IsBusy { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposMediator.IsBusyValue'></a>

## IUposMediator\.IsBusyValue Property

Gets a value indicating whether the current value of the busy status is true\.

```csharp
bool IsBusyValue { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.IUposMediator.LastError'></a>

## IUposMediator\.LastError Property

Gets the last error code encountered by the device\.

```csharp
R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.UposErrorCode> LastError { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposMediator.LastErrorExtended'></a>

## IUposMediator\.LastErrorExtended Property

Gets the extended result code of the last completed operation\.

```csharp
R3.ReadOnlyReactiveProperty<int> LastErrorExtended { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposMediator.PowerState'></a>

## IUposMediator\.PowerState Property

Gets the current power state of the device\.

```csharp
R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.PowerState> PowerState { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[PowerState](PosSharp.Abstractions.PowerState.md 'PosSharp\.Abstractions\.PowerState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')

<a name='PosSharp.Abstractions.IUposMediator.State'></a>

## IUposMediator\.State Property

Gets the current logical state of the device\.

```csharp
R3.ReadOnlyReactiveProperty<PosSharp.Abstractions.ControlState> State { get; }
```

#### Property Value
[R3\.ReadOnlyReactiveProperty&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')[ControlState](PosSharp.Abstractions.ControlState.md 'PosSharp\.Abstractions\.ControlState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.readonlyreactiveproperty-1 'R3\.ReadOnlyReactiveProperty\`1')
### Methods

<a name='PosSharp.Abstractions.IUposMediator.BeginOperation()'></a>

## IUposMediator\.BeginOperation\(\) Method

Begins a device operation, setting the [IsBusy](PosSharp.Abstractions.IUposMediator.md#PosSharp.Abstractions.IUposMediator.IsBusy 'PosSharp\.Abstractions\.IUposMediator\.IsBusy') property to true\.
            Returns a disposable that automatically resets the busy state when disposed\.

```csharp
System.IDisposable BeginOperation();
```

#### Returns
[System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')  
A disposable to end the operation\.

<a name='PosSharp.Abstractions.IUposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int)'></a>

## IUposMediator\.ReportError\(UposErrorCode, int\) Method

Reports an error encountered by the device\.

```csharp
void ReportError(PosSharp.Abstractions.UposErrorCode errorCode, int extendedCode=0);
```
#### Parameters

<a name='PosSharp.Abstractions.IUposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).errorCode'></a>

`errorCode` [UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')

The error code\.

<a name='PosSharp.Abstractions.IUposMediator.ReportError(PosSharp.Abstractions.UposErrorCode,int).extendedCode'></a>

`extendedCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The optional extended error code\.

<a name='PosSharp.Abstractions.IUposMediator.SetBusy(bool)'></a>

## IUposMediator\.SetBusy\(bool\) Method

Sets the busy status of the device\.

```csharp
void SetBusy(bool isBusy);
```
#### Parameters

<a name='PosSharp.Abstractions.IUposMediator.SetBusy(bool).isBusy'></a>

`isBusy` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

True if busy; otherwise, false\.

<a name='PosSharp.Abstractions.IUposMediator.UpdateCheckHealthText(string)'></a>

## IUposMediator\.UpdateCheckHealthText\(string\) Method

Updates the health check text\.

```csharp
void UpdateCheckHealthText(string text);
```
#### Parameters

<a name='PosSharp.Abstractions.IUposMediator.UpdateCheckHealthText(string).text'></a>

`text` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The result text\.

<a name='PosSharp.Abstractions.IUposMediator.UpdateDataCount(int)'></a>

## IUposMediator\.UpdateDataCount\(int\) Method

Updates the count of queued data events\.

```csharp
void UpdateDataCount(int count);
```
#### Parameters

<a name='PosSharp.Abstractions.IUposMediator.UpdateDataCount(int).count'></a>

`count` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The new count\.

<a name='PosSharp.Abstractions.IUposMediator.UpdatePowerState(PosSharp.Abstractions.PowerState)'></a>

## IUposMediator\.UpdatePowerState\(PowerState\) Method

Updates the current power state\.

```csharp
void UpdatePowerState(PosSharp.Abstractions.PowerState powerState);
```
#### Parameters

<a name='PosSharp.Abstractions.IUposMediator.UpdatePowerState(PosSharp.Abstractions.PowerState).powerState'></a>

`powerState` [PowerState](PosSharp.Abstractions.PowerState.md 'PosSharp\.Abstractions\.PowerState')

The new power state\.

<a name='PosSharp.Abstractions.IUposMediator.UpdateState(PosSharp.Abstractions.ControlState)'></a>

## IUposMediator\.UpdateState\(ControlState\) Method

Updates the current state of the device\.

```csharp
void UpdateState(PosSharp.Abstractions.ControlState state);
```
#### Parameters

<a name='PosSharp.Abstractions.IUposMediator.UpdateState(PosSharp.Abstractions.ControlState).state'></a>

`state` [ControlState](PosSharp.Abstractions.ControlState.md 'PosSharp\.Abstractions\.ControlState')

The new state\.