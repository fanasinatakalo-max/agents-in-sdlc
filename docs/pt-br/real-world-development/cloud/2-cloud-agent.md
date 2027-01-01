---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações não têm dificuldades com dívida técnica. Ela pode aparecer como problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos deixadas de lado por falta de tempo. GitHub Copilot cloud agent pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele gera um pull request em rascunho para revisão de uma pessoa desenvolvedora. Assim, tarefas repetitivas podem ser delegadas e o desenvolvimento fica mais rápido.

Você explorará os seguintes conceitos com o cloud agent:

- personalizar o ambiente de geração de código;
- garantir que as operações sejam realizadas com segurança;
- definir tarefas com um escopo claro;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys deseja reduzir parte da dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação em estado inadequado — na verdade, ela está praticamente ausente. Como primeiro passo, a equipe quer comentários TSDoc adicionados a todas as funções exportadas da aplicação.

A equipe de design também quer melhorar a descoberta de jogos. Eles pedem que a página de detalhes de cada jogo mostre jogos relacionados da mesma categoria, para que as pessoas possam continuar navegando. Não é necessário uma implementação final nesta etapa; basta algo utilizável para testes de aceitação da experiência.

## Conheça o GitHub Copilot cloud agent

O [GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, como uma pessoa desenvolvedora faria. Como em uma colaboração humana, você pode atribuir uma issue e acompanhar o trabalho. Depois de [atribuir uma issue ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions), ele cria um pull request em rascunho, configura um ambiente e começa a trabalhar.

## A importância de instruções bem definidas

Não há mágica no GitHub Copilot. Mesmo tarefas aparentemente simples podem ganhar complexidade conforme são detalhadas. [Defina o escopo das tarefas com cuidado][cloud-agent-best-practices] e trate o agente como um parceiro de programação por IA.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram as instruções personalizadas e como elas orientam o Copilot. Confira `.github/copilot-instructions.md` e os arquivos de instruções já incluídos no repositório antes de atribuir trabalho.

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as convenções TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que define o escopo com `**/*.test.ts`.

## Configurar o ambiente de desenvolvimento

Código criado por qualquer pessoa ou agente normalmente requer um ambiente específico e scripts de configuração. O cloud agent usa [GitHub Actions][github-actions] para preparar seu ambiente.

Use o [workflow de configuração][setup-workflow] em `.github/workflows/copilot-setup-steps.yml` para executar as etapas antes o agente começar. Ele pode instalar Node.js, dependências, navegadores Playwright e configurar o banco SQLite:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

## Adicionar documentação

1. Acesse seu repositório no GitHub em uma nova guia.
2. Selecione **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Code lacks documentation`.
6. Defina a descrição como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create**.
8. Na barra lateral, selecione **Assign to Copilot**.

   ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.
10. Abra o pull request criado, que pode ter um título como `[WIP]: Code lacks documentation`.
11. Aguarde a conclusão da sessão e revise o progresso.

   ![Copilot session view](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Atualize a página se o indicador de sessão não aparecer imediatamente.

## Adicionar uma seção de jogos relacionados

Atribua uma segunda issue ao cloud agent:

1. Selecione **New issue** e **Blank issue**.
2. Defina o título como `Show related games on the game details page`.
3. Defina a descrição como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Selecione **Assign to Copilot** e atribua a issue.

## Resumo e próximos passos

Esta lição apresentou o cloud agent e mostrou como atribuir issues de forma assíncrona. Em seguida, explore [agentes personalizados][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
