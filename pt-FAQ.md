> [English](FAQ) | [Español](es-FAQ) | [Français](fr-FAQ) | [Deutsch](de-FAQ) | [Português](pt-FAQ) | [日本語](ja-FAQ) | [中文](zh-FAQ) | [한국어](ko-FAQ) | [Italiano](it-FAQ) | [हिन्दी](hi-FAQ)

# Perguntas frequentes

## Qual é a versão atual?

A **v3.1.0** (2026-11-24). A v3.0.0 migrou os 40 SDKs para o protocolo SDK 4, por isso todos exigem o Copilot CLI 1.0.113 ou mais recente. Veja o [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Uso a v2.x. Como atualizo?

Siga o [guia de mudanças incompatíveis da v2](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/v2-breaking-changes.md). Ele se aplica aos SDKs principais (Node.js, Python, Go, .NET). Os 36 SDKs adicionais mantêm a API atual, mas também exigem o Copilot CLI 1.0.113 ou mais recente.

## Preciso de uma assinatura do GitHub Copilot?

Sim, a menos que você use BYOK (Bring Your Own Key). Com BYOK, você pode usar o SDK sem autenticação do GitHub, configurando suas próprias chaves de API de provedores de LLM compatíveis. Para o uso padrão, consulte os [preços do GitHub Copilot](https://github.com/features/copilot#pricing), que incluem um plano gratuito.

## Como funciona a cobrança?

Assim como no Copilot CLI, cada prompt conta para a sua cota de solicitações premium. Veja [Requests in GitHub Copilot](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

## Preciso instalar o Copilot CLI separadamente?

Depende do SDK:

- **Node.js**: não. O runtime vem de um pacote opcional `@microsoft/copilot-sdk-<platform>`.
- **.NET**: não. O pacote baixa o CLI durante o build.
- **Python, Go e os outros 36 SDKs**: instale o Copilot CLI 1.0.113 ou mais recente, ou defina `COPILOT_CLI_PATH`.

Os pacotes Python também podem baixar um runtime de versão fixa (`python -m copilot download-runtime --in-process`). O SDK para Go não procura no `PATH`: defina `COPILOT_CLI_PATH` ou incorpore o CLI com `go tool bundler`. O SDK para Rust sempre exige a opção `cli_path`.

## O que é o modo de cliente?

Desde a v3, todo cliente precisa de um modo explícito: `coding-agent` para ferramentas e padrões semelhantes aos do CLI, ou `empty` para serviços multiusuário que habilitam cada recurso explicitamente.

## Quais ferramentas ficam habilitadas por padrão?

No modo `coding-agent`, todas as ferramentas integradas ficam habilitadas (equivalente a `--allow-all`), incluindo operações no sistema de arquivos, operações do Git e solicitações web. Com as opções de sessão agrupadas em `tools`, você escolhe quais ferramentas ficam disponíveis. No modo `empty`, é você quem habilita cada recurso.

## Posso usar agentes, skills ou ferramentas personalizados?

Sim. Os 40 SDKs dão suporte a ferramentas personalizadas, e você pode configurar agentes e skills personalizados em cada sessão.

## Quais modelos são compatíveis?

Todos os modelos disponíveis no Copilot CLI, além dos que você configurar com BYOK. O SDK pode listar os modelos disponíveis em tempo de execução (por exemplo, com `client.listModels()` em Node.js).

## Qual é a relação com o SDK oficial?

Este é um **fork da comunidade** do [github/copilot-sdk](https://github.com/github/copilot-sdk) (Microsoft Copilot SDK) que o estende de 4 para 40 linguagens. A v3.1.0 está sincronizada com o Microsoft Copilot SDK 2.0.3-preview.0, e os novos recursos são portados para os 40 SDKs.

## Como relato um problema?

Abra uma issue em [GitHub Issues](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/issues).
