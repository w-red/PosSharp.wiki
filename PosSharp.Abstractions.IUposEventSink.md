#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## IUposEventSink Interface

Defines an interface for a component that produces UPOS events\.

```csharp
public interface IUposEventSink
```
### Properties

<a name='PosSharp.Abstractions.IUposEventSink.DataEvents'></a>

## IUposEventSink\.DataEvents Property

Gets a stream of DataEvents\.

```csharp
R3.Observable<PosSharp.Abstractions.UposDataEventArgs> DataEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposDataEventArgs](PosSharp.Abstractions.UposDataEventArgs.md 'PosSharp\.Abstractions\.UposDataEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposEventSink.DirectIoEvents'></a>

## IUposEventSink\.DirectIoEvents Property

Gets a stream of DirectIOEvents\.

```csharp
R3.Observable<PosSharp.Abstractions.UposDirectIoEventArgs> DirectIoEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposDirectIoEventArgs](PosSharp.Abstractions.UposDirectIoEventArgs.md 'PosSharp\.Abstractions\.UposDirectIoEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposEventSink.ErrorEvents'></a>

## IUposEventSink\.ErrorEvents Property

Gets a stream of ErrorEvents\.

```csharp
R3.Observable<PosSharp.Abstractions.UposErrorEventArgs> ErrorEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposErrorEventArgs](PosSharp.Abstractions.UposErrorEventArgs.md 'PosSharp\.Abstractions\.UposErrorEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposEventSink.OutputCompleteEvents'></a>

## IUposEventSink\.OutputCompleteEvents Property

Gets a stream of OutputCompleteEvents\.

```csharp
R3.Observable<PosSharp.Abstractions.UposOutputCompleteEventArgs> OutputCompleteEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposOutputCompleteEventArgs](PosSharp.Abstractions.UposOutputCompleteEventArgs.md 'PosSharp\.Abstractions\.UposOutputCompleteEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')

<a name='PosSharp.Abstractions.IUposEventSink.StatusUpdateEvents'></a>

## IUposEventSink\.StatusUpdateEvents Property

Gets a stream of StatusUpdateEvents\.

```csharp
R3.Observable<PosSharp.Abstractions.UposStatusUpdateEventArgs> StatusUpdateEvents { get; }
```

#### Property Value
[R3\.Observable&lt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')[UposStatusUpdateEventArgs](PosSharp.Abstractions.UposStatusUpdateEventArgs.md 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/r3.observable-1 'R3\.Observable\`1')