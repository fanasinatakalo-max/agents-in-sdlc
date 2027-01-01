---
title: "Exercício 2 - Modo agente"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O modo agente permite que o Copilot realize operações em vários arquivos e use ferramentas com sua aprovação. Neste exercício, você usará o modo agente para implementar uma funcionalidade de filtragem.

## Cenário

A Tailspin Toys quer melhorar a descoberta de jogos. Primeiro, adicione a filtragem à lista de jogos e, depois, implemente testes. A alteração deve atravessar a interface, a camada de dados e os testes.

## Selecionar o modo agente

1. Abra o Copilot Chat no VS Code.
2. Selecione o modo **Agent**.
3. Revise o contexto incluído no chat e adicione os arquivos ou locais relevantes, se necessário.

## Implementar a funcionalidade

Envie um prompt que descreva a issue e os requisitos. Peça ao Copilot que:

- adicione uma interface de filtragem;
- atualize o acesso aos dados;
- inclua testes unitários;
- execute as verificações disponíveis;
- explique as alterações antes de aplicar.

Revise o plano do agente antes de autorizar modificações. Depois, acompanhe as alterações e peça correções quando necessário.

> [!IMPORTANT]
> Revise cada alteração antes de concluir o exercício. Não confie apenas no resumo do agente.

## Testar

1. Execute o projeto.
2. Teste os filtros no navegador.
3. Verifique os resultados vazios e os estados com vários jogos.
4. Execute os testes unitários.

## Resumo

Você usou o modo agente para implementar uma funcionalidade e revisou o trabalho antes de criar um pull request.

---

| [← Lição anterior: Instruções personalizadas][previous-lesson] | [Próxima lição: MCP com Playwright →][next-lesson] |
|:--|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
