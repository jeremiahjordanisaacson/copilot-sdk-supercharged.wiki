> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# Preguntas frecuentes

## ¿Cuál es la versión actual?

**v3.1.0** (2026-11-24). Con v3.0.0, los 40 SDK pasaron al protocolo SDK 4, por lo que todos requieren Copilot CLI 1.0.113 o posterior. Consulta el [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Uso v2.x. ¿Cómo actualizo?

Sigue la [guía de cambios incompatibles de v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md). Se aplica a los SDK principales (Node.js, Python, Go y .NET). Los 36 SDK adicionales conservan su API actual, pero también requieren Copilot CLI 1.0.113 o posterior.

## ¿Necesito una suscripción a GitHub Copilot?

Sí, a menos que uses BYOK (Bring Your Own Key). Con BYOK puedes usar el SDK sin autenticación de GitHub si configuras tus propias claves de API de proveedores de LLM compatibles. Para el uso estándar, consulta los [precios de GitHub Copilot](https://github.com/features/copilot#pricing), que incluyen un plan gratuito.

## ¿Cómo funciona la facturación?

Igual que en Copilot CLI, cada prompt cuenta para tu cuota de solicitudes premium. Consulta [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

## ¿Tengo que instalar Copilot CLI por separado?

Depende del SDK:

- **Node.js**: no. El runtime llega a través de un paquete opcional `@microsoft/copilot-sdk-<platform>`.
- **.NET**: no. El paquete descarga la CLI durante la compilación.
- **Python, Go y los otros 36 SDK**: instala Copilot CLI 1.0.113 o posterior, o define `COPILOT_CLI_PATH`.

Los paquetes de Python también pueden descargar un runtime de versión fijada (`python -m copilot download-runtime --in-process`). El SDK de Go no busca en `PATH`: define `COPILOT_CLI_PATH` o integra la CLI con `go tool bundler`. El SDK de Rust siempre necesita la opción `cli_path`.

## ¿Qué es el modo de cliente?

Desde v3, todo cliente necesita un modo explícito: `coding-agent` para herramientas y valores predeterminados como los de la CLI, o `empty` para servicios multiusuario que habilitan cada capacidad de forma explícita.

## ¿Qué herramientas están habilitadas de forma predeterminada?

En el modo `coding-agent` están habilitadas todas las herramientas integradas (equivale a `--allow-all`), incluidas las operaciones con el sistema de archivos, las operaciones de Git y las solicitudes web. Con las opciones de sesión agrupadas en `tools` eliges qué herramientas están disponibles. En el modo `empty`, eres tú quien habilita cada capacidad.

## ¿Puedo usar agentes, skills o herramientas personalizados?

Sí. Los 40 SDK admiten herramientas personalizadas, y puedes configurar agentes y skills personalizados en cada sesión.

## ¿Qué modelos se admiten?

Todos los modelos disponibles en Copilot CLI, además de los que configures con BYOK. El SDK puede listar los modelos disponibles en tiempo de ejecución (por ejemplo, con `client.listModels()` en Node.js).

## ¿Qué relación tiene con el SDK oficial?

Es un **fork comunitario** de [github/copilot-sdk](https://github.com/github/copilot-sdk) (Microsoft Copilot SDK) que lo amplía de 4 a 40 lenguajes. v3.1.0 está sincronizado con Microsoft Copilot SDK 2.0.3-preview.0, y las nuevas funciones se portan a los 40 SDK.

## ¿Cómo informo de un problema?

Abre un issue en [GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues).
