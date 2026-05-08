<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[AtomicState&lt;TState&gt;](PosSharp.Core.AtomicState_TState_.md 'PosSharp\.Core\.AtomicState\<TState\>')

## AtomicState\<TState\>\.Transition\(Func\<TState,TState\>\) Method

アトミックに状態を遷移させます。

[transform](PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).md#PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).transform 'PosSharp\.Core\.AtomicState\<TState\>\.Transition\(System\.Func\<TState,TState\>\)\.transform') は CAS の競合時に複数回呼び出される可能性があるため、
            副作用のない純粋関数である必要があります。

```csharp
public PosSharp.Core.StateTransitionResult<TState> Transition(System.Func<TState,TState> transform);
```
#### Parameters

<a name='PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).transform'></a>

`transform` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[TState](PosSharp.Core.AtomicState_TState_.md#PosSharp.Core.AtomicState_TState_.TState 'PosSharp\.Core\.AtomicState\<TState\>\.TState')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[TState](PosSharp.Core.AtomicState_TState_.md#PosSharp.Core.AtomicState_TState_.TState 'PosSharp\.Core\.AtomicState\<TState\>\.TState')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

現在の状態を受け取り、新しい状態を返す変換関数。
同一参照を返した場合、遷移は行われません。

#### Returns
[PosSharp\.Core\.StateTransitionResult&lt;](PosSharp.Core.StateTransitionResult_TState_.md 'PosSharp\.Core\.StateTransitionResult\<TState\>')[TState](PosSharp.Core.AtomicState_TState_.md#PosSharp.Core.AtomicState_TState_.TState 'PosSharp\.Core\.AtomicState\<TState\>\.TState')[&gt;](PosSharp.Core.StateTransitionResult_TState_.md 'PosSharp\.Core\.StateTransitionResult\<TState\>')  
遷移結果。

#### Exceptions

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')  
[transform](PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).md#PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).transform 'PosSharp\.Core\.AtomicState\<TState\>\.Transition\(System\.Func\<TState,TState\>\)\.transform') が null の場合。