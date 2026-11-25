> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

Willkommen im offiziellen Wiki von **copilot-sdk-supercharged**: 40 Sprachen, ein SDK, Agenten für jede Anwendung.

> **Über 100.000 Entwickler weltweit vertrauen darauf, und es werden täglich mehr.**

**Aktuelles Release: [v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1) (2026-11-24).** Alle SDKs nutzen das mit v3.0.0 eingeführte SDK-Protokoll 4 und benötigen Copilot CLI 1.0.113 oder neuer.

## Was ist das?

Das GitHub Copilot SDK stellt dieselbe Engine bereit, die auch Copilot CLI antreibt: eine produktionserprobte Agenten-Laufzeitumgebung, die Sie programmatisch aufrufen können. Sie legen das Verhalten des Agenten fest, und Copilot übernimmt Planung, Tool-Aufrufe, Dateiänderungen und vieles mehr. Diese **Supercharged**-Edition erweitert das offizielle SDK von 4 auf **40 Sprachen**.

## Neu in v3.1.1

- **Erlang und Elixir**: Beide SDKs schließen jetzt den Handshake mit einer echten Copilot CLI ab (in Elixir blieb bisher die erste Anfrage hängen). Erlang verarbeitet Berechtigungen außerdem nach SDK-Protokoll 4 und bietet die neue Option `on_exit_plan_mode_request`.
- **Installationsanleitungen**: Die Installationsschritte in den READMEs der SDKs wurden korrigiert; die Java-Anleitung verwendet jetzt zum Beispiel Version 3.1.1.

## Neu in v3.1.0

- **MCP-Secret-Store** (experimentell): `mcp.secrets.save`, `delete` und `deleteServer`.
- **Freigaben für Plugin-Erweiterungen** (experimentell): `permissions.extensionApprovals.grant`, `list` und `revoke`.
- **Bilder als Ask-User-Antworten**: Anfragen enthalten `imageAttachmentConstraints`, und Handler können mit Base64-Bildern in `attachments` antworten.
- **Ask-User in weiteren SDKs**: 18 zusätzliche SDKs beantworten jetzt `userInput.request`.
- **Elicitation-Metadaten**: Handler erhalten `requestId` und `_meta` (Kern-SDKs sowie Kotlin, Groovy, Erlang, R, Shell und Solidity).

Die beiden experimentellen Funktionen erfordern Copilot CLI 1.0.116 oder neuer; die Kern-SDKs legen die Laufzeitumgebung weiterhin auf Version 1.0.113 fest. Alle Details stehen im [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Schnellstart

- [Erste Schritte](de-Getting-Started): Ihre erste App mit Node.js, Python, Go oder .NET
- [Installation](de-Installation): Installationsbefehle für alle 40 Sprachen
- [Häufig gestellte Fragen](de-FAQ)
- [GitHub-Repository](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

Die vollständige Dokumentation auf Englisch finden Sie unter [Home](Home).
