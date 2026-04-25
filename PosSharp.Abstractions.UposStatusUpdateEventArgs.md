#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposStatusUpdateEventArgs Class

Represents arguments for a StatusUpdateEvent\.

```csharp
public sealed class UposStatusUpdateEventArgs : PosSharp.Abstractions.UposEventArgs
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.EventArgs](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs 'System\.EventArgs') &#129106; [UposEventArgs](PosSharp.Abstractions.UposEventArgs.md 'PosSharp\.Abstractions\.UposEventArgs') &#129106; UposStatusUpdateEventArgs
### Constructors

<a name='PosSharp.Abstractions.UposStatusUpdateEventArgs.UposStatusUpdateEventArgs(int)'></a>

## UposStatusUpdateEventArgs\(int\) Constructor

Represents arguments for a StatusUpdateEvent\.

```csharp
public UposStatusUpdateEventArgs(int status);
```
#### Parameters

<a name='PosSharp.Abstractions.UposStatusUpdateEventArgs.UposStatusUpdateEventArgs(int).status'></a>

`status` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')
### Properties

<a name='PosSharp.Abstractions.UposStatusUpdateEventArgs.Status'></a>

## UposStatusUpdateEventArgs\.Status Property

Gets the status value of the status update event\.

```csharp
public int Status { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')