> [English](Home) | [Español](es-Home) | [Français](fr-Home) | [Deutsch](de-Home) | [Português](pt-Home) | [日本語](ja-Home) | [中文](zh-Home) | [한국어](ko-Home) | [Italiano](it-Home) | [हिन्दी](hi-Home)

# GitHub Copilot SDK Supercharged

Boas-vindas à wiki oficial do **copilot-sdk-supercharged**: 40 linguagens, um SDK, agentes para todos os apps.

> **Mais de 100.000 desenvolvedores no mundo todo confiam nele, e o número cresce a cada dia.**

**Versão atual: [v3.1.1](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/releases/tag/v3.1.1) (2026-11-24).** Todos os SDKs usam o protocolo SDK 4, introduzido na v3.0.0, e exigem o Copilot CLI 1.0.113 ou mais recente.

## O que é?

O SDK do GitHub Copilot expõe o mesmo mecanismo por trás do Copilot CLI: um runtime de agentes testado em produção que você pode chamar programaticamente. Você define o comportamento do agente, e o Copilot cuida do planejamento, da invocação de ferramentas, da edição de arquivos e muito mais. Esta edição **Supercharged** estende o SDK oficial de 4 para **40 linguagens**.

## Novidades da v3.1.1

- **Erlang e Elixir**: os dois SDKs agora concluem o handshake com um Copilot CLI real (no Elixir, a primeira solicitação travava). O Erlang também passa a tratar as permissões pelo protocolo SDK 4 e ganha a nova opção `on_exit_plan_mode_request`.
- **Instruções de instalação**: foram corrigidas nos READMEs dos SDKs; as de Java, por exemplo, agora usam a versão 3.1.1.

## Novidades da v3.1.0

- **Armazenamento de segredos MCP** (experimental): `mcp.secrets.save`, `delete` e `deleteServer`.
- **Aprovações de extensões de plugins** (experimental): `permissions.extensionApprovals.grant`, `list` e `revoke`.
- **Respostas com imagens no ask-user**: as solicitações trazem `imageAttachmentConstraints`, e os handlers podem responder com imagens em base64 em `attachments`.
- **Ask-user em mais SDKs**: 18 SDKs adicionais agora respondem a `userInput.request`.
- **Metadados de elicitação**: os handlers recebem `requestId` e `_meta` (SDKs principais, além de Kotlin, Groovy, Erlang, R, Shell e Solidity).

Os dois recursos experimentais exigem o Copilot CLI 1.0.116 ou mais recente; os SDKs principais continuam fixando o runtime na versão 1.0.113. Todos os detalhes estão no [CHANGELOG](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/CHANGELOG.md).

## Início rápido

- [Primeiros passos](pt-Getting-Started): seu primeiro app com Node.js, Python, Go ou .NET
- [Instalação](pt-Installation): comandos de instalação para as 40 linguagens
- [Perguntas frequentes](pt-FAQ)
- [Repositório no GitHub](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged)

Para a documentação completa em inglês, consulte [Home](Home).
