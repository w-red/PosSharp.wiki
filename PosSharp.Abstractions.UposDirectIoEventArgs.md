#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposDirectIoEventArgs Class

Represents arguments for a DirectIOEvent\.

```csharp
public sealed class UposDirectIoEventArgs : PosSharp.Abstractions.UposEventArgs
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.EventArgs](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs 'System\.EventArgs') &#129106; [UposEventArgs](PosSharp.Abstractions.UposEventArgs.md 'PosSharp\.Abstractions\.UposEventArgs') &#129106; UposDirectIoEventArgs
### Constructors

<a name='PosSharp.Abstractions.UposDirectIoEventArgs.UposDirectIoEventArgs(int,int,object)'></a>

## UposDirectIoEventArgs\(int, int, object\) Constructor

Represents arguments for a DirectIOEvent\.

```csharp
public UposDirectIoEventArgs(int eventNumber, int data, object? objectData);
```
#### Parameters

<a name='PosSharp.Abstractions.UposDirectIoEventArgs.UposDirectIoEventArgs(int,int,object).eventNumber'></a>

`eventNumber` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposDirectIoEventArgs.UposDirectIoEventArgs(int,int,object).data'></a>

`data` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposDirectIoEventArgs.UposDirectIoEventArgs(int,int,object).objectData'></a>

`objectData` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')
### Properties

<a name='PosSharp.Abstractions.UposDirectIoEventArgs.Data'></a>

## UposDirectIoEventArgs\.Data Property

Gets the data value of the DirectIO event\.

```csharp
public int Data { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposDirectIoEventArgs.EventNumber'></a>

## UposDirectIoEventArgs\.EventNumber Property

Gets the event number of the DirectIO event\.

```csharp
public int EventNumber { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposDirectIoEventArgs.Object'></a>

## UposDirectIoEventArgs\.Object Property

Gets the additional object data of the DirectIO event\.

```csharp
public object? Object { get; }
```

#### Property Value
[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')