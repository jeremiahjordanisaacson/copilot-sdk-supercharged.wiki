> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

**copilot-sdk-supercharged** の公式 Wiki へようこそ。40 言語、1 つの SDK、あらゆるアプリにエージェントを。

> **世界中の 100,000 人以上の開発者に信頼され、その数は日々増え続けています。**

**最新リリース：[v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1)（2026-11-24）。** すべての SDK は v3.0.0 で導入された SDK プロトコル 4 を使用し、Copilot CLI 1.0.113 以降が必要です。

## これは何ですか？

GitHub Copilot SDK は、Copilot CLI を支えているのと同じエンジン（本番環境で実績のあるエージェントランタイム）を、プログラムから呼び出せるようにします。エージェントの動作を定義すれば、計画、ツールの呼び出し、ファイルの編集などは Copilot が処理します。この **Supercharged** エディションは、公式 SDK の対応言語を 4 から **40** に拡張しています。

## v3.1.1 の変更点

- **Erlang と Elixir**：どちらの SDK も、実際の Copilot CLI とのハンドシェイクを完了できるようになりました（Elixir では、これまで最初のリクエストがハングしていました）。Erlang は SDK プロトコル 4 のアクセス許可処理にも対応し、新しい `on_exit_plan_mode_request` オプションが追加されました。
- **インストール手順**：各 SDK の README のインストール手順を修正しました（たとえば Java の手順では、バージョン 3.1.1 を使用するようになりました）。

## v3.1.0 の新機能

- **MCP シークレットストア**（試験的）：`mcp.secrets.save`、`delete`、`deleteServer`。
- **プラグイン拡張機能の承認**（試験的）：`permissions.extensionApprovals.grant`、`list`、`revoke`。
- **ask-user への画像による回答**：リクエストに `imageAttachmentConstraints` が含まれ、ハンドラーは base64 の画像を `attachments` で返せます。
- **ask-user の対応 SDK を拡大**：さらに 18 の SDK が `userInput.request` に応答するようになりました。
- **エリシテーションのメタデータ**：ハンドラーが `requestId` と `_meta` を受け取ります（コア SDK と、Kotlin、Groovy、Erlang、R、Shell、Solidity）。

2 つの試験的機能には Copilot CLI 1.0.116 以降が必要です。コア SDK のランタイムは引き続き 1.0.113 に固定されています。詳細は [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md) をご覧ください。

## クイックスタート

- [はじめに](ja-Getting-Started)：Node.js、Python、Go、.NET で最初のアプリを作成
- [インストール](ja-Installation)：全 40 言語のインストールコマンド
- [よくある質問](ja-FAQ)
- [GitHub リポジトリ](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

英語の完全なドキュメントは [Home](Home) をご覧ください。
