# WinScript 日本語版（非公式フォーク）

[flick9000/winscript](https://github.com/flick9000/winscript) のデスクトップ版を日本語化した、個人用の改変版です。本家の公式な日本語版ではありません。

英語の原文は [README.en.md](README.en.md) にあります。

WinScriptは、Windowsを使いやすく調整するための軽量なツールです。不要なアプリの削除、テレメトリの無効化、パフォーマンスの改善、アプリの一括導入などができます。

![アプリの画面（本家の英語版）](/shared/public/winscript.webp)

## 本家との違い

元にした版: v3.2.0（コミット `d465994`）

| 変更日 | 変更点 |
|---|---|
| 2026-12-28 | 日本語の翻訳を追加 |
| 2026-12-28 | 確認ダイアログ、プリセット名、Microsoftアプリ名を翻訳の対象に追加 |
| 2026-12-28 | 実際の削除対象と食い違っていたアプリの表示名3件を修正 |
| 2026-12-29 | 起動時の更新確認を停止 |
| 2026-12-29 | READMEを日本語化 |

- 生成されるPowerShellスクリプトは変更していません。実行中のターミナル表示は英語です。
- Web版とドキュメントサイトは日本語化していません。
- 更新の案内は表示されません。新しい版は[本家のリリース](https://github.com/flick9000/winscript/releases)で確認してください。

## 使う前の注意

- 「スクリプトの実行」を押すと、Windowsの設定が実際に変わります。アプリやファイルが削除される項目や、セキュリティが低下する項目もあります。
- 必要なファイルをバックアップし、復元ポイントを作成してから実行してください。
- 内容が分からない項目は選ばないでください。

## 主な機能

### 🧹 不要機能の削除

プリインストールされた不要なアプリや構成要素をWindowsから削除します。Microsoft Store、OneDrive、Copilot、Edgeの削除、ウィジェット、Recall、コンシューマ向け機能の無効化などができます。

### 🔒 プライバシー

アプリによるデータやデバイスへのアクセスを制限し、テーマやパスワードの同期を無効にします。Windows、Office、検索などのMicrosoftのテレメトリに加え、Adobe、VS Code、NVIDIAなど他社製ソフトのデータ収集も対象です。

### ⚡ パフォーマンス

「究極のパフォーマンス」電源プランの有効化、マウスの入力遅延の軽減、Superfetchとストレージセンサの無効化、Windows DefenderのCPU使用率の調整、サービスの起動設定の変更などができます。

### 📦 アプリの導入

ブラウザ、ユーティリティ、開発ツール、メディアプレーヤーなどの一覧から選び、まとめて導入できます。パッケージマネージャは、ChocolateyとWingetから選べます。

### 💿 無人セットアップ

Windowsのインストールを自動化する _autounattend.xml_ を作成します。Windows 11のハードウェア要件の回避、ローカルアカウントの作成、初期設定（OOBE）の画面や更新の省略、セットアップ後のWinScriptの設定の自動実行に対応しています。

## 使い方

### このフォーク（日本語版）

ビルド済みのファイルは配布していません。次の「ビルド手順」で `WinScript.exe` を作成し、起動してください。起動には管理者権限が必要です。

設定ファイルを読み込んで起動する場合は、`-i` を付けます。

```powershell
.\WinScript.exe -i "C:\path\to\config.json"
```

### 本家の英語版

次のコマンドで実行、導入されるのは**本家の英語版**です。このフォークの日本語版ではありません。

```powershell
irm "https://winscript.cc/irm" | iex
winget install winscript
```

本家の版とこのフォークは識別子が同じため、両方を使うと言語などの設定を共有します。

## ビルド手順

必要なもの:

- Node.js 22.23.4以上
- Rust（最新の安定版、MSVC版）
- Microsoft C++ Build Tools（「C++によるデスクトップ開発」を選択）
- WebView2（Windows 11には標準で入っています）

```powershell
git clone -c core.autocrlf=false https://github.com/taketake5656/winscript.git
cd winscript\desktop
npm ci
cd ..\shared
npm ci
cd ..\desktop
npm run tauri build -- --no-bundle
```

`desktop\src-tauri\target\release\WinScript.exe` ができます。作成するのはポータブル版だけです。

## コード署名

本家の版は、[SignPath.io](https://about.signpath.io) と [SignPath Foundation](https://signpath.org) の提供によりコード署名されています。**この署名は、このフォークには適用されません。** ビルドした `WinScript.exe` は未署名のため、起動時に「不明な発行元」と表示されます。

## 本家の支援と連絡先

- 本家を支援する場合は、[GitHub Sponsors](https://github.com/sponsors/flick9000) または [Ko-fi](https://ko-fi.com/flick9000) を利用してください。
- 日本語訳やこのフォークの不具合は、本家に問い合わせないでください。

## ライセンス

本家と同じGPL-3.0です。詳細は [LICENSE](LICENSE) を参照してください。元のWinScriptの著作権は、本家の作者と貢献者にあります。
