> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# よくある質問

## 現在のバージョンは？

**v3.1.0**（2026-11-24）です。v3.0.0 で 40 の SDK すべてが SDK プロトコル 4 に移行したため、どの SDK にも Copilot CLI 1.0.113 以降が必要です。詳細は [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md) をご覧ください。

## v2.x を使っています。どうアップグレードすればよいですか？

[v2 の破壊的変更ガイド](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md)に従ってください。このガイドの対象はコア SDK（Node.js、Python、Go、.NET）です。36 の追加 SDK は既存の API をそのまま使えますが、こちらも Copilot CLI 1.0.113 以降が必要です。

## GitHub Copilot のサブスクリプションは必要ですか？

はい。ただし、BYOK（Bring Your Own Key）を使う場合は不要です。BYOK では、サポートされている LLM プロバイダーの API キーを自分で構成することで、GitHub 認証なしで SDK を使用できます。通常の利用については、無料プランを含む [GitHub Copilot の料金](https://github.com/features/copilot#pricing)をご覧ください。

## 課金はどのように行われますか？

Copilot CLI と同じく、各プロンプトがプレミアムリクエストのクォータにカウントされます。[Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests) をご覧ください。

## Copilot CLI を別途インストールする必要がありますか？

SDK によって異なります。

- **Node.js**：不要です。ランタイムはオプションの `@microsoft/copilot-sdk-<platform>` パッケージから提供されます。
- **.NET**：不要です。パッケージがビルド時に CLI をダウンロードします。
- **Python、Go、その他の 36 の SDK**：Copilot CLI 1.0.113 以降をインストールするか、`COPILOT_CLI_PATH` を設定してください。

Python パッケージは、バージョンが固定されたランタイムをダウンロードすることもできます（`python -m copilot download-runtime --in-process`）。Go SDK は `PATH` から CLI を探さないため、`COPILOT_CLI_PATH` を設定するか、`go tool bundler` で CLI を埋め込んでください。Rust SDK では常に `cli_path` オプションが必要です。

## クライアントモードとは何ですか？

v3 以降、すべてのクライアントでモードを明示的に指定する必要があります。CLI と同様のツールと既定値を使う場合は `coding-agent`、各機能を明示的に有効にするマルチユーザーサービスでは `empty` を指定します。

## 既定で有効になっているツールは？

`coding-agent` モードでは、すべての組み込みツールが有効です（`--allow-all` に相当）。これには、ファイルシステム操作、Git 操作、Web リクエストが含まれます。利用できるツールは、グループ化された `tools` セッションオプションで選択できます。`empty` モードでは、各機能をご自身で有効にします。

## カスタムエージェント、スキル、ツールは使えますか？

はい。40 の SDK すべてがカスタムツールをサポートしており、セッションごとにカスタムエージェントとスキルを構成できます。

## どのモデルがサポートされていますか？

Copilot CLI で利用できるすべてのモデルと、BYOK で構成したモデルです。SDK は利用可能なモデルを実行時に一覧表示できます（例：Node.js の `client.listModels()`）。

## 公式 SDK との関係は？

これは [github/copilot-sdk](https://github.com/github/copilot-sdk)（Microsoft Copilot SDK）の**コミュニティフォーク**で、対応言語を 4 から 40 に拡張しています。v3.1.0 は Microsoft Copilot SDK 2.0.3-preview.0 と同期しており、新機能は 40 の SDK すべてに移植されます。

## 問題を報告するには？

[GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues) で Issue を作成してください。
