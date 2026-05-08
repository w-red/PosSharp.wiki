<p align="left"><a href="Home"><img src="images/mainlogo.png" width="40" vertical-align="middle"></a> <b>PosSharp v1.2.0 API Reference</b></p>

---

#### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core 'PosSharp\.Core').[MediatorSnapshot](PosSharp.Core.MediatorSnapshot 'PosSharp\.Core\.MediatorSnapshot')

## MediatorSnapshot\(ControlState, bool, UposErrorCode, int, int\) Constructor

UposMediator の内部状態スナップショットを表します。

```csharp
public MediatorSnapshot(PosSharp.Abstractions.ControlState State, bool IsBusy, PosSharp.Abstractions.UposErrorCode LastError, int LastErrorExtended, int DataCount);
```
#### Parameters

<a name='PosSharp.Core.MediatorSnapshot.MediatorSnapshot(PosSharp.Abstractions.ControlState,bool,PosSharp.Abstractions.UposErrorCode,int,int).State'></a>

`State` [PosSharp\.Abstractions\.ControlState](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.controlstate 'PosSharp\.Abstractions\.ControlState')

デバイスの現在の論理状態。

<a name='PosSharp.Core.MediatorSnapshot.MediatorSnapshot(PosSharp.Abstractions.ControlState,bool,PosSharp.Abstractions.UposErrorCode,int,int).IsBusy'></a>

`IsBusy` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

デバイスが操作を実行中かどうか。

<a name='PosSharp.Core.MediatorSnapshot.MediatorSnapshot(PosSharp.Abstractions.ControlState,bool,PosSharp.Abstractions.UposErrorCode,int,int).LastError'></a>

`LastError` [PosSharp\.Abstractions\.UposErrorCode](https://learn.microsoft.com/en-us/dotnet/api/possharp.abstractions.uposerrorcode 'PosSharp\.Abstractions\.UposErrorCode')

最後に発生したエラーコード。

<a name='PosSharp.Core.MediatorSnapshot.MediatorSnapshot(PosSharp.Abstractions.ControlState,bool,PosSharp.Abstractions.UposErrorCode,int,int).LastErrorExtended'></a>

`LastErrorExtended` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

最後に発生したエラーの詳細コード。

<a name='PosSharp.Core.MediatorSnapshot.MediatorSnapshot(PosSharp.Abstractions.ControlState,bool,PosSharp.Abstractions.UposErrorCode,int,int).DataCount'></a>

`DataCount` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

キューに入っているデータイベントの数。