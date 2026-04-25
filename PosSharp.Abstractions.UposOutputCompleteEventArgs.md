#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposOutputCompleteEventArgs Class

Represents arguments for an OutputCompleteEvent\.

```csharp
public sealed class UposOutputCompleteEventArgs : PosSharp.Abstractions.UposEventArgs
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.EventArgs](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs 'System\.EventArgs') &#129106; [UposEventArgs](PosSharp.Abstractions.UposEventArgs.md 'PosSharp\.Abstractions\.UposEventArgs') &#129106; UposOutputCompleteEventArgs
### Constructors

<a name='PosSharp.Abstractions.UposOutputCompleteEventArgs.UposOutputCompleteEventArgs(int)'></a>

## UposOutputCompleteEventArgs\(int\) Constructor

Represents arguments for an OutputCompleteEvent\.

```csharp
public UposOutputCompleteEventArgs(int outputId);
```
#### Parameters

<a name='PosSharp.Abstractions.UposOutputCompleteEventArgs.UposOutputCompleteEventArgs(int).outputId'></a>

`outputId` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')
### Properties

<a name='PosSharp.Abstractions.UposOutputCompleteEventArgs.OutputId'></a>

## UposOutputCompleteEventArgs\.OutputId Property

Gets the output identifier of the output complete event\.

```csharp
public int OutputId { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')