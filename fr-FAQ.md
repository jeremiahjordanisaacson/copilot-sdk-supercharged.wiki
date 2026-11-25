> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# Foire aux questions

## Quelle est la version actuelle ?

La **v3.1.0** (2026-11-24). La v3.0.0 a fait passer les 40 SDK au protocole SDK 4 : chaque SDK nécessite donc Copilot CLI 1.0.113 ou une version ultérieure. Consultez le [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## J'utilise la v2.x. Comment mettre à jour ?

Suivez le [guide des changements incompatibles de la v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md). Il concerne les SDK principaux (Node.js, Python, Go, .NET). Les 36 SDK supplémentaires conservent leur API actuelle, mais nécessitent eux aussi Copilot CLI 1.0.113 ou une version ultérieure.

## Ai-je besoin d'un abonnement GitHub Copilot ?

Oui, sauf si vous utilisez BYOK (Bring Your Own Key). Avec BYOK, vous pouvez utiliser le SDK sans authentification GitHub en configurant vos propres clés d'API de fournisseurs de LLM pris en charge. Pour un usage standard, consultez les [tarifs de GitHub Copilot](https://github.com/features/copilot#pricing), qui incluent une offre gratuite.

## Comment fonctionne la facturation ?

Comme dans Copilot CLI, chaque prompt est décompté de votre quota de requêtes premium. Consultez [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

## Dois-je installer Copilot CLI séparément ?

Cela dépend du SDK :

- **Node.js** : non. Le runtime est fourni par un paquet optionnel `@microsoft/copilot-sdk-<platform>`.
- **.NET** : non. Le paquet télécharge la CLI au moment de la compilation.
- **Python, Go et les 36 autres SDK** : installez Copilot CLI 1.0.113 ou une version ultérieure, ou définissez `COPILOT_CLI_PATH`.

Les paquets Python peuvent aussi télécharger un runtime à version fixe (`python -m copilot download-runtime --in-process`). Le SDK Go ne cherche pas dans le `PATH` : définissez `COPILOT_CLI_PATH` ou intégrez la CLI avec `go tool bundler`. Le SDK Rust exige toujours l'option `cli_path`.

## Qu'est-ce que le mode client ?

Depuis la v3, chaque client doit avoir un mode explicite : `coding-agent` pour des outils et des paramètres par défaut comparables à ceux de la CLI, ou `empty` pour les services multi-utilisateurs qui activent explicitement chaque fonctionnalité.

## Quels outils sont activés par défaut ?

En mode `coding-agent`, tous les outils intégrés sont activés (l'équivalent de `--allow-all`), notamment les opérations sur le système de fichiers, les opérations Git et les requêtes web. Les options de session groupées dans `tools` vous permettent de choisir les outils disponibles. En mode `empty`, c'est à vous d'activer chaque fonctionnalité.

## Puis-je utiliser des agents, des skills ou des outils personnalisés ?

Oui. Les 40 SDK prennent en charge les outils personnalisés, et vous pouvez configurer des agents et des skills personnalisés pour chaque session.

## Quels modèles sont pris en charge ?

Tous les modèles disponibles dans Copilot CLI, ainsi que ceux que vous configurez avec BYOK. Le SDK peut lister les modèles disponibles à l'exécution (par exemple avec `client.listModels()` en Node.js).

## Quel est le lien avec le SDK officiel ?

Il s'agit d'un **fork communautaire** de [github/copilot-sdk](https://github.com/github/copilot-sdk) (Microsoft Copilot SDK) qui l'étend de 4 à 40 langages. La v3.1.0 est synchronisée avec Microsoft Copilot SDK 2.0.3-preview.0, et les nouvelles fonctionnalités sont portées dans les 40 SDK.

## Comment signaler un problème ?

Ouvrez une issue sur [GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues).
