---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Eles são definidos por arquivos Markdown na pasta `.github/agents` do repositório e podem fornecer instruções, boas práticas, padrões de código e conhecimento de domínio.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo contém frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt que define o comportamento e as instruções do agente.

### Agentes personalizados x skills de agente

Há uma sobreposição lógica entre agentes personalizados e [skills de agente][agent-skills-concept]. Ambos usam arquivos Markdown para orientar operações. A divisão mais clara é: um **agente personalizado** é a pessoa que executa o trabalho e **skills** são ferramentas.

Os agentes personalizados têm sua própria janela de contexto e podem orquestrar skills e outros agentes. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e itere para encontrar a abordagem adequada ao seu ambiente.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Você explorará:

- como agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys está comprometida em tornar sua plataforma de crowdfunding acessível a todas as pessoas. O feedback recente mostrou que algumas pessoas consideram difícil ler o tema escuro atual devido ao contraste insuficiente entre texto e fundo. Para resolver isso, a equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Você usará um agente personalizado para gerar essa funcionalidade.

## Revise o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado.

1. Abra `.github/agents/accessibility.md`.
2. Observe os campos YAML `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Revise as seções seguintes, que descrevem responsabilidades, boas práticas, exemplos de HTML, CSS e JavaScript e armadilhas comuns.

## Crie e atribua uma issue

1. Acesse seu repositório.
2. Selecione a guia de issues.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Add high contrast mode to website`.
6. Defina a descrição como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Selecione **Create**.
8. Na barra lateral, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent**.

   ![Captura de tela da atribuição ao cloud agent, com o agente personalizado e o agente de acessibilidade destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. Acompanhe o trabalho do Copilot em segundo plano.

## Resumo e próximos passos

Esta lição apresentou [agentes personalizados][custom-agents] e mostrou como codificar padrões da equipe em assistentes reutilizáveis.

A seguir, [monitore e direcione a sessão do agente][next-lesson].

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados na organização][org-custom-agents]
- [Preparar o uso de agentes personalizados na empresa][enterprise-custom-agents]

---

| [← Lição anterior: GitHub Copilot cloud agent][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
