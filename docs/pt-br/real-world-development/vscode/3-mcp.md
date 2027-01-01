---
title: "Exercício 3 - MCP com Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O Model Context Protocol (MCP) permite conectar ferramentas externas ao Copilot. Neste exercício, você configurará o servidor MCP do Playwright para testar a funcionalidade em um navegador.

## Configurar o MCP

1. Abra o **Painel do Copilot** no VS Code.
2. Acesse as configurações de ferramentas ou MCP.
3. Adicione o servidor Playwright.
4. Autorize o uso das ferramentas relacionadas ao navegador.

> [!NOTE]
> O servidor MCP pode ser executado localmente e ainda assim permitir que o Copilot controle um navegador no seu ambiente.

## Testar a funcionalidade

Peça ao Copilot para abrir a aplicação no navegador e testar o filtro. Solicite que ele:

- confirme o estado inicial;
- aplique filtros válidos;
- teste uma combinação sem resultados;
- limpe os filtros;
- informe os resultados observados.

## Revisar os resultados

Compare o comportamento observado com os requisitos. Se houver problemas, peça ao Copilot que investigue e corrija o código. Depois, execute novamente os testes.

## Resumo

Você conectou um servidor MCP e usou o Playwright para validar uma funcionalidade no navegador.

---

| [← Lição anterior: Modo agente][previous-lesson] | [Próxima lição: Agentes personalizados →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
