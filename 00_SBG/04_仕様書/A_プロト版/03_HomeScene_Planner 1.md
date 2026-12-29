# ホーム画面（HomeScene）要約

## 1. この画面の役割
- ホーム画面。キャラクター表示、通貨ステータス表示、各機能への入口、セーブ・ミッション・設定への入口を持つ。
- 共通システム画面（`SystemScene`）の上に重ねて読み込む。
- 下部タブで他のシーンへ移るときは、この画面を閉じる（アンロードする）。
- ゲーム終了まで常駐しない。他の機能シーンから戻るときは再読み込みする。
- `HomeMenuScene` / `SaveScene` / `MissionScene` を開くときは、`HomeScene` は閉じない。

## 2. 画面の配置と動き

| 位置 | 要素 | 動き |
|---|---|---|
| 左上 | メインミッション | 現在進めているゲームプレイシーンへ遷移する |
| 右上（左端） | ステータスボタン | 通貨ステータスパネルを開閉する。開いている間は × アイコンになる |
| 右上（左から2番目） | 全画面アイコン | 背景・キャラクター・セリフ吹き出し以外の UI を非表示にする。背景（キャラと吹き出し以外の部分）をタップすると再表示する |
| 右上（左から3番目） | ホーム設定アイコン | 背景画像を切り替える。通常は「家＋唇」アイコン。ランダム背景モード時は「ランダム背景アイコン」に変わる |
| 右上（右端） | ハンバーガーメニュー | `HomeMenuScene` を重ねて開く。閉じ方は `HomeMenuScene` の仕様で定義する |
| ステータスボタン直下 | ステータスパネル | 搾精・資金・武器製造券・超ドリンクを表示する |
| 中央 | キャラクター立ち絵 | タップで `SE_Click` を再生し、セリフ吹き出しを表示する |
| キャラクター右横 | セリフ吹き出し | キャラクターホーム時などに表示。15 秒で自動的に消える。ボイスはなし |
| 左側 | 左三角ボタン | 前のキャラクター画像へ切り替える |
| 右側 | 右三角ボタン | 次のキャラクター画像へ切り替える |
| 左下 | Tips エリア | 5 秒ごとにランダムな Tips に切り替える |
| 右下 | セーブボタン | `SaveScene` を重ねて開く |
| 右下 | ミッションボタン | `MissionScene` を重ねて開く |
| 下部 | タブメニュー | 各機能シーンへ遷移する |

## 3. 各機能の仕様

### キャラクター表示
- 初期表示は `CharacterImageNames` の先頭画像。
- 左右の三角ボタンで前後の画像に切り替える。先頭より前は末尾、末尾より後は先頭に戻る（ループする）。
- 同じキャラクターでも衣服が違う場合は、別の画像ファイル名としてリストに含める。
- キャラクター画像をタップすると `SE_Click` を再生し、セリフ吹き出しを表示する。
- すでに吹き出しが表示されている場合は、セリフ文字列を更新する。
- 画像が見つからない場合は Unity のエラーログを出す。代わりの画像（フォールバック）は用意しない。

### セリフ吹き出し
- 表示位置はキャラクターの右横。
- 表示する文字列は `DialogueTexts` からランダムに選ぶ。
- 15 秒経過で自動的に消える。
- ボイスは再生しない。

### 背景表示
- 初期表示は `BackgroundImageNames` の先頭背景。
- ホーム設定アイコンをタップするたびに、次の背景へ切り替える。
- インデックスが `BackgroundImageNames.Count` に達すると「ランダム背景モード」になる。
- ランダム背景モードでは `BackgroundImageNames` からランダムに選んで表示し、切り替えのたびに新しいランダム背景を選ぶ。
- ランダム背景モード中にさらにタップすると、インデックスを 0 に戻し、先頭の背景から通常の順番切り替えを再開する。
- ランダム背景モード時はアイコンが「ランダム背景アイコン」に変わる。

### Tips 表示
- `TipsArea` に `TipTexts` からランダムに 1 つ選んで表示する。
- 5 秒ごとに別のテキストに切り替える。
- フェードイン・フェードアウトはしない。
- 直前に表示していたテキストと同じものは選ばない。

### ステータスパネル
- 初期状態は閉じている。
- `StatusButton` をタップすると開閉する。開いている間は `StatusButton` のアイコンが × に変わる。
- 閉じる操作は ×（`StatusButton` の再タップ）のみ。パネル外をタップしても閉じない。
- 開いている間も他の UI は表示され、操作できる。`StatusPanel` は他の UI をブロックしない。
- `StatusPanel` は `StatusButton` の直下に表示し、`StatusPointer` が `StatusButton` を指す。
- 表示項目は上から 搾精 / 資金 / 武器製造券 / 超ドリンク の 4 行。
- 各行は左に `Icon`、中央に `Label`、右に `Value` を表示する。
- 数値はゼロ埋めしない。桁区切りも入れない。
- 値は `HomeSceneData.Status` から取得し、シーン起動時に表示へ反映する。開閉時には再取得しない。
- 行間に区切り線を表示する。
- `StatusPanel` はシーンアンロード時に破棄されるため、再入場時は閉じた状態になる。

## 4. データ
- 使用するデータは `HomeSceneData` のみ。
- `HomeSceneData` は以下のリストとステータスを持つ。
  - `CharacterImageNames`：キャラクター画像ファイル名リスト
  - `BackgroundImageNames`：背景画像ファイル名リスト
  - `DialogueTexts`：セリフリスト
  - `TipTexts`：Tips テキストリスト
  - `Status`：通貨ステータス
- `Status` は `HomeSceneData` 内の `HomeStatusData` として持つ。
  - `MilkingPoint`：搾精
  - `Funds`：資金
  - `WeaponCraftTicket`：武器製造券
  - `SuperDrink`：超ドリンク
- `HomeScene` への遷移前に、`SceneController` の `PrepareSceneData()` で `SaveData` から `HomeSceneData.Status` に値をコピーする。
- このコピーは、キャラクター画像名などの表示データをセットするタイミングと同じ。
- `SaveData` のフィールド名は `SaveData` 側の仕様に従う。
- `HomeVisualData` / `HomeVisualSlot` は使わない。

## 5. タブメニュー
- `TabMenu` は Prefab 化し、他のシーンでも再利用する。
- `TabBar` は白い角丸背景。
- タブは下記の 6 つで、並び順は固定。
- 各タブは `Button` を持ち、子に `SelectFrame` / `Icon` / `Label` を持つ。
- `Icon` の下に `Label` を縦積みする。
- `SelectFrame` はタブ全体（アイコンとラベルを含む範囲）を覆うピンク塗りの画像で、タブの背面に置く。
- タブ全体の高さ・幅は Prefab 側で固定し、シーンごとに変更しない。

| タブ | 表示名 | アイコン |
|---|---|---|
| `HomeTab` | ホーム | 家アイコン |
| `CharacterTab` | キャラクター | 人物アイコン |
| `BrothelTab` | 娼館 | ハートアイコン |
| `GateTab` | ゲート | 扉アイコン |
| `GalleryTab` | 回想 | 本アイコン |
| `WeaponCraftTab` | 武器製造 | 剣アイコン |

### ハイライト仕様
- 選択中のタブだけ `SelectFrame` を表示（ピンク塗り）する。非選択時は非表示。
- ハイライトは `SelectFrame` の表示切り替えだけで行う。
- `Icon` / `Label` の色は選択状態にかかわらず変更しない。`Label` の文字色は黒固定。
- ハイライトは `TabMenuController` が現在のシーン名から判定し、該当タブだけ選択中にする。
- シーン名とタブの対応は `TabMenuController` 内で保持する。`SceneFlowTable` は参照しない。
- ハイライト切り替えはシーン読み込み直後に 1 回だけ行う。毎フレームの更新はしない。
- ピンク色は `TabMenuController` の設定値で持ち、コードに直書きしない。

### タブ遷移
- タブ選択時は `SceneFlowController` を介して遷移する。
- 遷移先は `SceneFlowTable` で定義し、`HomeScene` は遷移先を知らない。
- 遷移手順（遷移先の重ね読み込み、現在シーンのアンロード）は `00_SystemScene.md` 3.1 に準拠する。
- 同一タブ（ホーム）を選択した場合は何もしない。
- ホーム以外のタブを選ぶと `HomeScene` をアンロードする。

| タブ名 | 遷移先シーン |
|---|---|
| ホーム | `HomeScene` |
| キャラクター | `CharacterScene` |
| 娼館 | `BrothelScene` |
| ゲート | `GateScene` |
| 回想 | `GalleryScene` |
| 武器製造 | `WeaponCraftMenuScene` |

## 6. サウンド
- BGM は `SystemScene` / `AudioManager` で制御するため、`HomeScene` では制御しない。
- SE は、ボタンタップ・キャラクタータップ・ステータスパネル開閉・タブ選択時に `SE_Click` を使う。
- ボイスはなし。

## 7. 起動・終了時
### 起動
- 想定遷移フローは `SystemScene` → `StartScene` → `HomeScene`。
- `HomeScene` 読み込み時に `HomeSceneData` からデータを読み込んで表示する。
- 初期表示は `CharacterImageNames` の先頭画像、`BackgroundImageNames` の先頭背景。
- `TipsArea` に最初の Tips を表示し、5 秒ごとに切り替える。
- `StatusPanel` は閉じた状態で開始する。
- `HomeSceneData.Status` の値をステータスパネルにセットする。
- `TabMenuController` が `HomeTab` の `SelectFrame` を表示し、他のタブの `SelectFrame` を非表示にする。

### 終了
- 下部タブで他シーンに遷移する際に `HomeScene` をアンロードする。
- `HomeMenuScene` / `SaveScene` / `MissionScene` を開く際は `HomeScene` をアンロードしない。
- `HomeScene` はゲーム終了まで常駐しない。他機能シーンから戻る場合は再読み込みする。

## 8. 注意点
- `StatusPanel` は `HomeScene` 専用の GameObject とし、`PopupManager` は使わない。
- `StatusPanel` は他の UI をブロックしない。
- シーン遷移は `SceneFlowController` を介し、遷移先は `SceneFlowTable` で管理する。
- タブのハイライトは `SelectFrame` の表示切り替えのみで行い、`Icon` / `Label` の色は変えない。
