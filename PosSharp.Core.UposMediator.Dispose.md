#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core').[UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator')

## UposMediator\.Dispose Method

| Overloads | |
| :--- | :--- |
| [Dispose\(\)](PosSharp.Core.UposMediator.Dispose.md#PosSharp.Core.UposMediator.Dispose() 'PosSharp\.Core\.UposMediator\.Dispose\(\)') | アンマネージ リソースの解放またはリセットに関連付けられているアプリケーション定義のタスクを実行します。 |
| [Dispose\(bool\)](PosSharp.Core.UposMediator.Dispose.md#PosSharp.Core.UposMediator.Dispose(bool) 'PosSharp\.Core\.UposMediator\.Dispose\(bool\)') | Releases the unmanaged resources used by the [UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator') and optionally releases the managed resources\. |

<a name='PosSharp.Core.UposMediator.Dispose()'></a>

## UposMediator\.Dispose\(\) Method

アンマネージ リソースの解放またはリセットに関連付けられているアプリケーション定義のタスクを実行します。

```csharp
public void Dispose();
```

Implements [Dispose\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable.dispose 'System\.IDisposable\.Dispose')

<a name='PosSharp.Core.UposMediator.Dispose(bool)'></a>

## UposMediator\.Dispose\(bool\) Method

Releases the unmanaged resources used by the [UposMediator](PosSharp.Core.UposMediator.md 'PosSharp\.Core\.UposMediator') and optionally releases the managed resources\.

```csharp
protected virtual void Dispose(bool disposing);
```
#### Parameters

<a name='PosSharp.Core.UposMediator.Dispose(bool).disposing'></a>

`disposing` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

true to release both managed and unmanaged resources; false to release only unmanaged resources\.