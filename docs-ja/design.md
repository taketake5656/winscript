# WinScript 日本語化フォーク 設計書

| 項目 | 内容 |
|---|---|
| 対象 | flick9000/winscript v3.2.0（コミット `d465994`、2026-12-20） |
| 作成日 | 2026-12-28 |
| 更新日 | 2026-12-31 |
| 状態 | 段階1から段階3を実装済み。Windowsでのビルドは成功。メインPCでの起動と画面の確認で問題なし。Sandboxでの確認（T4、T10）も合格し、確認項目はすべて完了 |
| ライセンス | GPL-3.0（本家と同じ） |

## 1. 目的と範囲

WinScriptのデスクトップ版を日本語で使えるようにする。自分用で、公開配布は目的にしない。

| 区分 | 内容 |
|---|---|
| 対象 | デスクトップ版の画面、確認ダイアログ、通知、README |
| 対象外 | Web版（`website/`）、ドキュメントサイト（`docs/`）、生成されるPowerShellスクリプト、機能の追加 |
| 未定 | 本家へのプルリクエスト（9章） |

## 2. 決定事項

| 番号 | 決定 | 理由 |
|---|---|---|
| D1 | 既存の多言語の仕組みに `ja` を追加する | 15言語がすでに同じ方法で動いている |
| D2 | ビルドは自分のWindows PCで行う | 本家のワークフローは作者の署名キーが前提 |
| D3 | ポータブル版だけを作る | 5.2を参照 |
| D4 | 起動時の更新確認を止める | 5.1を参照 |
| D5 | スクリプトの中身は訳さない | 5.3を参照 |
| D6 | READMEは日本語を既定にし、英語版は `README.en.md` に残す | フォークを開いたとき日本語で読める |
| D7 | アプリ名、識別子、バージョン番号は本家のまま | 本家の更新を取り込むときの衝突を減らす |
| D8 | 削除対象のMicrosoftアプリ名47件は日本語と英語を併記する | スタートメニューの表示と照合しやすい |
| D9 | 削除対象と食い違う表示名は、正しい名前に直す（5.4） | 意図しないアプリの削除を防ぐ |

## 3. 現状の仕組み

### 3.1 翻訳の流れ

1. `shared/i18n/locales/*.json` の1ファイルが1言語に対応する。
2. `desktop/src/pages/[locale]/index.astro` が全ファイルを読み、言語ごとのページ（`/ja` など）を作る。
3. `withFallback()` が英語に各言語を重ねる。訳がないキーは英語で表示される。
4. 画面は `t["キー"]`、通知は `window.t["キー"]` で文字列を取り出す。

### 3.2 起動時の言語選択

`main.ts` の `loadLocale()` は、保存済みの言語、OSの言語の順に見る。日本語Windowsの `ja-JP` は前半の `ja` で一致するため、**初回起動から自動で日本語になる**。以前に言語を手動で選んでいた場合は、その言語が優先される。

### 3.3 翻訳量

- `en.json` は293項目、約8,100文字。
- うち2項目（`nav.script.download`、`supportdialog.star`）は、共通部品とデスクトップ版では使われていない。他言語とそろえるため、これも訳す。
- 差し込み記号があるのは `notify.preset.desc` の `{preset}` だけ。

### 3.4 翻訳の仕組みを通らない英語

| 場所 | 内容 | 対応 |
|---|---|---|
| `main.ts` 復元ポイントの確認 | "Do you want to create a restore point?" | 翻訳キーを追加 |
| `main.ts` OneDrive削除の確認 | ファイル削除の警告文 | 翻訳キーを追加 |
| `main.ts` 更新の確認（2か所） | "An update is available..." | 更新確認を止めるため対応しない |
| `tweaks.ts` プリセット適用の通知 | `{preset}` に basic / strict / extreme が入る | 翻訳キーを追加 |
| `Debloat.astro` Microsoftアプリ名 | "Phone Link"、"Sticky Notes" など47件 | 翻訳キーを追加 |
| `Debloat.astro` 他社アプリ名、`Install.astro` アプリ名 | "Spotify"、"Firefox" など | 製品名なので訳さない |
| 画像の `alt` 属性 | "Dropdown arrow" など | 画面に出ないので対応しない |

## 4. 変更内容

### 4.1 段階1: 日本語の追加

| ファイル | 変更 |
|---|---|
| `shared/i18n/locales/ja.json` | 新規。全項目を訳す |
| `shared/i18n/languages.ts` | `ja` の項目を追加（表示名「日本語」、`flagCode` は `1f1ef-1f1f5`） |
| `shared/public/icons/flags/ja.svg` | 新規。既存と同じ32×32で作る |
| `desktop/astro.config.mjs` | `locales` に `"ja"` を追加 |

### 4.2 段階2: 残った英語の対応

`en.json` と `ja.json` に次の54項目を追加し、コード側を `t[...]` または `window.t[...]` に置き換える。英語の値は、5.4の3件を除いて元の文言と同じ。他言語では、追加した項目は英語で表示される（従来と同じ）。

| 追加するキー | 用途 |
|---|---|
| `dialog.restorepoint.title` / `.desc` | 復元ポイントの確認 |
| `dialog.onedrive.title` / `.desc` | OneDrive削除の確認 |
| `presets.name.basic` / `.strict` / `.extreme` | 通知に入れるプリセット名 |
| `debloat.app.*` | Microsoftアプリ名（47件） |

確認ダイアログの「はい」「いいえ」ボタンはOS側の表示になる見込み。実機で確認し、英語なら `okLabel` と `cancelLabel` を指定する。

### 4.3 段階3: フォーク独自の変更

| ファイル | 変更 |
|---|---|
| `desktop/src/scripts/main.ts` | 起動時の `isInstalled();` の呼び出し1行を止める。関数は残す |
| `README.md` | 日本語版に差し替え |
| `README.en.md` | 本家のREADMEを移動 |

日本語READMEには次を必ず書く。

- 本家の改変版であること、変更点と変更日、GPL-3.0であること。
- `irm "https://winscript.cc/irm" | iex` と `winget install winscript` で入るのは**本家の英語版**であること。
- このフォークのビルド手順。
- 本家の署名（SignPath）はこのフォークには適用されないこと。

## 5. 注意が必要な点

### 5.1 更新確認

起動時に本家の `latest.json` を見に行き、新しい版があると英語で更新を勧める。インストーラ版で承諾すると本家の版に置き換わり、日本語が消える。ポータブル版で承諾した場合は、本家のダウンロードページが開く。いずれも不要なので、呼び出しを止める。

### 5.2 ポータブル版にする理由

- インストーラを作る設定では `createUpdaterArtifacts` が有効で、署名用の秘密鍵がないとビルドがエラーになる。`--no-bundle` ならこの工程を通らない。
- アプリ内の「インストール済みアプリの更新」は `winget upgrade --all` を実行する。インストーラ版にすると、本家のWinScriptとみなされて英語版に更新される可能性がある。

本家の版をインストール済みなら、混同を避けるため削除を勧める。識別子が同じなので、両方を使うと言語などの設定を共有する。

### 5.3 スクリプトを訳さない理由

「スクリプトの実行」は、画面上のコードを一時フォルダの `winscript.ps1` にBOMなしUTF-8で書き、Windows PowerShellで実行する。日本語WindowsのPowerShell 5.1はBOMなしのファイルをShift_JIS系として読むため、日本語が入ると文字化けし、構文エラーになることもある。現在のスクリプトはすべてASCII文字だけなので、この状態を保つ。

このため、実行中のターミナル表示は英語のまま残る。

### 5.4 本家の表示名の食い違い

`Debloat.astro` で、表示名と実際の削除対象が合わないものが3件あった。表示名だけを直し、削除対象（`appId`）は変えていない。英語の表示も直した。

| 本家の表示 | 削除対象 | 直した表示 |
|---|---|---|
| Microsoft Messaging | `*Microsoft.WindowsSoundRecorder*` | サウンド レコーダー（Sound Recorder） |
| Paint | `*Microsoft.MSPaint*` | ペイント 3D（Paint 3D） |
| Groove Music | `*Microsoft.ZuneMusic*` | メディア プレーヤー / Groove ミュージック（Media Player / Groove Music） |

- 通常のペイントは `Microsoft.Paint` なので、この項目では削除されない。
- `Microsoft.ZuneMusic` は、Windows 10ではGroove ミュージック、Windows 11ではメディア プレーヤーを指す。

## 6. 翻訳ルール

### 6.1 文体

- 見出しとボタンは短い体言止め。例: 「復元ポイントの作成」
- 説明文も体言止めを基本とし、句点は付けない。例: 「調整の適用前に復元ポイントを作成」
- 警告、確認、失敗の通知は、意味が明確になるよう文で書く。例: 「復元ポイントを作成しますか？」
- 「Disable ○○」は「○○の無効化」とする。スイッチのオンが「無効にする」を意味するため、「○○」だけに略さない。
- 注意書きは内容を落とさない。例: コア分離の「セキュリティは低下」、生体認証の「Windows Helloと指紋認証が使えなくなる」

### 6.2 伸ばし棒

IT用語の末尾の伸ばし棒は付けない。

| 区分 | 例 |
|---|---|
| 付けない | フォルダ、ブラウザ、ドライバ、エクスプローラ、ユーザ、コンピュータ、パッケージマネージャ、テレメトリ |
| 残す（取ると不自然な語） | メニュー、エラー、キー、コピー、タスクバー、プライバシー |

「エクスプローラ」など、Windowsの表示（エクスプローラー）と異なる語が出るが、このルールを優先する。

例外として、**削除対象のアプリ名はWindowsの表記に合わせ、伸ばし棒を残す**（サウンド レコーダー、3D ビューアー、メディア プレーヤー）。スタートメニューの表示と照合するための固有名であるため。

### 6.2.1 削除対象のアプリ名の書き方

- 日本語名があるもの: 「日本語名（英語名）」。例: 「付箋（Sticky Notes）」
- 英語名のまま使われるもの: 「英語名（日本語の説明）」。例: 「Clipchamp（動画編集）」

### 6.3 用語表

| 英語 | 訳語 |
|---|---|
| Tools | ツール |
| Debloat | 不要機能の削除 |
| Privacy | プライバシー |
| Telemetry | テレメトリ |
| Gaming | ゲーム |
| Performance | パフォーマンス |
| Miscellaneous | その他 |
| Browse Apps | アプリの導入 |
| Run Script | スクリプトの実行 |
| Tweak | 調整 |
| Disable / Remove | 無効化 / 削除 |
| Restore Point | 復元ポイント |
| Preset（Basic / Strict / Extreme） | プリセット（基本 / 強め / 最大） |
| Power Plan | 電源プラン |
| Context Menu | 右クリックメニュー |
| Delivery Optimization | 配信の最適化 |
| Metered Connection | 従量制課金接続 |
| Core Isolation | コア分離 |
| Fast Startup | 高速スタートアップ |
| Storage Sense | ストレージセンサ |
| Hibernation | 休止状態 |
| Sticky Keys | 固定キー機能 |
| On / Off | オン / オフ |

製品名と技術名（Copilot、OneDrive、BitLocker、Hyper-V、SysMain、DISM、SFC、DNS、IPv4）は訳さない。

## 7. ビルド環境と手順

### 7.1 必要なもの

| 種類 | 条件 |
|---|---|
| Node.js | 22.23.4以上（Astro 7.5.2の要件） |
| Rust | 最新の安定版、MSVC版（`stable-msvc`） |
| Microsoft C++ Build Tools | 「C++によるデスクトップ開発」を選択 |
| WebView2 | Windows 11には標準で入っている |

### 7.2 手順

```powershell
git clone -c core.autocrlf=false https://github.com/taketake5656/winscript.git
cd winscript
git remote add upstream https://github.com/flick9000/winscript.git

cd desktop; npm ci
cd ..\shared; npm ci
cd ..\desktop
npm run tauri build -- --no-bundle
```

成果物は `desktop\src-tauri\target\release\WinScript.exe`。署名がないため、起動時のUACでは「不明な発行元」と表示される。

日本語を含むパスに置いてRust側のビルドが失敗する場合は、出力先を英数字のパスに変えて切り分ける。

```powershell
$env:CARGO_TARGET_DIR = "C:\build\winscript"
```

## 8. 確認項目

| 番号 | 確認内容 | 環境 |
|---|---|---|
| T1 | `en.json` と `ja.json` のキーが一致する | PC |
| T2 | `{preset}` が残っている | PC |
| T3 | `npm run build` が成功し、`dist/ja/index.html` ができる | PC |
| T4 | 日本語Windowsの初回起動で日本語になる | Sandbox |
| T5 | 全10タブと通知に、対象外以外の英語が残っていない | PC（閲覧のみ） |
| T6 | 最小幅750pxで文字切れや重なりがない | PC（閲覧のみ） |
| T7 | 言語を英語に変えて再起動しても英語のまま。日本語に戻せる | PC（閲覧のみ） |
| T8 | 設定の書き出しと読み込みができる | PC |
| T9 | 更新の案内が出ない | PC |
| T10 | 影響の小さい項目を1つ選んで実行し、エラーが出ない | **Sandboxか仮想マシンのみ** |
| T11 | `.ps1` と `MockupCode.astro` にASCII以外の文字がない | PC |

## 9. 本家との関係

### 9.1 更新の取り込み

```powershell
git fetch upstream
git merge upstream/main
```

取り込み後は、`en.json` に増えた項目を `ja.json` に追加し、T1からT3とT11を行う。衝突しやすいのは `README.md`、`main.ts`、`languages.ts`、`astro.config.mjs`。READMEの変更は `README.en.md` に反映し、必要な部分だけ日本語版に移す。

### 9.2 プルリクエストに備えたコミットの分け方

1. 日本語の追加（4.1） … 提案できる
2. 残った英語の対応（4.2） … 提案できる
3. フォーク独自の変更（4.3） … 提案しない

提案する場合は、Web版の `website/astro.config.mjs` にも `"ja"` を追加する。

### 9.3 GitHubに上げないもの

`CLAUDE.md`、`chatlog/`、`docs-ja/1200_1.png`（画面の見本）、`docs-ja/winscript-ja.patch`（適用済みのパッチ）は手元だけに置く。本家の `.gitignore` は変えず、`.git/info/exclude` に追記する。この設計書（`docs-ja/design.md`）はGitHubに上げる。`docs/` は本家のドキュメントサイトなので使わない。

## 10. 作業の順番

| 順番 | 作業 | 完了の目安 |
|---|---|---|
| 1 | GitHubでフォークし、PCにクローン。文書を配置 | `CLAUDE.md` がgitの対象外になっている |
| 2 | 何も変えずに一度ビルド | `WinScript.exe` が起動する |
| 3 | 段階1: 日本語の追加 | T1からT4 |
| 4 | 段階2: 残った英語の対応 | T5からT8 |
| 5 | 段階3: 更新確認の停止、README | T9 |
| 6 | 最終確認 | T10、T11 |

## 11. 未決事項

| 番号 | 内容 | 推奨 |
|---|---|---|
| Q1 | 本家にプルリクエストを出すか | 自分で使って問題がないことを確かめてから決める |

## 12. 確認状況

| 番号 | 結果 |
|---|---|
| T1、T2、T3、T11 | 合格（2026-12-29、Windows） |
| T5からT9 | メインPCで起動して確認し、特に問題なし（2026-12-29） |
| T4 | 合格（2026-12-31、Windows Sandbox）。初回起動から日本語で表示された |
| T10 | 合格（2026-12-31、Windows Sandbox）。「ファイルの拡張子の表示」を実行し、拡張子が表示された |
| ポータブル版のビルド | 成功（2026-12-29）。日本語を含むパスのままで問題なし |

- T5で残った英字だけの表示は、他社アプリ名とDNSのサービス名のみ。
- `npm run format:check` は、Tauriが自動生成する `desktop/src-tauri/gen/schemas/` の4ファイルで警告になる。フォークの変更とは無関係なので整形しない。ほかのファイルに警告がなければ合格とする。
- 未確認: 5.2のwingetの動作、実際の削除動作。
