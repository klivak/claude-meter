# ⚡ ClaudeMeter

> [English](README.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Українська](README.uk.md) · **日本語** · [한국어](README.ko.md) · [简体中文](README.zh-CN.md)

**Windows と macOS に対応した、Claude AI の使用量をリアルタイムで表示するモニター。** サブスクリプションの上限を、タスクバーの通知領域やメニューバーからすぐに確認できます。

ClaudeMeter は超軽量な Rust 製アプリです。ブラウザーを開かなくても、5時間セッション、週間上限、Sonnet と Opus の利用枠を確認できます。

[プロジェクトサイト](https://klivak.github.io/claude-meter/) · [ダウンロード](https://github.com/klivak/claudemeter/releases/latest) · [ソースコード](https://github.com/klivak/claudemeter)

![ClaudeMeter のライトテーマのダッシュボード](screenshots/dashboard-light-v5.1.png)

## クイックスタート

1. [Claude Code](https://claude.ai/download) をインストールし、`claude` で一度ログインします。
2. [リリースページ](https://github.com/klivak/claudemeter/releases/latest)から ClaudeMeter をダウンロードします。
3. Windows では `claudemeter.exe` を起動します。macOS では `ClaudeMeter-macos-arm64.app.zip` を展開し、アプリを `/Applications` に移動します。
4. Windows の通知領域、または macOS のメニューバーにあるアイコンを確認します。

設定は不要です。プランは自動で検出され、すぐに監視が始まります。

## 機能

- 5時間セッション、週間、Sonnet、Opus、そして今後追加される項目の Claude 上限を表示。
- `~/.codex` のローカルログを読み取る Codex セクション（任意）。
- 動的なトレイアイコン：パーセント表示、リング、バー、円グラフから選択でき、使用率に応じて色が変わります。
- 最小・標準・詳細の3種類のダッシュボードレイアウトと、24時間・7日間・30日間の使用履歴。
- テーマ：自動、ライト、ダーク、ミッドナイト、サンセット。
- 細かく設定できる通知、自動起動、CSV/JSON エクスポート、フローティング表示のミニウィジェット。
- 40言語に対応した UI。

## プライバシーとログイン

ClaudeMeter がパスワードや API キーを求めることはありません。Claude Code がすでにローカルに保存している OAuth トークンを使用し、使用量データの取得のために `api.anthropic.com` にのみ接続します。テレメトリーは一切ありません。

トークンは `~/.claude/.credentials.json`、Windows の資格情報マネージャー、または macOS のキーチェーンから探します。これらの認証情報を書き換えることはありません。

## 対応プラットフォーム

| プラットフォーム | 推奨される配布形式 |
|---|---|
| Windows 10/11 | ポータブル版 `claudemeter.exe` |
| macOS 12+ (Apple Silicon) | `ClaudeMeter-macos-arm64.app.zip` |

ネイティブアプリなので、Electron、.NET、Java、Python、Node.js はいずれも含まれていません。一般的なメモリ使用量は 3–8 MB です。

## ダウンロードの検証

署名されていない Rust バイナリは、ウイルス対策ソフトのヒューリスティック検出で誤検知されることがあります。ダウンロードは必ず [GitHub Releases](https://github.com/klivak/claudemeter/releases/latest) から行い、SHA-256 の値を、バイナリと一緒に公開されている `.sha256` ファイルと照合してください。

```powershell
Get-FileHash .\claudemeter.exe -Algorithm SHA256
Get-Content .\claudemeter.exe.sha256
```

## ソースからビルド

```bash
git clone https://github.com/klivak/claudemeter.git
cd claudemeter
cargo build --release
```

macOS では `sh scripts/build-macos-app.sh` でアプリバンドルを作成できます。完全な技術ドキュメント、設定、FAQ は[英語版 README](README.md) をご覧ください。

## ライセンス

[MIT](LICENSE) – 個人利用・商用利用を問わず、自由に使用できます。

Claude は Anthropic の商標です。ChatGPT は OpenAI の商標です。ClaudeMeter は独立したオープンソースプロジェクトであり、これらの企業とは公式な関係はありません。
