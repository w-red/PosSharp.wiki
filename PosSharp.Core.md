<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')

## PosSharp\.Core Namespace

| Classes | |
| :--- | :--- |
| [AtomicState&lt;TState&gt;](PosSharp.Core.AtomicState_TState_.md 'PosSharp\.Core\.AtomicState\<TState\>') | Compare\-And\-Swap \(CAS\) ベースのアトミックな状態管理を提供します。   immutable な参照型と組み合わせることで、Lock を使用せずに スレッドセーフな状態遷移を実現します。 |
| [MediatorSnapshot](PosSharp.Core.MediatorSnapshot.md 'PosSharp\.Core\.MediatorSnapshot') | UposMediator の内部状態スナップショットを表します。 |
| [UposDeviceBase](PosSharp.Core.UposDeviceBase.md 'PosSharp\.Core\.UposDeviceBase') | A generic base implementation of [PosSharp\.Abstractions\.IUposDevice](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposdevice 'PosSharp\.Abstractions\.IUposDevice') that manages state transitions             via a modular mediator and lifecycle manager\. |
| [UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator') | A reactive implementation of the UPOS mediator\. |
| [UposMediatorExtensions](PosSharp.Core.UposMediatorExtensions.md 'PosSharp\.Core\.UposMediatorExtensions') | Provides extension methods for [PosSharp\.Abstractions\.IUposMediator](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.iuposmediator 'PosSharp\.Abstractions\.IUposMediator')\. |
| [UposStateException](PosSharp.Core.UposStateException.md 'PosSharp\.Core\.UposStateException') | Exception thrown when a UPOS device is in an invalid state for the requested operation\. |

| Structs | |
| :--- | :--- |
| [StateTransitionResult&lt;TState&gt;](PosSharp.Core.StateTransitionResult_TState_.md 'PosSharp\.Core\.StateTransitionResult\<TState\>') | スレッドセーフな状態遷移の結果を表します。 |
