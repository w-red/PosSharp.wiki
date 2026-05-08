<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')

## AtomicState\<TState\> Class

Compare\-And\-Swap \(CAS\) ベースのアトミックな状態管理を提供します。

immutable な参照型と組み合わせることで、Lock を使用せずに
スレッドセーフな状態遷移を実現します。

```csharp
public sealed class AtomicState<TState>
    where TState : class
```
#### Type parameters

<a name='PosSharp.Core.AtomicState_TState_.TState'></a>

`TState`

状態の型。参照型に限定されます。

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; AtomicState\<TState\>

| Constructors | |
| :--- | :--- |
| [AtomicState\(TState\)](PosSharp.Core.AtomicState_TState_.AtomicState(TState).md 'PosSharp\.Core\.AtomicState\<TState\>\.AtomicState\(TState\)') | [AtomicState&lt;TState&gt;](PosSharp.Core.AtomicState_TState_ 'PosSharp\.Core\.AtomicState\<TState\>') の新しいインスタンスを初期化します。 |

| Properties | |
| :--- | :--- |
| [Current](PosSharp.Core.AtomicState_TState_.Current 'PosSharp\.Core\.AtomicState\<TState\>\.Current') | 現在の状態を取得します。 |

| Methods | |
| :--- | :--- |
| [Exchange\(TState\)](PosSharp.Core.AtomicState_TState_.Exchange(TState).md 'PosSharp\.Core\.AtomicState\<TState\>\.Exchange\(TState\)') | アトミックに状態を無条件で置換します。 |
| [Transition\(Func&lt;TState,TState&gt;\)](PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).md 'PosSharp\.Core\.AtomicState\<TState\>\.Transition\(System\.Func\<TState,TState\>\)') | アトミックに状態を遷移させます。   [transform](PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).md#PosSharp.Core.AtomicState_TState_.Transition(System.Func_TState,TState_).transform 'PosSharp\.Core\.AtomicState\<TState\>\.Transition\(System\.Func\<TState,TState\>\)\.transform') は CAS の競合時に複数回呼び出される可能性があるため、             副作用のない純粋関数である必要があります。 |
