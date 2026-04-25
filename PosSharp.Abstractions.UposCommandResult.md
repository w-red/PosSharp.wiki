#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposCommandResult Class

Represents the result of a UPOS command execution\.

```csharp
public sealed record UposCommandResult : System.IEquatable<PosSharp.Abstractions.UposCommandResult>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposCommandResult

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[UposCommandResult](PosSharp.Abstractions.UposCommandResult.md 'PosSharp\.Abstractions\.UposCommandResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')
### Constructors

<a name='PosSharp.Abstractions.UposCommandResult.UposCommandResult(PosSharp.Abstractions.UposErrorCode,int)'></a>

## UposCommandResult\(UposErrorCode, int\) Constructor

Represents the result of a UPOS command execution\.

```csharp
public UposCommandResult(PosSharp.Abstractions.UposErrorCode ResultCode, int ExtendedCode=0);
```
#### Parameters

<a name='PosSharp.Abstractions.UposCommandResult.UposCommandResult(PosSharp.Abstractions.UposErrorCode,int).ResultCode'></a>

`ResultCode` [UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')

The standard UPOS result code\.

<a name='PosSharp.Abstractions.UposCommandResult.UposCommandResult(PosSharp.Abstractions.UposErrorCode,int).ExtendedCode'></a>

`ExtendedCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The device\-specific extended result code\.
### Properties

<a name='PosSharp.Abstractions.UposCommandResult.ExtendedCode'></a>

## UposCommandResult\.ExtendedCode Property

The device\-specific extended result code\.

```csharp
public int ExtendedCode { get; init; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposCommandResult.IsSuccess'></a>

## UposCommandResult\.IsSuccess Property

Gets a value indicating whether the command was successful\.

```csharp
public bool IsSuccess { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='PosSharp.Abstractions.UposCommandResult.Ok'></a>

## UposCommandResult\.Ok Property

Gets a successful command result\.

```csharp
public static PosSharp.Abstractions.UposCommandResult Ok { get; }
```

#### Property Value
[UposCommandResult](PosSharp.Abstractions.UposCommandResult.md 'PosSharp\.Abstractions\.UposCommandResult')

<a name='PosSharp.Abstractions.UposCommandResult.ResultCode'></a>

## UposCommandResult\.ResultCode Property

The standard UPOS result code\.

```csharp
public PosSharp.Abstractions.UposErrorCode ResultCode { get; init; }
```

#### Property Value
[UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')