# ステージ/シーン遷移リファクタリング Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 「単一シーン前提」を解き、ステージセレクトの土台となるシーン遷移とステージデータの基盤（配管）を整える。

**Architecture:** ステージ定義を ScriptableObject（`StageAsset`/`StageCatalog`）で持ち、シーン遷移を静的クラス `GameFlow` に集約する。全シングルトンを `Singleton<T>` 基底に寄せて Instance のライフサイクルを一元化し、純粋な静的状態（`MoveModeCoordinator`/`TutorialHintService`）はシーン遷移フックで自動クリアする。最小の StageSelect シーンで動線を検証する。

**Tech Stack:** Unity 6 (URP 17.2.0), C# (Assembly-CSharp), Input System, TextMeshProUGUI。

**Spec:** `Docs/superpowers/specs/2026-11-19-stage-scene-flow-design.md`

## Global Constraints

- **言語/環境**: Unity 6 系・URP 17.2.0・C#（Assembly-CSharp）。回答・コメントは日本語。
- **Null チェック規約**: `[SerializeField]` や外部注入の参照に対する null チェックは必ず `Debug.LogError`/`Debug.LogWarning` を出力する。黙って `return` するだけは禁止。
- **テスト基盤**: 自動テスト基盤は無い（spec 決定）。各コードタスクの検証は **Unity Editor でコンパイルエラー 0**、機能検証は **Task 7 の Play モード動線チェックリスト**。純粋ロジックはレビュー時の目視確認とする。擬似ユニットテストは作らない。
- **スコープ厳守**: 配管＋最小動線検証まで。ステージセレクト UI の作り込み（サムネイル・演出等）は行わない。
- **シーン名**: 現 `SampleScene` を `Stage01` にリネームし、`StageAsset.sceneName` を `"Stage01"` に一致させる（spec の既定）。
- **名前空間**: 既存コードの慣習に合わせ、`Core`/`Stages` の新規クラスはグローバル名前空間に置く（`TD.*` 統一は P3-12 の別課題）。
- **シリアライズ保全**: シングルトンの基底を `MonoBehaviour` → `Singleton<T>` に変えても、`.cs`/クラス名/フィールド名は不変なので MonoScript GUID と `[SerializeField]` 参照は保持される（シーン/Prefab の Inspector 値は消えない）。削除するのは static `Instance` 宣言のみ（static はシリアライズ対象外）。

## Review Focus

spec が含意するが各タスクの通常フローでは踏まれにくい入力・失敗モード。各行の検証は担当タスクに Play モード確認として追加済み。

- **`CurrentStage` が null でのリトライ**（StageSelect を経ずゲームシーンを直接 Play）: `GameFlow.RetryCurrentStage()` がアクティブシーン再ロードにフォールバックし `Debug.LogWarning` を出す。→ Task 2 / Task 7-検証4
- **シーン再ロードでの Instance 二重化・死に参照**: `Singleton<T>` は重複時に自分を破棄、`OnDestroy` では `Instance == this` のときだけ null 化する。→ Task 3 / Task 7-検証3
- **`sceneUnloaded` の二重購読**（Domain Reload 無効時）: `-=` してから `+=` する。→ Task 4 / Task 7-検証5
- **`StageSelectScreen` の catalog が null / stages 空**: `Debug.LogError` を出しクラッシュしない（ボタン0個で表示）。→ Task 6 / Task 7-検証1
- **一時停止中（timeScale=0）にセレクトへ戻る/リトライ**: 遷移メソッドがロード直前に `Time.timeScale = 1f` を設定する。→ Task 2 / Task 7-検証2

---

### Task 1: ステージデータモデル（StageAsset / StageCatalog）

**Files:**
- Create: `Assets/Scripts/Stages/StageAsset.cs`
- Create: `Assets/Scripts/Stages/StageCatalog.cs`

**Interfaces:**
- Produces:
  - `StageAsset : ScriptableObject` — public fields `string stageId`, `string displayName`, `string sceneName`
  - `StageCatalog : ScriptableObject` — public field `StageAsset[] stages`; method `StageAsset GetNext(StageAsset current)`

- [ ] **Step 1: `StageAsset` を作成**

```csharp
[CreateAssetMenu(menuName = "TD/Stage")]
public class StageAsset : ScriptableObject
{
    public string stageId;
    public string displayName;
    public string sceneName;
}
```

- [ ] **Step 2: `StageCatalog` を作成**

`StageAsset[] stages` を持ち、`GetNext(StageAsset current)` を実装する。`stages` 内で `current` のインデックスを求め、`index < 0`（見つからない）または末尾なら `null` を返す。`stages` が null の場合も `null` を返す（ログ不要・純ロジック）。

- [ ] **Step 3: コンパイル確認**

Unity Editor にフォーカスしてコンパイルさせ、Console にエラーが無いこと。`Assets > Create > TD > Stage` / `TD/Stage Catalog` がメニューに出ることを確認。

- [ ] **Step 4: Commit**

```bash
git add Assets/Scripts/Stages/StageAsset.cs Assets/Scripts/Stages/StageCatalog.cs
git commit -m "feat: add StageAsset and StageCatalog scriptable objects"
```

---

### Task 2: シーン遷移の集約（GameFlow）

**Files:**
- Create: `Assets/Scripts/Core/GameFlow.cs`

**Interfaces:**
- Consumes: `StageAsset`（Task 1）の `sceneName`
- Produces: `static class GameFlow`
  - `const string StageSelectSceneName = "StageSelect"`
  - `static StageAsset CurrentStage { get; private set; }`
  - `static void LoadStage(StageAsset stage)`
  - `static void RetryCurrentStage()`
  - `static void ReturnToStageSelect()`

- [ ] **Step 1: `GameFlow` を作成**

`UnityEngine.SceneManagement` を使用。仕様:
- 全遷移メソッドはロード直前に `Time.timeScale = 1f` を設定する。
- `LoadStage(stage)`: `stage == null` または `string.IsNullOrEmpty(stage.sceneName)` なら `Debug.LogError` してロード中止。正常時は `CurrentStage = stage` の後 `SceneManager.LoadScene(stage.sceneName)`。
- `RetryCurrentStage()`: `CurrentStage == null` なら `Debug.LogWarning` の上で `SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex)`。それ以外は `SceneManager.LoadScene(CurrentStage.sceneName)`。
- `ReturnToStageSelect()`: `SceneManager.LoadScene(StageSelectSceneName)`。
- `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]` な private static メソッドで `CurrentStage = null`（Domain Reload 無効化対策）。

- [ ] **Step 2: コンパイル確認**

Console にエラーが無いこと。

- [ ] **Step 3: Commit**

```bash
git add Assets/Scripts/Core/GameFlow.cs
git commit -m "feat: add GameFlow scene-transition hub"
```

---

### Task 3: Singleton 基底の導入と5クラスの移行

**Files:**
- Create: `Assets/Scripts/Core/Singleton.cs`
- Modify: `Assets/Scripts/FusionManager.cs`
- Modify: `Assets/Scripts/Towers/TowerActionPanel.cs`
- Modify: `Assets/Scripts/TowerSelectPanel.cs`
- Modify: `Assets/Scripts/StatusPanel.cs`
- Modify: `Assets/Scripts/Tutorial/TutorialHintPanel.cs`

**Interfaces:**
- Produces: `abstract class Singleton<T> : MonoBehaviour where T : Singleton<T>` — `public static T Instance { get; private set; }`; `protected virtual void OnSingletonAwake()`; `protected virtual void Awake()`; `protected virtual void OnDestroy()`
- 移行後も各クラスの `Instance`（`FusionManager.Instance` 等）は従来どおり参照可能（呼び出し側の変更不要）。

- [ ] **Step 1: `Singleton<T>` を作成**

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

- [ ] **Step 2: 5クラスを移行**

各クラスで共通の機械的変換を行う:
1. クラス宣言を `: Singleton<該当クラス>` に変更（`: MonoBehaviour` を置換）。
2. 既存の `Instance` 宣言（`public static X Instance;` / `public static X Instance { get; private set; }`）を削除（基底が提供）。
3. 既存 `Awake` を `protected override void OnSingletonAwake()` にリネームし、本体から `Instance = this;` と重複ガード（`if (Instance != null ...) { Destroy ...; return; }`）を削除。残りの初期化処理（下表）は残す。

| クラス | OnSingletonAwake に残す処理 |
|---|---|
| `FusionManager` | `fusionService = new TowerFusionService(); fusionService.LoadFromResources("TowerFusion");` |
| `TowerActionPanel` | ボタン配列構築・`parentCanvas` 取得・`gameObject.SetActive(false)` |
| `TowerSelectPanel` | `gameObject.SetActive(false)`・`moneyController` 取得・`SetCostText(...)` |
| `StatusPanel` | `canvas = GetComponentInParent<Canvas>();`・`gameObject.SetActive(false)` |
| `TutorialHintPanel` | `gameObject.SetActive(false)` |

注: `TowerActionPanel`/`TowerSelectPanel` は現状 `public static X Instance;`（フィールド）だが、基底のプロパティに置き換わっても呼び出し側（`X.Instance.Method()`）はそのまま動く。

- [ ] **Step 3: コンパイル確認**

Console にエラーが無いこと。特に `Instance` の重複定義・`Awake` シグネチャ衝突が無いこと。

- [ ] **Step 4: Commit**

```bash
git add Assets/Scripts/Core/Singleton.cs Assets/Scripts/FusionManager.cs Assets/Scripts/Towers/TowerActionPanel.cs Assets/Scripts/TowerSelectPanel.cs Assets/Scripts/StatusPanel.cs Assets/Scripts/Tutorial/TutorialHintPanel.cs
git commit -m "refactor: introduce Singleton<T> base and migrate singletons"
```

---

### Task 4: 静的状態のシーン遷移自動クリア

**Files:**
- Modify: `Assets/Scripts/MoveModeCoordinator.cs`
- Modify: `Assets/Scripts/Tutorial/TutorialHintService.cs`

**Interfaces:**
- Consumes: 既存の `MoveModeCoordinator.Clear()`、`TutorialHintService.ClearRuntimeState()`
- Produces: Play 開始時およびシーンアンロード時に上記クリアが自動実行される。`GameManager` からの手動呼び出しは不要になる（削除は Task 5）。

- [ ] **Step 1: 両クラスに自動クリアのブートストラップを追加**

`UnityEngine.SceneManagement` を使用し、各クラスに次を追加する（`OnSceneUnloaded` の中身はクラスごとに `Clear()` / `ClearRuntimeState()`）:

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
static void Bootstrap()
{
    Clear(); // TutorialHintService は ClearRuntimeState()
    SceneManager.sceneUnloaded -= OnSceneUnloaded;
    SceneManager.sceneUnloaded += OnSceneUnloaded;
}

static void OnSceneUnloaded(Scene _) => Clear(); // 同上
```

`TutorialHintService` は runtime 状態（キュー・表示中フラグ）のみ対象。既読 PlayerPrefs には触れない（従来どおり）。

- [ ] **Step 2: コンパイル確認**

Console にエラーが無いこと。

- [ ] **Step 3: Commit**

```bash
git add Assets/Scripts/MoveModeCoordinator.cs Assets/Scripts/Tutorial/TutorialHintService.cs
git commit -m "refactor: auto-clear static state on scene transitions"
```

---

### Task 5: GameManager のシングルトン移行と遷移配線

**Files:**
- Modify: `Assets/Scripts/GameManager.cs`

**Interfaces:**
- Consumes: `Singleton<T>`（Task 3）、`GameFlow`（Task 2）、Task 4 の自動クリア
- Produces: `GameManager : Singleton<GameManager>`；`public void ReturnToStageSelect()`；`RetryGame()` は `GameFlow.RetryCurrentStage()` に委譲

- [ ] **Step 1: `GameManager` を移行・配線**

1. クラス宣言を `: Singleton<GameManager>` に変更し、既存 `Instance` 宣言と `Awake` の重複ガード/`Instance = this;` を削除。残る `CacheInitialValues();` は `protected override void OnSingletonAwake()` に移す。
2. `RetryGame()` の本体を `GameFlow.RetryCurrentStage();` に置き換える（`Time.timeScale` 設定は `GameFlow` 側が行うため削除）。
3. `ReturnToStageSelect()` を新設し `GameFlow.ReturnToStageSelect();` を呼ぶ。
4. `InitializeGame()` から `MoveModeCoordinator.Clear();` と `TutorialHintService.ClearRuntimeState();` の呼び出しを削除（Task 4 で自動化済み）。
5. `ExitGame()` は現状維持。`CacheInitialValues()` の内容も現状維持。
6. `SceneManager` を直接使わなくなるため、不要になった `using UnityEngine.SceneManagement;` を削除する。

- [ ] **Step 2: コンパイル確認**

Console にエラーが無いこと。

- [ ] **Step 3: Commit**

```bash
git add Assets/Scripts/GameManager.cs
git commit -m "refactor: migrate GameManager to Singleton and delegate transitions to GameFlow"
```

---

### Task 6: StageSelectScreen

**Files:**
- Create: `Assets/Scripts/Stages/StageSelectScreen.cs`

**Interfaces:**
- Consumes: `StageCatalog`（Task 1）、`GameFlow.LoadStage(StageAsset)`（Task 2）
- Produces: `StageSelectScreen : MonoBehaviour`（`StageCatalog` からボタンを生成）

- [ ] **Step 1: `StageSelectScreen` を作成**

`[SerializeField] private StageCatalog catalog;`、`[SerializeField] private Transform buttonContainer;`、`[SerializeField] private Button stageButtonPrefab;`（`using UnityEngine.UI;`）。

`Start()` で:
- `catalog` / `buttonContainer` / `stageButtonPrefab` のいずれかが null なら `Debug.LogError`（Inspector 確認を促す）して `return`。
- `catalog.stages` をループし、各 `stage` について `stageButtonPrefab` を `buttonContainer` 下に `Instantiate`。ボタンのラベル（子の `TMP_Text` があれば `stage.displayName`）を設定し、`onClick` で `GameFlow.LoadStage(stage)` を呼ぶ（ループ変数のクロージャ捕捉に注意し、ローカルにコピーしてから登録）。

- [ ] **Step 2: コンパイル確認**

Console にエラーが無いこと。

- [ ] **Step 3: Commit**

```bash
git add Assets/Scripts/Stages/StageSelectScreen.cs
git commit -m "feat: add StageSelectScreen that builds buttons from StageCatalog"
```

---

### Task 7: Unity Editor 配線と動線検証（手動 / UnityMCP）

このタスクはコード編集ではなく **Unity Editor 上の操作**（シーン・アセット・Build Settings）。UnityMCP が接続できればそれ経由、できなければ利用者が Editor で実施する。各値は下記のとおり。

**Files（Editor が生成する想定）:**
- Rename: `Assets/Scenes/SampleScene.unity` → `Assets/Scenes/Stage01.unity`
- Create: `Assets/Scenes/StageSelect.unity`
- Create: `StageAsset`（Stage01）/ `StageCatalog` のアセット（例: `Assets/Resources/Stages/` 下）

- [ ] **Step 1: シーンのリネームと Build Settings 登録**

`SampleScene` を `Stage01` にリネーム。Build Settings に `StageSelect`（index 0＝起動シーン）と `Stage01` を登録。リネームに伴い **`"SampleScene"` を参照する2箇所を更新**する: `ProjectSettings/EditorBuildSettings.asset`（パス）と `ProjectSettings/ProjectSettings.asset` の `templateDefaultScene`（`Assets/Scenes/SampleScene.unity`）。更新後 `grep -rn "SampleScene"` で残参照が無いことを確認。

（リネームを避けたい場合は代替として、`SampleScene.unity` のまま `StageAsset.sceneName = "SampleScene"` とする。その場合本 Step のリネーム・参照更新は不要。）

- [ ] **Step 2: ステージアセットの作成**

`StageAsset`（`stageId="stage01"`, `displayName="Stage 01"`, `sceneName="Stage01"`）を作成。`StageCatalog` を作成し `stages=[Stage01 の StageAsset]`。

- [ ] **Step 3: StageSelect シーンの構築**

`StageSelect.unity` に Canvas + EventSystem を置き、`StageSelectScreen` をアタッチ。`catalog`・`buttonContainer`・`stageButtonPrefab`（ラベルに子 `TMP_Text` を持つ Button プレハブ）を割り当てる。

- [ ] **Step 4: 結果パネルへの「セレクトへ戻る」配線**

`Stage01` の GameOver / GameClear パネルに「セレクトへ戻る」ボタンを追加し、`onClick` を `GameManager.ReturnToStageSelect()` に配線。

- [ ] **Step 5: Play モード動線チェックリスト（機能検証）**

1. StageSelect から起動 → ボタンで Stage01 をロードしプレイできる。
2. 一時停止を挟む遷移でも固まらない（クリア/ゲームオーバーで timeScale=0 の後、リトライ/セレクトへ戻るが効く）。【Review Focus: timeScale】
3. セレクト↔ステージを往復しても Instance 死に参照・ヒント不表示・二重購入が起きない。【Review Focus: Instance / sceneUnloaded】
4. StageSelect を経ずに Stage01 を直接 Play → リトライがアクティブシーン再ロードにフォールバックし Warning が出る。【Review Focus: CurrentStage null】
5. `catalog` 未割当や `stages` 空で起動 → Error ログのみでクラッシュしない。【Review Focus: catalog null/空】
6. Console にコンパイル・実行時エラーが無い。

- [ ] **Step 6: Commit**

```bash
git add Assets/Scenes Assets/Resources ProjectSettings/EditorBuildSettings.asset
git commit -m "feat: add StageSelect scene, stage assets, and return-to-select wiring"
```

---

## 自己レビュー結果

- **Spec coverage**: データモデル=Task1 / GameFlow=Task2 / Singleton基底=Task3 / 静的自動クリア=Task4 / GameManager変更=Task5 / StageSelectScreen=Task6 / シーン・アセット・Build Settings・結果パネル配線・検証=Task7。P1-4（初期値キャッシュ据え置き）は Task5 で現状維持と明記。漏れなし。
- **Review Focus**: 5項目すべて Task7-Step5 の該当チェックに割付済み。自動テスト基盤が無いため検証は Play モード手動（spec 準拠）。
- **型整合**: `GameFlow.LoadStage(StageAsset)`、`StageCatalog.GetNext(StageAsset)`、`Singleton<T>.Instance`、`GameManager.ReturnToStageSelect()` は各所で一貫。
- **比例**: 計画は spec と同程度の長さ。コード塊は決定事項（Singleton 基底・GameFlow 仕様・移行の対応表）に限定し、機械的な本体は記述していない。
