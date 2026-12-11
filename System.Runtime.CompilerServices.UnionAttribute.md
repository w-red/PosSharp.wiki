<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [System\.Runtime\.CompilerServices](System.Runtime.CompilerServices 'System\.Runtime\.CompilerServices')

## UnionAttribute Class

Indicates that a class or struct is a union type, enabling compiler support for union behaviors\.

```csharp
internal sealed class UnionAttribute : System.Attribute
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.Attribute](https://learn.microsoft.com/en-us/dotnet/api/system.attribute 'System\.Attribute') &#129106; UnionAttribute

### Remarks
Any class or struct annotated with this attribute is recognized by the C\# compiler as a union type\.
Union types may support behaviors such as implicit conversions from case types, pattern matching
that unwraps the union's contents, and switch exhaustiveness checking\.

### See Also
- [IUnion](System.Runtime.CompilerServices.IUnion 'System\.Runtime\.CompilerServices\.IUnion')