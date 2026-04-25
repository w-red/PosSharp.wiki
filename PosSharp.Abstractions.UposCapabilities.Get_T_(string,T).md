#### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions.md 'PosSharp\.Abstractions').[UposCapabilities](PosSharp.Abstractions.UposCapabilities.md 'PosSharp\.Abstractions\.UposCapabilities')

## UposCapabilities\.Get\<T\>\(string, T\) Method

Gets a capability value by its key\.

```csharp
public T Get<T>(string key, T defaultValue=default(T));
```
#### Type parameters

<a name='PosSharp.Abstractions.UposCapabilities.Get_T_(string,T).T'></a>

`T`

The type of the capability value\.
#### Parameters

<a name='PosSharp.Abstractions.UposCapabilities.Get_T_(string,T).key'></a>

`key` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key of the capability\.

<a name='PosSharp.Abstractions.UposCapabilities.Get_T_(string,T).defaultValue'></a>

`defaultValue` [T](PosSharp.Abstractions.UposCapabilities.Get_T_(string,T).md#PosSharp.Abstractions.UposCapabilities.Get_T_(string,T).T 'PosSharp\.Abstractions\.UposCapabilities\.Get\<T\>\(string, T\)\.T')

The value to return if the key is not found\.

#### Returns
[T](PosSharp.Abstractions.UposCapabilities.Get_T_(string,T).md#PosSharp.Abstractions.UposCapabilities.Get_T_(string,T).T 'PosSharp\.Abstractions\.UposCapabilities\.Get\<T\>\(string, T\)\.T')  
The capability value or the default value\.