#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposException Class

Exception thrown when a UPOS operation fails with a specific result code\.

```csharp
public class UposException : System.Exception
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception') &#129106; UposException

### Remarks
Initializes a new instance of the [UposException](PosSharp.Abstractions.UposException.md 'PosSharp\.Abstractions\.UposException') class\.
### Constructors

<a name='PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int)'></a>

## UposException\(string, UposErrorCode, int\) Constructor

Exception thrown when a UPOS operation fails with a specific result code\.

```csharp
public UposException(string message, PosSharp.Abstractions.UposErrorCode errorCode, int extendedErrorCode=0);
```
#### Parameters

<a name='PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int).message'></a>

`message` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The health check results text\.

<a name='PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int).errorCode'></a>

`errorCode` [UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')

The standard UPOS error code\.

<a name='PosSharp.Abstractions.UposException.UposException(string,PosSharp.Abstractions.UposErrorCode,int).extendedErrorCode'></a>

`extendedErrorCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The optional extended error code\.

### Remarks
Initializes a new instance of the [UposException](PosSharp.Abstractions.UposException.md 'PosSharp\.Abstractions\.UposException') class\.
### Properties

<a name='PosSharp.Abstractions.UposException.ErrorCode'></a>

## UposException\.ErrorCode Property

Gets the standard UPOS error code associated with this exception\.

```csharp
public PosSharp.Abstractions.UposErrorCode ErrorCode { get; }
```

#### Property Value
[UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')

<a name='PosSharp.Abstractions.UposException.ExtendedErrorCode'></a>

## UposException\.ExtendedErrorCode Property

Gets the extended error code associated with this exception\.

```csharp
public int ExtendedErrorCode { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')