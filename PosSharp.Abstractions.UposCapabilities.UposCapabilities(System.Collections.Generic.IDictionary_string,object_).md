<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions').[UposCapabilities](PosSharp.Abstractions.UposCapabilities 'PosSharp\.Abstractions\.UposCapabilities')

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
Initializes a new instance of the [UposCapabilities](PosSharp.Abstractions.UposCapabilities 'PosSharp\.Abstractions\.UposCapabilities') class\.