# リファクタリング候補リスト

ステージセレクト画面の実装に先立ち、開発をスムーズにするためコードベース全体（約5,100行 / 60ファイル）を精査した結果。
優先度は **ステージセレクト実装への効き目** で付けている。

- 調査日: 2026-11-19
- 目的: ステージセレクト実装前の地ならし
- 分類: P1=ステージセレクトの前提 / P2=重複・責務整理 / P3=品質・衛生

## 全体所感

責務分離（AttackController 分離、`IDefender`/`IStatusProvider` 等のインターフェース）、null チェック規約の順守、静的状態のリセット処理など、良い設計判断が多い。一方で **「単一シーン前提」が随所に埋め込まれている** 点がステージセレクト導入時に最も引っかかる。

---

## P1 — ステージセレクトの前提になる箇所（最優先）

### 1. シーンをまたぐ「選択ステージ」情報の受け皿が無い
各シーンが `EnemySpawner.level`（`LevelAsset`）、`ScoreBoard.hp`、`Money.money` を **Inspector に直書き**。「ステージを選ぶ → ゲームシーンでそのステージを読む」には、シーン間でステージ選択を運ぶ仕組み（`static` な `GameSession` / `DontDestroyOnLoad` なコンテキスト、または `LevelAsset` カタログ＋選択インデックス）が必要。現状これが完全に欠けており、ステージセレクト実装の土台になる。

### 2. シングルトンのライフサイクルが scene-load に弱い
`GameManager` / `FusionManager` / `TowerActionPanel` / `TowerSelectPanel` / `StatusPanel` が `Instance` を持つが、
- `TowerActionPanel`・`TowerSelectPanel` は `Awake` で **ガードなしの `Instance = this`**
- どれも `OnDestroy` で `Instance` を **クリアしていない**（シーン遷移後に破棄済みオブジェクトを指す恐れ）

シーンを何度も行き来するようになると事故源になる。`Singleton<T>` 基底にまとめるか、クリア処理を統一したい。

### 3. 静的状態のリセットが「手動呼び出し頼み」で散在
`MoveModeCoordinator.Clear()` と `TutorialHintService.ClearRuntimeState()` は `GameManager.InitializeGame()` が手で呼ぶ前提。一方 `RouteRegistry` は `[RuntimeInitializeOnLoadMethod]` で自動クリア。方式が割れている。シーン遷移が増えると「クリア呼び忘れ」が起きやすいので、`RouteRegistry` 方式（自動クリア）に揃えるのが安全。

### 4. `GameManager` が「初期値のキャッシュ」までやっている
初期 HP／所持金をシーン上の `ScoreBoard`/`Money` から `CacheInitialValues()` で拾っている。ステージごとに初期値を変えるなら初期値はステージデータ（1番）から来るべきで、この責務を分離するとステージ対応が素直になる。また「ステージセレクトへ戻る」メソッドが現状無い（`RetryGame`/`ExitGame` のみ）。

---

## P2 — 重複・責務の整理（見通し改善）

### 5. マウス入力 & `IsPointerOverUI()` の重複
`HeroController` と `GuardianTowerControllerBase` に `IsPointerOverUI()` が丸ごと重複。さらに「移動先クリック取得（`ScreenToWorldPoint` ＋ UI判定）」のロジックもほぼ同一。共通ヘルパ（例: `PointerInputUtils`）へ抽出できる。

### 6. `FindAnyObjectByType<Money>()` / `<ScoreBoard>()` の多発
`TowerController`・`EnemyController`・`TowerSelectPanel`・`EnemySpawner` が各自で `Find`。毎回の検索はコストもありシーン依存も強い。`GameManager` 経由の参照提供（またはサービスロケータ）に集約すると P1-1/2 とも噛み合う。

### 7. HP バー更新ロジックの重複
`HeroController`／`GuardianController`／`EnemyController` が同じ `ratio = currentHp/maxHp → healthBar.SetRatio()` を各自実装。Hero と Guardian は「`IDefender` な近接ユニット」として `enemiesInRange`・`EngageDefender`・`maxConcurrentTargets` 周りも似ており、共通基底 or コンポーネント化の余地あり。

### 8. Animator パラメータ名の扱いがバラバラ
`HeroController` は `AnimatorParams` 定数クラス、`GuardianController`/`EnemyController` は `"isWalking"`・`"Die"` を文字列直書き。規約を一つに統一したい。

### 9. ゴール到達ダメージのハードコード
`EnemyController` が `scoreBoard?.CalcHp(10)` と **リテラル10** を渡している。敵ごとに基地ダメージを変えられるよう `EnemyData` 由来にするのが自然（ステージ難易度設計にも効く）。

---

## P3 — 細かな品質・プロジェクト衛生

- **10.** フィールドの公開範囲が混在（`ScoreBoard.hp`・`Money.money`・`TowerController.projectilePrefab/firePoint/levelIndex` が public）。`[SerializeField] private` へ寄せる。
- **11.** `TowerController.PlayAttackAnimation()` は private かつ未使用のデッドコードの疑い。
- **12.** 名前空間が `TD.Spawning` のみで他は全部グローバル。将来の規模拡大に向け `TD.*` へ統一（ただし大きめの機械的変更）。
- **13.** `TowerActionPanel` のスキルボタンが `skill1/2/3` の個別フィールド＋`SkillCount=3` 固定。配列ドリブン化で拡張性は上がるが UI 配線が絡むので優先度低。
- **14.** リポジトリ直下に `mono_crash.mem.*.blob`（10MB×7）、`Assets/_Recovery/` のシーン群。掃除候補（gitignore 済みなら実害は小）。

---

## 提案する進め方

ステージセレクト直結の **P1（特に 1〜4）を先に片付ける** のが後続実装を一番スムーズにする。P1 は互いに関連するので「**ステージデータ駆動＋シーン遷移基盤**」として一つの設計にまとめるのが良い。

- **A.** P1 をひとまとめに「ステージ/シーン遷移リファクタリング」として設計着手（brainstorming → spec）【推奨】
- **B.** まず P2 の重複解消（6・5・7）など低リスクな整理から着手
- **C.** 優先度を相談してから着手

未着手。優先度が決まり次第、該当項目の設計／実装に進む。
