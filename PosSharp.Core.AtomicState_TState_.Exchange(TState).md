<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[AtomicState&lt;TState&gt;](PosSharp.Core.AtomicState_TState_ 'PosSharp\.Core\.AtomicState\<TState\>')

## AtomicState\<TState\>\.Exchange\(TState\) Method

アトミックに状態を無条件で置換します。

```csharp
public TState Exchange(TState newState);
```
#### Parameters

<a name='PosSharp.Core.AtomicState_TState_.Exchange(TState).newState'></a>

`newState` [TState](PosSharp.Core.AtomicState_TState_#PosSharp.Core.AtomicState_TState_.TState 'PosSharp\.Core\.AtomicState\<TState\>\.TState')

新しい状態。

#### Returns
[TState](PosSharp.Core.AtomicState_TState_#PosSharp.Core.AtomicState_TState_.TState 'PosSharp\.Core\.AtomicState\<TState\>\.TState')  
置換前の状態。

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
[newState](PosSharp.Core.AtomicState_TState_.Exchange(TState).md#PosSharp.Core.AtomicState_TState_.Exchange(TState).newState 'PosSharp\.Core\.AtomicState\<TState\>\.Exchange\(TState\)\.newState') が null の場合。