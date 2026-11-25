> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# Häufig gestellte Fragen

## Welche Version ist aktuell?

**v3.1.1** (2026-11-24). Mit v3.0.0 wurden alle 40 SDKs auf das SDK-Protokoll 4 umgestellt, daher benötigt jedes SDK Copilot CLI 1.0.113 oder neuer. Details finden Sie im [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Ich nutze v2.x. Wie aktualisiere ich?

Folgen Sie dem [Leitfaden zu den Breaking Changes in v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md). Er gilt für die Kern-SDKs (Node.js, Python, Go, .NET). Die 36 weiteren SDKs behalten ihre bisherige API, benötigen aber ebenfalls Copilot CLI 1.0.113 oder neuer.

## Brauche ich ein GitHub Copilot-Abonnement?

Ja, es sei denn, Sie verwenden BYOK (Bring Your Own Key). Mit BYOK können Sie das SDK ohne GitHub-Authentifizierung nutzen, indem Sie eigene API-Schlüssel unterstützter LLM-Anbieter konfigurieren. Für die normale Nutzung finden Sie alles Weitere unter [GitHub Copilot-Preise](https://github.com/features/copilot#pricing); dort gibt es auch einen kostenlosen Tarif.

## Wie funktioniert die Abrechnung?

Wie bei Copilot CLI zählt jeder Prompt zu Ihrem Kontingent an Premium-Anfragen. Siehe [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

## Muss ich die Copilot CLI separat installieren?

Das hängt vom SDK ab:

- **Node.js**: Nein. Die Laufzeitumgebung kommt aus einem optionalen `@microsoft/copilot-sdk-<platform>`-Paket.
- **.NET**: Nein. Das Paket lädt die CLI beim Build herunter.
- **Python, Go und die übrigen 36 SDKs**: Installieren Sie Copilot CLI 1.0.113 oder neuer, oder setzen Sie `COPILOT_CLI_PATH`.

Python-Pakete können außerdem eine fest vorgegebene Laufzeitumgebung herunterladen (`python -m copilot download-runtime --in-process`). Das Go SDK sucht nicht im `PATH`: Setzen Sie `COPILOT_CLI_PATH`, oder betten Sie die CLI mit `go tool bundler` ein. Das Rust SDK benötigt immer die Option `cli_path`.

## Was ist der Client-Modus?

Seit v3 braucht jeder Client einen expliziten Modus: `coding-agent` für CLI-ähnliche Tools und Standardeinstellungen oder `empty` für Mehrbenutzerdienste, die jede Fähigkeit explizit aktivieren.

## Welche Tools sind standardmäßig aktiviert?

Im Modus `coding-agent` sind alle integrierten Tools aktiviert (entspricht `--allow-all`), darunter Dateisystem- und Git-Operationen sowie Webanfragen. Über die gruppierten `tools`-Sitzungsoptionen legen Sie fest, welche Tools verfügbar sind. Im Modus `empty` aktivieren Sie jede Fähigkeit selbst.

## Kann ich eigene Agenten, Skills oder Tools verwenden?

Ja. Alle 40 SDKs unterstützen eigene Tools, und Sie können pro Sitzung eigene Agenten und Skills konfigurieren.

## Welche Modelle werden unterstützt?

Alle Modelle, die über Copilot CLI verfügbar sind, sowie Modelle, die Sie per BYOK konfigurieren. Das SDK kann die verfügbaren Modelle zur Laufzeit auflisten (zum Beispiel mit `client.listModels()` in Node.js).

## Wie ist die Beziehung zum offiziellen SDK?

Dies ist ein **Community-Fork** von [github/copilot-sdk](https://github.com/github/copilot-sdk) (Microsoft Copilot SDK), der es von 4 auf 40 Sprachen erweitert. v3.1.0 ist mit Microsoft Copilot SDK 2.0.3-preview.0 synchronisiert, und neue Funktionen werden in alle 40 SDKs portiert.

## Wie melde ich Probleme?

Erstellen Sie ein Issue unter [GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues).
