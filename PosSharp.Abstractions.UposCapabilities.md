<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposCapabilities Class

Represents a set of frozen device capabilities for high\-performance lookup\.
Used to store static device information that does not change after initialization\.

```csharp
public sealed class UposCapabilities
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; UposCapabilities

### Remarks
Initializes a new instance of the [UposCapabilities](PosSharp.Abstractions.UposCapabilities 'PosSharp\.Abstractions\.UposCapabilities') class\.

| Constructors | |
| :--- | :--- |
| [UposCapabilities\(IDictionary&lt;string,object&gt;\)](PosSharp.Abstractions.UposCapabilities.UposCapabilities(System.Collections.Generic.IDictionary_string,object_).md 'PosSharp\.Abstractions\.UposCapabilities\.UposCapabilities\(System\.Collections\.Generic\.IDictionary\<string,object\>\)') | Represents a set of frozen device capabilities for high\-performance lookup\. Used to store static device information that does not change after initialization\. |

| Properties | |
| :--- | :--- |
| [Empty](PosSharp.Abstractions.UposCapabilities.Empty 'PosSharp\.Abstractions\.UposCapabilities\.Empty') | Gets an empty set of capabilities\. |

| Methods | |
| :--- | :--- |
| [As&lt;T&gt;\(string, T\)](PosSharp.Abstractions.UposCapabilities.As_T_(string,T).md 'PosSharp\.Abstractions\.UposCapabilities\.As\<T\>\(string, T\)') | Gets a capability value as the specified type\. |
| [AsBool\(string, bool\)](PosSharp.Abstractions.UposCapabilities.AsBool(string,bool).md 'PosSharp\.Abstractions\.UposCapabilities\.AsBool\(string, bool\)') | Gets a boolean capability value\. |
| [AsInt\(string, int\)](PosSharp.Abstractions.UposCapabilities.AsInt(string,int).md 'PosSharp\.Abstractions\.UposCapabilities\.AsInt\(string, int\)') | Gets an integer capability value\. |
| [AsString\(string, string\)](PosSharp.Abstractions.UposCapabilities.AsString(string,string).md 'PosSharp\.Abstractions\.UposCapabilities\.AsString\(string, string\)') | Gets a string capability value\. |
