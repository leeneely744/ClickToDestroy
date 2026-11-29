# ステージ/シーン遷移リファクタリング 設計書

- 作成日: 2026-11-19
- 対象: `Docs/refactoring-candidates.md` の P1（1〜4）
- 目的: ステージセレクト画面の本実装に先立ち、「単一シーン前提」で埋め込まれた箇所を解きほぐし、シーン遷移とステージデータの基盤を整える
- 分類: アーキテクチャ（新サブシステム導入）

## 背景と意図

ステージセレクトは「ステージ=1シーン」構成で実装する（各ステージが独立シーンを持ち、セレクト画面からシーン名でロードする）。この構成だと各ステージの `LevelAsset`／初期HP／所持金は各シーンの Inspector にそのまま持たせられるため、初期値のデータ注入（P1-4）は今回の主眼から外れる。設計の中心は次の2点になる。

1. シーン遷移の制御（どこへ・どう遷移するか）
2. どのステージが存在するかのカタログ（ステージデータ基盤）

本リファクタリングの成果物は **配管（コード/データ基盤）＋最小動線検証** までとし、ステージセレクト画面の本格的な UI 実装は後続タスクとする。

### 非目標（この設計に含めないこと）

- ステージセレクト画面の本格 UI（サムネイル・スクロール・演出など）
- クリア/アンロックなどの進行度の永続化（star 評価、次ステージ解放など）
- 複数ステージのレベルデザイン（検証は Stage01 単体で行う）
- 初期HP/所持金のステージデータ化（各シーンの Inspector 値で足りるため）

## 全体方針（採用案: 軽量な静的フロー + SO データ + Singleton 基底）

- 遷移はシーン名での単一ロード（`SceneManager.LoadScene`、Build Settings 登録）
- ステージ定義は ScriptableObject（既存の `LevelAsset`/`RouteAsset` の設計に揃える）
- シングルトン整理のため `Singleton<T>` 基底を導入
- 静的状態はシーン遷移フックで自動クリア

常駐ブートストラップ（`DontDestroyOnLoad` マネージャ）案は、「ステージ=1シーンに UI/マネージャ内蔵」という方針と衝突し再配線コストが大きいため不採用。

---

## コンポーネント設計

### 1. データモデル（SO）

**`StageAsset`**（`Assets/Scripts/Stages/StageAsset.cs`）

```csharp
[CreateAssetMenu(menuName = "TD/Stage")]
public class StageAsset : ScriptableObject
{
    public string stageId;      // 一意ID 例: "stage01"
    public string displayName;  // 表示名 例: "Stage 01"
    public string sceneName;    // ロードするシーン名（Build Settings 登録名）
}
```

**`StageCatalog`**（`Assets/Scripts/Stages/StageCatalog.cs`）

```csharp
[CreateAssetMenu(menuName = "TD/Stage Catalog")]
public class StageCatalog : ScriptableObject
{
    public StageAsset[] stages;                     // 表示順＝配列順
    public StageAsset GetNext(StageAsset current);  // 将来の「次ステージ」用
}
```

- 表示順は配列順で表現する（`order` フィールドは持たせない）。
- `StageCatalog` は StageSelect 画面が Inspector 参照で保持する。`GameFlow` はカタログ非依存とし、`StageAsset` を直接受け取る（責務の分離）。
- `GetNext` は配列内インデックスを引き、末尾なら `null` を返す。今回の動線検証では未使用だが、カタログの存在意義（順序）を体現するため含める。

### 2. シーン遷移（`GameFlow` 静的クラス）

`Assets/Scripts/Core/GameFlow.cs`

```csharp
public static class GameFlow
{
    public const string StageSelectSceneName = "StageSelect";
    public static StageAsset CurrentStage { get; private set; }

    public static void LoadStage(StageAsset stage);    // CurrentStage 保持 → stage.sceneName をロード
    public static void RetryCurrentStage();            // CurrentStage.sceneName を再ロード
    public static void ReturnToStageSelect();          // StageSelect シーンへ

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    static void ResetOnPlay();                         // CurrentStage = null
}
```

仕様:

- すべての遷移メソッドは実行直前に `Time.timeScale = 1f` を設定する（現状 `GameManager.RetryGame` に散っている復帰処理を一元化）。
- `CurrentStage` は static なのでシーンロードをまたいで生存し、「リトライ」「セレクトへ戻る」「（将来の）次ステージ」の起点となる。
- `LoadStage(stage)` は `stage == null` / `string.IsNullOrEmpty(stage.sceneName)` を `Debug.LogError` でガードする。
- `RetryCurrentStage()` は `CurrentStage == null` の場合、フォールバックとして現在のアクティブシーンを `buildIndex` で再ロードし、`Debug.LogWarning` を出す。
- `ResetOnPlay` は Play 開始時に `CurrentStage` を null 化する（Domain Reload 無効化対策）。

### 3. シングルトン基底（P1-2）

`Assets/Scripts/Core/Singleton.cs`

```csharp
public abstract class Singleton<T> : MonoBehaviour where T : Singleton<T>
{
    public static T Instance { get; private set; }

    protected virtual void Awake()
    {
        if (Instance != null && Instance != this) { Destroy(gameObject); return; }
        Instance = (T)this;
        OnSingletonAwake();
    }

    protected virtual void OnSingletonAwake() { }

    protected virtual void OnDestroy()
    {
        if (Instance == this) Instance = null;
    }
}
```

- 適用先: `GameManager` / `FusionManager` / `TowerActionPanel` / `TowerSelectPanel` / `StatusPanel` / `TutorialHintPanel`。
- 各クラスの既存 `Awake` 処理は `OnSingletonAwake()` へ移動する（例: `GameManager` の `CacheInitialValues()`、各パネルの `gameObject.SetActive(false)` やボタン配列構築）。
- これにより「ガードなしの `Instance = this`」「`OnDestroy` でクリアしない」問題をまとめて解消する。
- 既に `OnDestroy` を持つクラスがある場合は `base.OnDestroy()` を必ず呼ぶ。

### 4. 静的状態の自動クリア（P1-3）

**前提の訂正**: `RouteRegistry` の `[RuntimeInitializeOnLoadMethod]` は Play 開始時に 1 回走るだけで、シーン再ロード毎には走らない。`RouteRegistry` が成立しているのは `Route` が各自の `OnEnable/OnDisable` で登録し直すため。純粋な静的状態である `MoveModeCoordinator`・`TutorialHintService` にはこの再登録が無いので、シーン再ロード毎のリセットを別途仕込む必要がある。

対策として **シーン遷移フックで自動クリア** する:

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
static void Bootstrap()
{
    Clear();
    SceneManager.sceneUnloaded -= OnSceneUnloaded;  // 二重購読防止
    SceneManager.sceneUnloaded += OnSceneUnloaded;
}
static void OnSceneUnloaded(Scene _) => Clear();
```

- 適用先: `MoveModeCoordinator`（`Clear`）、`TutorialHintService`（`ClearRuntimeState`）。
- これにより `GameManager.InitializeGame()` からの手動 `MoveModeCoordinator.Clear()` / `TutorialHintService.ClearRuntimeState()` 呼び出しを削除できる（呼び忘れ事故の根絶）。
- `TutorialHintService` の自動クリアは runtime 状態（キュー・表示中フラグ）のみ。既読の PlayerPrefs は対象外（従来どおり永続）。

### 5. `GameManager` の変更

- `Singleton<GameManager>` を継承。既存 `Awake` 内容は `OnSingletonAwake()` へ移す。
- `RetryGame()` → `GameFlow.RetryCurrentStage()` に委譲。
- `ReturnToStageSelect()` を新設 → `GameFlow.ReturnToStageSelect()`。
- `InitializeGame()` から `MoveModeCoordinator.Clear()` / `TutorialHintService.ClearRuntimeState()` の明示呼び出しを削除（4. で自動化）。
- `CacheInitialValues()` は現状維持（各シーンの Inspector 値を使うため、P1-4 は据え置き）。

### 6. 最小動線の検証スキャフォールド

- **Build Settings** に `StageSelect` と `Stage01`（＝現 `SampleScene`）を登録。
- `StageSelect.unity` を新規作成。Canvas に `StageSelectScreen`（`StageCatalog` を参照しボタンを生成、最小で 1 ボタン）を配置し、押下で `GameFlow.LoadStage(stage)` を呼ぶ。
- `StageAsset`（Stage01）と `StageCatalog` のアセット実体を作成する。
- 現 `SampleScene` は **`Stage01` にリネーム**し、`StageAsset.sceneName = "Stage01"` と一致させる（リネームを避ける場合は `sceneName = "SampleScene"` のまま可）。
- 結果パネル（GameOver/GameClear）に「セレクトへ戻る」ボタンを追加し、`GameManager.ReturnToStageSelect()` を配線する（ボタン実体は Editor で追加、メソッドはコードで提供）。

**`StageSelectScreen`**（`Assets/Scripts/Stages/StageSelectScreen.cs`）

```csharp
public class StageSelectScreen : MonoBehaviour
{
    [SerializeField] private StageCatalog catalog;
    [SerializeField] private Transform buttonContainer;
    [SerializeField] private Button stageButtonPrefab;
    // catalog.stages をループしてボタン生成、onClick で GameFlow.LoadStage(stage)
}
```

- null 参照（`catalog`/`buttonContainer`/`stageButtonPrefab`）は `Debug.LogError` でガードする（プロジェクト規約）。

---

## データフロー

```
StageSelect シーン
  └─ StageSelectScreen が StageCatalog を読み、ボタン生成
       └─ ボタン押下 → GameFlow.LoadStage(stage)
            └─ GameFlow.CurrentStage = stage; Time.timeScale = 1; LoadScene(stage.sceneName)

Stage01 シーン（ゲームプレイ）
  ├─ 各マネージャ/UI は Singleton<T> で Instance 管理（OnDestroy で自動クリア）
  ├─ シーン遷移時: MoveModeCoordinator / TutorialHintService が sceneUnloaded で自動クリア
  ├─ クリア/ゲームオーバー → 結果パネル
  │     ├─ リトライ → GameManager.RetryGame() → GameFlow.RetryCurrentStage()
  │     └─ セレクトへ戻る → GameManager.ReturnToStageSelect() → GameFlow.ReturnToStageSelect()
  └─ GameFlow.ReturnToStageSelect() → LoadScene("StageSelect")
```

## エラーハンドリング方針

- `[SerializeField]`・外部注入参照の null チェックは `Debug.LogError`/`Debug.LogWarning` を必ず出力（プロジェクト規約。黙って return しない）。
- `GameFlow.LoadStage`: `stage` または `sceneName` が無効なら `Debug.LogError` し、ロードを中止。
- `GameFlow.RetryCurrentStage`: `CurrentStage` が null なら `Debug.LogWarning` の上でアクティブシーンを再ロード。
- `Singleton<T>`: 重複インスタンスは自分を `Destroy` して早期 return（ログは任意、通常運用では出ない想定）。

## テスト/検証

このプロジェクトには自動テスト基盤が無いため、検証は **Play モードでの動線チェックリスト** とする。

1. StageSelect から起動 → ボタンで Stage01 をロードし、プレイできる。
2. クリア／ゲームオーバー → 「セレクトへ戻る」で StageSelect に戻る。
3. リトライで同ステージが再ロードされる。
4. 遷移を往復しても、チュートリアルヒント・移動モード等の静的状態が正常（二重購入・死に参照・ヒント不表示が起きない）。
5. コンパイルが通る（エディタでエラー 0）。

## 影響ファイル

**新規**

- `Assets/Scripts/Core/Singleton.cs`
- `Assets/Scripts/Core/GameFlow.cs`
- `Assets/Scripts/Stages/StageAsset.cs`
- `Assets/Scripts/Stages/StageCatalog.cs`
- `Assets/Scripts/Stages/StageSelectScreen.cs`
- `Assets/Scenes/StageSelect.unity`
- StageAsset（Stage01）/ StageCatalog のアセット実体

**変更**

- `Assets/Scripts/GameManager.cs`
- `Assets/Scripts/FusionManager.cs`
- `Assets/Scripts/Towers/TowerActionPanel.cs`
- `Assets/Scripts/TowerSelectPanel.cs`
- `Assets/Scripts/StatusPanel.cs`
- `Assets/Scripts/Tutorial/TutorialHintPanel.cs`
- `Assets/Scripts/MoveModeCoordinator.cs`
- `Assets/Scripts/Tutorial/TutorialHintService.cs`
- Build Settings（`Stage01`/`StageSelect` 登録、`SampleScene` のリネーム）

## リスク・留意点

- **シングルトン移行時の `Awake`/`OnDestroy` の取りこぼし**: 各クラスの既存 `Awake` 処理を `OnSingletonAwake` に漏れなく移す。独自 `OnDestroy` があれば `base.OnDestroy()` を呼ぶ。
- **シーンのリネーム**: `SampleScene` → `Stage01` は Build Settings とシーン参照へ波及する。嫌う場合は `sceneName` を "SampleScene" のままにする選択肢を残す。
- **`sceneUnloaded` の二重購読**: Domain Reload 無効設定でも `-=` → `+=` で防ぐ。
- **本リファクタ中にステージセレクト UI を作り込みすぎない**: 検証は最小ボタンに留める（スコープ厳守）。
