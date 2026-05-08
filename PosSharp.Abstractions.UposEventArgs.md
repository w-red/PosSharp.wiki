<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')
### [PosSharp\.Abstractions](PosSharp.Abstractions 'PosSharp\.Abstractions')

## UposEventArgs Class

Represents the base record for all UPOS event arguments\.

```csharp
public abstract class UposEventArgs : System.EventArgs
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.EventArgs](https://learn.microsoft.com/en-us/dotnet/api/system.eventargs 'System\.EventArgs') &#129106; UposEventArgs

Derived  
&#8627; [UposDataEventArgs](PosSharp.Abstractions.UposDataEventArgs 'PosSharp\.Abstractions\.UposDataEventArgs')  
&#8627; [UposDirectIoEventArgs](PosSharp.Abstractions.UposDirectIoEventArgs 'PosSharp\.Abstractions\.UposDirectIoEventArgs')  
&#8627; [UposErrorEventArgs](PosSharp.Abstractions.UposErrorEventArgs 'PosSharp\.Abstractions\.UposErrorEventArgs')  
&#8627; [UposOutputCompleteEventArgs](PosSharp.Abstractions.UposOutputCompleteEventArgs 'PosSharp\.Abstractions\.UposOutputCompleteEventArgs')  
&#8627; [UposStatusUpdateEventArgs](PosSharp.Abstractions.UposStatusUpdateEventArgs 'PosSharp\.Abstractions\.UposStatusUpdateEventArgs')