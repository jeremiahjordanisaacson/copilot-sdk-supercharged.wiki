> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

Te damos la bienvenida a la wiki oficial de **copilot-sdk-supercharged**: 40 lenguajes, un SDK, agentes para cada aplicación.

> **Más de 100.000 desarrolladores de todo el mundo confían en él, y cada día son más.**

**Versión actual: [v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1) (2026-11-24).** Todos los SDK usan el protocolo SDK 4, introducido en v3.0.0, y requieren Copilot CLI 1.0.113 o posterior.

## ¿Qué es?

El SDK de GitHub Copilot expone el mismo motor que impulsa Copilot CLI: un runtime de agentes probado en producción que puedes invocar mediante programación. Tú defines el comportamiento del agente, y Copilot se encarga de la planificación, la invocación de herramientas, la edición de archivos y mucho más. Esta edición **Supercharged** amplía el SDK oficial de 4 a **40 lenguajes**.

## Novedades de v3.1.1

- **Erlang y Elixir**: ambos SDK completan ahora el handshake con una Copilot CLI real (en Elixir, la primera solicitud se quedaba bloqueada). Además, Erlang gestiona los permisos con el protocolo SDK 4 e incorpora la opción `on_exit_plan_mode_request`.
- **Instrucciones de instalación**: se corrigieron en los README de los SDK; por ejemplo, las de Java usan ahora la versión 3.1.1.

## Novedades de v3.1.0

- **Almacén de secretos MCP** (experimental): `mcp.secrets.save`, `delete` y `deleteServer`.
- **Aprobaciones de extensiones de plugins** (experimental): `permissions.extensionApprovals.grant`, `list` y `revoke`.
- **Respuestas con imágenes en ask-user**: las solicitudes incluyen `imageAttachmentConstraints`, y los controladores pueden responder con imágenes en base64 en `attachments`.
- **Ask-user en más SDK**: 18 SDK adicionales ya responden a `userInput.request`.
- **Metadatos de elicitación**: los controladores reciben `requestId` y `_meta` (SDK principales, además de Kotlin, Groovy, Erlang, R, Shell y Solidity).

Las dos funciones experimentales requieren Copilot CLI 1.0.116 o posterior; los SDK principales siguen fijando el runtime en la versión 1.0.113. Todos los detalles están en el [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Inicio rápido

- [Primeros pasos](es-Getting-Started): tu primera aplicación con Node.js, Python, Go o .NET
- [Instalación](es-Installation): comandos de instalación para los 40 lenguajes
- [Preguntas frecuentes](es-FAQ)
- [Repositorio en GitHub](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

Para la documentación completa en inglés, consulta [Home](Home).
