#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposDataEventArgs Class

Represents arguments for a DataEvent\.

```csharp
public sealed class UposDataEventArgs : PosSharp.Abstractions.UposEventArgs
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.EventArgs](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs 'System\.EventArgs') &#129106; [UposEventArgs](PosSharp.Abstractions.UposEventArgs.md 'PosSharp\.Abstractions\.UposEventArgs') &#129106; UposDataEventArgs
### Constructors

<a name='PosSharp.Abstractions.UposDataEventArgs.UposDataEventArgs(int)'></a>

## UposDataEventArgs\(int\) Constructor

Represents arguments for a DataEvent\.

```csharp
public UposDataEventArgs(int status);
```
#### Parameters

<a name='PosSharp.Abstractions.UposDataEventArgs.UposDataEventArgs(int).status'></a>

`status` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')
### Properties

<a name='PosSharp.Abstractions.UposDataEventArgs.Status'></a>

## UposDataEventArgs\.Status Property

Gets the status of the data event\.

```csharp
public int Status { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')