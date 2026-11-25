> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# Domande frequenti

## Qual è la versione attuale?

La **v3.1.1** (2026-11-24). La v3.0.0 ha portato tutti i 40 SDK al protocollo SDK 4, quindi ogni SDK richiede Copilot CLI 1.0.113 o successiva. Consulta il [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Uso la v2.x. Come aggiorno?

Segui la [guida alle modifiche incompatibili della v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md). Riguarda gli SDK principali (Node.js, Python, Go, .NET). I 36 SDK aggiuntivi mantengono la loro API attuale, ma richiedono anch'essi Copilot CLI 1.0.113 o successiva.

## Ho bisogno di un abbonamento a GitHub Copilot?

Sì, a meno che tu non usi BYOK (Bring Your Own Key). Con BYOK puoi usare l'SDK senza autenticazione GitHub, configurando le tue chiavi API di provider LLM supportati. Per l'uso standard, consulta i [prezzi di GitHub Copilot](https://github.com/features/copilot#pricing), che includono un piano gratuito.

## Come funziona la fatturazione?

Come in Copilot CLI, ogni prompt viene conteggiato nella tua quota di richieste premium. Consulta [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

## Devo installare Copilot CLI separatamente?

Dipende dall'SDK:

- **Node.js**: no. Il runtime arriva da un pacchetto opzionale `@microsoft/copilot-sdk-<platform>`.
- **.NET**: no. Il pacchetto scarica la CLI durante la build.
- **Python, Go e gli altri 36 SDK**: installa Copilot CLI 1.0.113 o successiva, oppure imposta `COPILOT_CLI_PATH`.

I pacchetti Python possono anche scaricare un runtime a versione fissa (`python -m copilot download-runtime --in-process`). L'SDK per Go non cerca nel `PATH`: imposta `COPILOT_CLI_PATH` oppure incorpora la CLI con `go tool bundler`. L'SDK per Rust richiede sempre l'opzione `cli_path`.

## Che cos'è la modalità client?

Dalla v3 ogni client richiede una modalità esplicita: `coding-agent` per strumenti e impostazioni predefinite simili a quelli della CLI, oppure `empty` per servizi multiutente che abilitano esplicitamente ogni funzionalità.

## Quali strumenti sono abilitati per impostazione predefinita?

In modalità `coding-agent` sono abilitati tutti gli strumenti integrati (l'equivalente di `--allow-all`), tra cui operazioni sul file system, operazioni Git e richieste web. Con le opzioni di sessione raggruppate in `tools` scegli quali strumenti rendere disponibili. In modalità `empty` sei tu ad abilitare ogni funzionalità.

## Posso usare agenti, skill o strumenti personalizzati?

Sì. Tutti i 40 SDK supportano strumenti personalizzati, e puoi configurare agenti e skill personalizzati per ogni sessione.

## Quali modelli sono supportati?

Tutti i modelli disponibili in Copilot CLI, oltre a quelli che configuri con BYOK. L'SDK può elencare i modelli disponibili in fase di esecuzione (ad esempio con `client.listModels()` in Node.js).

## Qual è il rapporto con l'SDK ufficiale?

È un **fork della community** di [github/copilot-sdk](https://github.com/github/copilot-sdk) (Microsoft Copilot SDK) che lo estende da 4 a 40 linguaggi. La v3.1.0 è sincronizzata con Microsoft Copilot SDK 2.0.3-preview.0, e le nuove funzionalità vengono portate in tutti i 40 SDK.

## Come segnalo un problema?

Apri una issue su [GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues).
