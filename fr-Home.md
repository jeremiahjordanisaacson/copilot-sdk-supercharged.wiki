> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

Bienvenue sur le wiki officiel de **copilot-sdk-supercharged** : 40 langages, un seul SDK, des agents pour chaque application.

> **Plus de 100 000 développeurs dans le monde lui font confiance, et leur nombre augmente chaque jour.**

**Version actuelle : [v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1) (2026-11-24).** Tous les SDK utilisent le protocole SDK 4, introduit dans la v3.0.0, et nécessitent Copilot CLI 1.0.113 ou une version ultérieure.

## De quoi s'agit-il ?

Le SDK GitHub Copilot expose le même moteur que Copilot CLI : un runtime d'agents éprouvé en production, que vous pouvez appeler par programmation. Vous définissez le comportement de l'agent, et Copilot se charge de la planification, de l'appel des outils, de la modification des fichiers et de bien d'autres tâches. Cette édition **Supercharged** étend le SDK officiel de 4 à **40 langages**.

## Nouveautés de la v3.1.1

- **Erlang et Elixir** : les deux SDK réussissent désormais le handshake avec une véritable Copilot CLI (en Elixir, la première requête restait bloquée). Erlang gère aussi les autorisations selon le protocole SDK 4 et propose la nouvelle option `on_exit_plan_mode_request`.
- **Instructions d'installation** : elles ont été corrigées dans les README des SDK ; celles de Java utilisent par exemple désormais la version 3.1.1.

## Nouveautés de la v3.1.0

- **Coffre de secrets MCP** (expérimental) : `mcp.secrets.save`, `delete` et `deleteServer`.
- **Approbations des extensions de plugins** (expérimental) : `permissions.extensionApprovals.grant`, `list` et `revoke`.
- **Réponses en images pour ask-user** : les demandes contiennent `imageAttachmentConstraints`, et les gestionnaires peuvent répondre avec des images en base64 dans `attachments`.
- **Ask-user dans davantage de SDK** : 18 SDK supplémentaires répondent désormais à `userInput.request`.
- **Métadonnées d'élicitation** : les gestionnaires reçoivent `requestId` et `_meta` (SDK principaux, ainsi que Kotlin, Groovy, Erlang, R, Shell et Solidity).

Les deux fonctionnalités expérimentales nécessitent Copilot CLI 1.0.116 ou une version ultérieure ; les SDK principaux fixent toujours le runtime à la version 1.0.113. Tous les détails figurent dans le [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Démarrage rapide

- [Prise en main](fr-Getting-Started) : votre première application avec Node.js, Python, Go ou .NET
- [Installation](fr-Installation) : les commandes d'installation pour les 40 langages
- [Foire aux questions](fr-FAQ)
- [Dépôt GitHub](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

Pour la documentation complète en anglais, consultez [Home](Home).
