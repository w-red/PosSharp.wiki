<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[StateTransitionResult&lt;TState&gt;](PosSharp.Core.StateTransitionResult_TState_ 'PosSharp\.Core\.StateTransitionResult\<TState\>')

## StateTransitionResult\(TState, TState, bool\) Constructor

スレッドセーフな状態遷移の結果を表します。

```csharp
public StateTransitionResult(TState OldState, TState NewState, bool Changed);
```
#### Parameters

<a name='PosSharp.Core.StateTransitionResult_TState_.StateTransitionResult(TState,TState,bool).OldState'></a>

`OldState` [TState](PosSharp.Core.StateTransitionResult_TState_#PosSharp.Core.StateTransitionResult_TState_.TState 'PosSharp\.Core\.StateTransitionResult\<TState\>\.TState')

遷移前の状態。

<a name='PosSharp.Core.StateTransitionResult_TState_.StateTransitionResult(TState,TState,bool).NewState'></a>

`NewState` [TState](PosSharp.Core.StateTransitionResult_TState_#PosSharp.Core.StateTransitionResult_TState_.TState 'PosSharp\.Core\.StateTransitionResult\<TState\>\.TState')

遷移後の状態。

<a name='PosSharp.Core.StateTransitionResult_TState_.StateTransitionResult(TState,TState,bool).Changed'></a>

`Changed` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

状態が実際に変更されたかどうか。