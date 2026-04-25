#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposErrorEventArgs Class

Represents arguments for an ErrorEvent\.

```csharp
public sealed class UposErrorEventArgs : PosSharp.Abstractions.UposEventArgs
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.EventArgs](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs 'System\.EventArgs') &#129106; [UposEventArgs](PosSharp.Abstractions.UposEventArgs.md 'PosSharp\.Abstractions\.UposEventArgs') &#129106; UposErrorEventArgs
### Constructors

<a name='PosSharp.Abstractions.UposErrorEventArgs.UposErrorEventArgs(PosSharp.Abstractions.UposErrorCode,int,PosSharp.Abstractions.UposErrorLocus,PosSharp.Abstractions.UposErrorResponse)'></a>

## UposErrorEventArgs\(UposErrorCode, int, UposErrorLocus, UposErrorResponse\) Constructor

Represents arguments for an ErrorEvent\.

```csharp
public UposErrorEventArgs(PosSharp.Abstractions.UposErrorCode errorCode, int extendedErrorCode, PosSharp.Abstractions.UposErrorLocus errorLocus, PosSharp.Abstractions.UposErrorResponse errorResponse);
```
#### Parameters

<a name='PosSharp.Abstractions.UposErrorEventArgs.UposErrorEventArgs(PosSharp.Abstractions.UposErrorCode,int,PosSharp.Abstractions.UposErrorLocus,PosSharp.Abstractions.UposErrorResponse).errorCode'></a>

`errorCode` [UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')

<a name='PosSharp.Abstractions.UposErrorEventArgs.UposErrorEventArgs(PosSharp.Abstractions.UposErrorCode,int,PosSharp.Abstractions.UposErrorLocus,PosSharp.Abstractions.UposErrorResponse).extendedErrorCode'></a>

`extendedErrorCode` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposErrorEventArgs.UposErrorEventArgs(PosSharp.Abstractions.UposErrorCode,int,PosSharp.Abstractions.UposErrorLocus,PosSharp.Abstractions.UposErrorResponse).errorLocus'></a>

`errorLocus` [UposErrorLocus](PosSharp.Abstractions.UposErrorLocus.md 'PosSharp\.Abstractions\.UposErrorLocus')

<a name='PosSharp.Abstractions.UposErrorEventArgs.UposErrorEventArgs(PosSharp.Abstractions.UposErrorCode,int,PosSharp.Abstractions.UposErrorLocus,PosSharp.Abstractions.UposErrorResponse).errorResponse'></a>

`errorResponse` [UposErrorResponse](PosSharp.Abstractions.UposErrorResponse.md 'PosSharp\.Abstractions\.UposErrorResponse')
### Properties

<a name='PosSharp.Abstractions.UposErrorEventArgs.ErrorCode'></a>

## UposErrorEventArgs\.ErrorCode Property

Gets the error code of the error event\.

```csharp
public PosSharp.Abstractions.UposErrorCode ErrorCode { get; }
```

#### Property Value
[UposErrorCode](PosSharp.Abstractions.UposErrorCode.md 'PosSharp\.Abstractions\.UposErrorCode')

<a name='PosSharp.Abstractions.UposErrorEventArgs.ErrorLocus'></a>

## UposErrorEventArgs\.ErrorLocus Property

Gets the locus of the error event\.

```csharp
public PosSharp.Abstractions.UposErrorLocus ErrorLocus { get; }
```

#### Property Value
[UposErrorLocus](PosSharp.Abstractions.UposErrorLocus.md 'PosSharp\.Abstractions\.UposErrorLocus')

<a name='PosSharp.Abstractions.UposErrorEventArgs.ErrorResponse'></a>

## UposErrorEventArgs\.ErrorResponse Property

Gets the response to the error event\.

```csharp
public PosSharp.Abstractions.UposErrorResponse ErrorResponse { get; }
```

#### Property Value
[UposErrorResponse](PosSharp.Abstractions.UposErrorResponse.md 'PosSharp\.Abstractions\.UposErrorResponse')

<a name='PosSharp.Abstractions.UposErrorEventArgs.ExtendedErrorCode'></a>

## UposErrorEventArgs\.ExtendedErrorCode Property

Gets the extended error code of the error event\.

```csharp
public int ExtendedErrorCode { get; }
```

#### Property Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')