---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Você trabalhou com GitHub Copilot em várias tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Você pediu que ele documentasse o código, criasse um recurso de jogos relacionados e implementasse recursos de acessibilidade. Agora, explore as alterações e, se necessário, forneça feedback para melhorar o trabalho.

### Cenário

Os fundamentos de projeto de software e DevOps não mudam com a IA generativa. Revise o código gerado e siga o processo normal de DevOps. Examine as sugestões do GitHub Copilot antes de habilitar a revisão para o restante da equipe.

## Segurança e GitHub Copilot cloud agent

Como o cloud agent executa tarefas de forma assíncrona e sem supervisão, existem restrições de segurança:

- o Copilot tem acesso somente leitura ao repositório e acesso de escrita apenas à branch usada para o código;
- o cloud agent é executado no GitHub Actions em um ambiente separado e efêmero;
- workflows do GitHub Actions exigem aprovação humana;
- o [acesso a recursos externos é limitado por padrão][agent-firewall].

## Revisar a documentação gerada

1. Acesse seu repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o pull request com título semelhante a **Add missing documentation**.

> [!NOTE]
> Enquanto o Copilot estiver trabalhando, o PR terá a marca **[WIP]**.

4. Selecione **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine os comentários TSDoc, convenções TypeScript e cabeçalhos de comentário criados a partir das instruções do repositório.
6. Se tudo estiver correto, retorne à guia **Conversation**.
7. Aprove workflows aguardando execução.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

## Solicitar alterações ao GitHub Copilot

Você pode marcar Copilot em comentários no pull request ou em comentários no código:

- adicione cabeçalhos de comentário no início de arquivos;
- adicione comentários TSDoc a arquivos TypeScript e Astro;
- crie um README que descreva a estrutura da aplicação Astro.

1. Adicione um comentário solicitando uma alteração e marque **@copilot**.
2. Selecione **View Session** para acompanhar o trabalho.
3. Selecione **Back to pull request** para retornar.
4. Após o novo commit, revise a guia **Files changed**.

![Converter o PR em pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

1. Acesse o pull request relacionado a mostrar jogos relacionados na página de detalhes.
2. Selecione **Files changed** e revise o código gerado.
3. Aprove os workflows aguardando execução.
4. Opcionalmente, mude para a branch no Codespace e execute:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

## Revisar os recursos de acessibilidade

Revise o PR com o modo de alto contraste e o modo claro:

1. Abra o pull request com título semelhante a **Add high contrast mode to website**.
2. Revise:
   - os componentes da interface de alternância;
   - o uso de armazenamento local;
   - alterações CSS dos modos;
   - atributos de acessibilidade, navegação por teclado e JavaScript/TypeScript.
3. Aprove os workflows e teste a funcionalidade no navegador.

## Exercício opcional — continue delegando

Adicione issues ao repositório e atribua-as ao Copilot:

- criar um formulário de interesse de apoiador;
- implementar paginação;
- adicionar validação e tratamento de erros.

## Resumo

Você concluiu o percurso do cloud agent. Ao longo das lições, você:

- **inspecionou arquivos de instruções personalizados**;
- **atribuiu issues ao cloud agent** e acompanhou a execução assíncrona;
- **criou e usou um agente personalizado**;
- **monitorou e direcionou uma sessão**;
- **revisou pull requests** e solicitou alterações.

## Revisão e próximos passos

Outros percursos complementam o que você praticou:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — modo agente do Copilot Chat e integração MCP.
- 💻 **[Percurso do CLI](../../cli/)** — mudanças revisadas no terminal, skills, agentes personalizados e MCP.

No seu próprio repositório, tente:

- atribuir uma issue de refatoração ou cobertura de testes;
- criar um agente personalizado para outra área;
- configurar `copilot-setup-steps.yml` para outra tecnologia.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub][assign-issue]
- [Boas práticas de configuração do cloud agent][cloud-agent-best-practices]
- [Configurar o firewall do cloud agent][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
