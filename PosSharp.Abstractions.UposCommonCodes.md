#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposCommonCodes Class

Provides common status codes used across multiple UPOS device categories\.

```csharp
public static class UposCommonCodes
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposCommonCodes
### Fields

<a name='PosSharp.Abstractions.UposCommonCodes.PowerIneligible'></a>

## UposCommonCodes\.PowerIneligible Field

StatusUpdateEvent: Power status \- The device is powered on, but it is in a low\-power state\.

```csharp
public const int PowerIneligible = 2003;
```

#### Field Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposCommonCodes.PowerOffline'></a>

## UposCommonCodes\.PowerOffline Field

StatusUpdateEvent: Power status \- The device is powered off or detached\.

```csharp
public const int PowerOffline = 2002;
```

#### Field Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposCommonCodes.PowerOfflineUnspecified'></a>

## UposCommonCodes\.PowerOfflineUnspecified Field

StatusUpdateEvent: Power status \- The device is powered on, but its power state cannot be determined\.

```csharp
public const int PowerOfflineUnspecified = 2004;
```

#### Field Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='PosSharp.Abstractions.UposCommonCodes.PowerOnline'></a>

## UposCommonCodes\.PowerOnline Field

StatusUpdateEvent: Power status \- The device is powered on\.

```csharp
public const int PowerOnline = 2001;
```

#### Field Value
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')