#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')

## UposCapabilities Class

Represents a set of frozen device capabilities for high\-performance lookup\.
Used to store static device information that does not change after initialization\.

```csharp
public sealed class UposCapabilities
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposCapabilities

### Remarks
Initializes a new instance of the [UposCapabilities](PosSharp.Abstractions.UposCapabilities.md 'PosSharp\.Abstractions\.UposCapabilities') class\.
### Constructors

<a name='PosSharp.Abstractions.UposCapabilities.UposCapabilities(System.Collections.Generic.IDictionary_string,object_)'></a>

## UposCapabilities\(IDictionary\<string,object\>\) Constructor

Represents a set of frozen device capabilities for high\-performance lookup\.
Used to store static device information that does not change after initialization\.

```csharp
public UposCapabilities(System.Collections.Generic.IDictionary<string,object> capabilities);
```
#### Parameters

<a name='PosSharp.Abstractions.UposCapabilities.UposCapabilities(System.Collections.Generic.IDictionary_string,object_).capabilities'></a>

`capabilities` [System\.Collections\.Generic\.IDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2 'System\.Collections\.Generic\.IDictionary\`2')

The dictionary of capabilities to freeze\.

### Remarks
Initializes a new instance of the [UposCapabilities](PosSharp.Abstractions.UposCapabilities.md 'PosSharp\.Abstractions\.UposCapabilities') class\.
### Properties

<a name='PosSharp.Abstractions.UposCapabilities.Empty'></a>

## UposCapabilities\.Empty Property

Gets an empty set of capabilities\.

```csharp
public static PosSharp.Abstractions.UposCapabilities Empty { get; }
```

#### Property Value
[UposCapabilities](PosSharp.Abstractions.UposCapabilities.md 'PosSharp\.Abstractions\.UposCapabilities')
### Methods

<a name='PosSharp.Abstractions.UposCapabilities.As_T_(string,T)'></a>

## UposCapabilities\.As\<T\>\(string, T\) Method

Gets a capability value by its key\.

```csharp
public T As<T>(string key, T defaultValue=default(T));
```
#### Type parameters

<a name='PosSharp.Abstractions.UposCapabilities.As_T_(string,T).T'></a>

`T`

The type of the capability value\.
#### Parameters

<a name='PosSharp.Abstractions.UposCapabilities.As_T_(string,T).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key of the capability\.

<a name='PosSharp.Abstractions.UposCapabilities.As_T_(string,T).defaultValue'></a>

`defaultValue` [T](PosSharp.Abstractions.UposCapabilities.md#PosSharp.Abstractions.UposCapabilities.As_T_(string,T).T 'PosSharp\.Abstractions\.UposCapabilities\.As\<T\>\(string, T\)\.T')

The value to return if the key is not found\.

#### Returns
[T](PosSharp.Abstractions.UposCapabilities.md#PosSharp.Abstractions.UposCapabilities.As_T_(string,T).T 'PosSharp\.Abstractions\.UposCapabilities\.As\<T\>\(string, T\)\.T')  
The capability value or the default value\.

<a name='PosSharp.Abstractions.UposCapabilities.AsString(string,string)'></a>

## UposCapabilities\.AsString\(string, string\) Method

Gets a string capability value\.

```csharp
public string AsString(string key, string defaultValue="");
```

#### Parameters

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The key of the capability\.

`defaultValue` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The value to return if the key is not found\.

#### Returns
[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The string value\.

<a name='PosSharp.Abstractions.UposCapabilities.AsInt(string,int)'></a>

## UposCapabilities\.AsInt\(string, int\) Method

Gets an integer capability value\.

```csharp
public int AsInt(string key, int defaultValue=0);
```

#### Parameters

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The key of the capability\.

`defaultValue` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')  
The value to return if the key is not found\.

#### Returns
[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')  
The integer value\.

<a name='PosSharp.Abstractions.UposCapabilities.AsBool(string,bool)'></a>

## UposCapabilities\.AsBool\(string, bool\) Method

Gets a boolean capability value\.

```csharp
public bool AsBool(string key, bool defaultValue=false);
```

#### Parameters

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')  
The key of the capability\.

`defaultValue` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
The value to return if the key is not found\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')  
The boolean value\.