---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao Copilot cloud agent que executasse três tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o cloud agent funcione de forma assíncrona e autônoma, monitorar essas tarefas continua sendo importante.

Há várias ferramentas para gerenciar tarefas atribuídas ao cloud agent, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você pode ver todos os trabalhos de agentes com pull requests abertos, explorar as operações realizadas e redirecionar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do cloud agent;
- direcionar uma sessão em andamento para solicitar funcionalidades adicionais.

## Cenário

Depois de atribuir ao agente a tarefa de criar o modo de alto contraste, a equipe decidiu que seria conveniente adicionar também um modo claro. Como o trabalho já envolvia atualizar estilos e criar alternância de modos, decidiu-se incluir essa funcionalidade. Você direcionará o trabalho do agente para que ele adicione o modo claro além do alto contraste.

## Revisar as tarefas do GitHub Copilot cloud agent

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você verá as tarefas atribuídas ao Copilot, incluindo:
   - atualização da documentação;
   - geração de APIs para modificar jogos;
   - adição do modo de alto contraste ao site.
3. Selecione uma tarefa em execução. Revise as operações realizadas pelo Copilot, que podem incluir:
   - checkout do código;
   - criação do ambiente;
   - configuração de servidores MCP;
   - execução das etapas para concluir a tarefa.

> [!NOTE]
> As etapas exibidas podem variar conforme o estado do trabalho e a abordagem utilizada.

4. Observe também o painel de pull requests à direita. Ele permite acompanhar o PR e os arquivos alterados.

## Direcionar o cloud agent

Solicite que o Copilot inclua a alternância do modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título pode variar.

   ![Captura de tela da sessão de acessibilidade no centro de controle](../../../_images/ex6-accessibility-session.png)

2. Aguarde até que a sessão indique que a configuração foi concluída e o trabalho foi iniciado.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de tela da tarefa do cloud agent com a caixa de diálogo de direcionamento destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe o Copilot reconhecer o prompt e incluir a solicitação no fluxo de trabalho.

## Deixe o Copilot trabalhar

O Copilot incorporará a nova solicitação ao trabalho atualizado e continuará em segundo plano. Enquanto isso acontece, reflita sobre os conceitos explorados até aqui.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro de controle para monitorar e orientar tarefas do cloud agent. Agora você pode acompanhar sessões, revisar o trabalho e redirecionar tarefas em andamento.

A seguir, [iterar sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
