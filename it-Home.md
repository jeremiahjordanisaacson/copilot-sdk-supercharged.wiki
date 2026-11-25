> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

Ti diamo il benvenuto nella wiki ufficiale di **copilot-sdk-supercharged**: 40 linguaggi, un solo SDK, agenti per ogni applicazione.

> **Oltre 100.000 sviluppatori in tutto il mondo si affidano a questo SDK, e ogni giorno sono di più.**

**Versione attuale: [v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1) (2026-11-24).** Tutti gli SDK usano il protocollo SDK 4, introdotto con la v3.0.0, e richiedono Copilot CLI 1.0.113 o successiva.

## Che cos'è?

L'SDK di GitHub Copilot espone lo stesso motore su cui si basa Copilot CLI: un runtime per agenti collaudato in produzione, che puoi richiamare dal tuo codice. Tu definisci il comportamento dell'agente, e Copilot si occupa di pianificazione, chiamate agli strumenti, modifica dei file e molto altro. Questa edizione **Supercharged** estende l'SDK ufficiale da 4 a **40 linguaggi**.

## Novità della v3.1.1

- **Erlang ed Elixir**: entrambi gli SDK ora completano l'handshake con una Copilot CLI reale (in Elixir la prima richiesta restava bloccata). Erlang gestisce inoltre le autorizzazioni secondo il protocollo SDK 4 e offre la nuova opzione `on_exit_plan_mode_request`.
- **Istruzioni di installazione**: sono state corrette nei README degli SDK; quelle per Java, ad esempio, ora usano la versione 3.1.1.

## Novità della v3.1.0

- **Archivio dei segreti MCP** (sperimentale): `mcp.secrets.save`, `delete` e `deleteServer`.
- **Approvazioni delle estensioni dei plugin** (sperimentale): `permissions.extensionApprovals.grant`, `list` e `revoke`.
- **Risposte con immagini per ask-user**: le richieste includono `imageAttachmentConstraints` e gli handler possono rispondere con immagini in base64 in `attachments`.
- **Ask-user in più SDK**: altri 18 SDK ora rispondono a `userInput.request`.
- **Metadati di elicitation**: gli handler ricevono `requestId` e `_meta` (SDK principali, oltre a Kotlin, Groovy, Erlang, R, Shell e Solidity).

Le due funzionalità sperimentali richiedono Copilot CLI 1.0.116 o successiva; gli SDK principali fissano ancora il runtime alla versione 1.0.113. Tutti i dettagli sono nel [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Avvio rapido

- [Primi passi](it-Getting-Started): la tua prima app con Node.js, Python, Go o .NET
- [Installazione](it-Installation): i comandi di installazione per tutti i 40 linguaggi
- [Domande frequenti](it-FAQ)
- [Repository GitHub](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

Per la documentazione completa in inglese, consulta [Home](Home).
