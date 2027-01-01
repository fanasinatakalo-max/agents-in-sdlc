---
title: "Lição 10 - Resumo e próximos passos"
description: "Reúna o fluxo de trabalho do Copilot CLI, os dois pull requests, as personalizações reutilizáveis e outros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou GitHub Copilot CLI ao longo de um fluxo contínuo da Tailspin Toys:

- preparou um Codespace e instalou o Copilot CLI;
- adicionou avaliações por estrelas e integrou o primeiro pull request;
- começou pela issue de filtragem, definiu o plano, implementou no modo Autopilot e revisou no modo Interactive;
- orientou o agente com instruções personalizadas;
- personalizou a skill `quality-checks`;
- configurou o Playwright MCP;
- criou um agente personalizado de QA;
- revisou a alteração completa e integrou o segundo pull request;
- explorou comandos de barra e delegação opcional.

## O que você entregou

O workshop possui dois marcos de PR:

1. **Avaliações por estrelas:** mostrar a avaliação existente e o estado explícito de não avaliado.
2. **Filtragem e qualidade:** implementar os filtros, atualizar instruções, personalizar o relatório da skill, criar um perfil de QA e incluir testes.

## Revisão e boas práticas

Verifique o código com testes automatizados, inspeção no navegador e resultados do agente. Não tome o resumo do agente como prova suficiente. Revise alterações e evidências antes de autorizar o merge.

Contexto e ferramentas adequados continuam sendo tão importantes quanto a infraestrutura. Instruções definem padrões, skills descrevem tarefas repetíveis, agentes personalizados definem especialistas e MCP conecta ferramentas externas.

## Mais para explorar

- use `/review` para solicitar uma revisão;
- use `/rubber-duck` para discutir um problema;
- use `/fleet` para coordenar subtarefas independentes;
- use `/worktree` para isolar uma tarefa;
- use `/delegate` para delegar ao cloud agent.

## Próximos passos

Continue explorando Tailspin Toys no terminal ou compare outros ambientes:

- [workshop do VS Code][vscode];
- [workshop do aplicativo GitHub Copilot][app];
- [workshop do GitHub Copilot cloud agent][cloud].

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
