<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## StateTransitionResult\<TState\> Struct

スレッドセーフな状態遷移の結果を表します。

```csharp
public readonly record struct StateTransitionResult<TState> : System.IEquatable<PosSharp.Core.StateTransitionResult<TState>>
    where TState : class
```
#### Type parameters

<a name='PosSharp.Core.StateTransitionResult_TState_.TState'></a>

`TState`

状態の型。参照型に限定されます。

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PosSharp\.Core\.StateTransitionResult&lt;](PosSharp.Core.StateTransitionResult_TState_.md 'PosSharp\.Core\.StateTransitionResult\<TState\>')[TState](PosSharp.Core.StateTransitionResult_TState_.md#PosSharp.Core.StateTransitionResult_TState_.TState 'PosSharp\.Core\.StateTransitionResult\<TState\>\.TState')[&gt;](PosSharp.Core.StateTransitionResult_TState_.md 'PosSharp\.Core\.StateTransitionResult\<TState\>')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

| Constructors | |
| :--- | :--- |
| [StateTransitionResult\(TState, TState, bool\)](PosSharp.Core.StateTransitionResult_TState_.StateTransitionResult(TState,TState,bool).md 'PosSharp\.Core\.StateTransitionResult\<TState\>\.StateTransitionResult\(TState, TState, bool\)') | スレッドセーフな状態遷移の結果を表します。 |

| Properties | |
| :--- | :--- |
| [Changed](PosSharp.Core.StateTransitionResult_TState_.Changed.md 'PosSharp\.Core\.StateTransitionResult\<TState\>\.Changed') | 状態が実際に変更されたかどうか。 |
| [NewState](PosSharp.Core.StateTransitionResult_TState_.NewState.md 'PosSharp\.Core\.StateTransitionResult\<TState\>\.NewState') | 遷移後の状態。 |
| [OldState](PosSharp.Core.StateTransitionResult_TState_.OldState.md 'PosSharp\.Core\.StateTransitionResult\<TState\>\.OldState') | 遷移前の状態。 |
