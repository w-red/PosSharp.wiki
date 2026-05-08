<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[UposCapabilities](PosSharp.Abstractions.UposCapabilities 'PosSharp\.Abstractions\.UposCapabilities')

## UposCapabilities\.As\<T\>\(string, T\) Method

Gets a capability value as the specified type\.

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

`defaultValue` [T](PosSharp.Abstractions.UposCapabilities.As_T_(string,T).md#PosSharp.Abstractions.UposCapabilities.As_T_(string,T).T 'PosSharp\.Abstractions\.UposCapabilities\.As\<T\>\(string, T\)\.T')

The value to return if the key is not found\.

#### Returns
[T](PosSharp.Abstractions.UposCapabilities.As_T_(string,T).md#PosSharp.Abstractions.UposCapabilities.As_T_(string,T).T 'PosSharp\.Abstractions\.UposCapabilities\.As\<T\>\(string, T\)\.T')  
The capability value or the default value\.