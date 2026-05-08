<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](index.md 'index')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## MediatorSnapshot Class

UposMediator の内部状態スナップショットを表します。

```csharp
public sealed record MediatorSnapshot : System.IEquatable<PosSharp.Core.MediatorSnapshot>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; MediatorSnapshot

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[MediatorSnapshot](PosSharp.Core.MediatorSnapshot.md 'PosSharp\.Core\.MediatorSnapshot')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

| Constructors | |
| :--- | :--- |
| [MediatorSnapshot\(ControlState, bool, UposErrorCode, int, int\)](PosSharp.Core.MediatorSnapshot.MediatorSnapshot(PosSharp.Abstractions.ControlState,bool,PosSharp.Abstractions.UposErrorCode,int,int).md 'PosSharp\.Core\.MediatorSnapshot\.MediatorSnapshot\(PosSharp\.Abstractions\.ControlState, bool, PosSharp\.Abstractions\.UposErrorCode, int, int\)') | UposMediator の内部状態スナップショットを表します。 |

| Properties | |
| :--- | :--- |
| [DataCount](PosSharp.Core.MediatorSnapshot.DataCount.md 'PosSharp\.Core\.MediatorSnapshot\.DataCount') | キューに入っているデータイベントの数。 |
| [Initial](PosSharp.Core.MediatorSnapshot.Initial.md 'PosSharp\.Core\.MediatorSnapshot\.Initial') | デフォルトの初期状態を取得します。 |
| [IsBusy](PosSharp.Core.MediatorSnapshot.IsBusy.md 'PosSharp\.Core\.MediatorSnapshot\.IsBusy') | デバイスが操作を実行中かどうか。 |
| [LastError](PosSharp.Core.MediatorSnapshot.LastError.md 'PosSharp\.Core\.MediatorSnapshot\.LastError') | 最後に発生したエラーコード。 |
| [LastErrorExtended](PosSharp.Core.MediatorSnapshot.LastErrorExtended.md 'PosSharp\.Core\.MediatorSnapshot\.LastErrorExtended') | 最後に発生したエラーの詳細コード。 |
| [State](PosSharp.Core.MediatorSnapshot.State.md 'PosSharp\.Core\.MediatorSnapshot\.State') | デバイスの現在の論理状態。 |
