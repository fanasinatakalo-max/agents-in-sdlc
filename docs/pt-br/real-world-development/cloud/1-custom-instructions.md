---
title: "Exercício 1 - Instruções personalizadas (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: GitHub Copilot cloud agent →][next-lesson]

Contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa deve ser executada de uma forma específica — ou quando há informações básicas que o Copilot deve conhecer — você precisa garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] fornecem essa orientação para que o Copilot entenda não apenas **o que** você deseja, mas também **como** deseja que seja feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- adicionar um novo padrão global ao arquivo `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos percursos do VS Code e do CLI, você não executará um prompt de antes/depois aqui. O GitHub Copilot cloud agent trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante neste percurso, ao revisar os pull requests gerados pelo cloud agent.

## Arquivos de instruções

### Cenário

Como uma boa equipe de desenvolvimento, a Tailspin Toys mantém um conjunto de diretrizes e requisitos para suas práticas. Estes incluem:

- a camada de dados sempre deve ter testes unitários;
- a interface deve usar modo escuro e uma aparência moderna;
- a documentação deve ser adicionada ao código por meio de comentários TSDoc;
- um bloco de comentários deve ser adicionado no início de cada arquivo, descrevendo sua finalidade.

Ao usar arquivos de instruções, você garante que o Copilot receba as informações necessárias para agir de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso ajuda a orientar sugestões e trechos de código mais relevantes. Você pode especificar convenções preferenciais, bibliotecas e tipos de comentários.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em cada solicitação relacionada ao repositório. Ele contém informações de nível do projeto — contexto relevante para a maioria das solicitações enviadas no chat ou no CLI.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Use-os para fornecer orientações sobre linguagens como TypeScript ou Astro, componentes de interface ou conjuntos de testes unitários.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados para geração de código no Copilot Chat, não para conclusões de código ou sugestões de próxima edição.
>
> Copilot Chat, Copilot CLI e Copilot cloud agent usam arquivos de instruções tanto no nível do repositório quanto os arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot também [oferece suporte a instruções usando outros padrões][custom-instructions-support], incluindo arquivos AGENTS.md e CLAUDE.md.

### Boas práticas para gerenciar arquivos de instruções

Uma conversa completa sobre criação de arquivos de instruções está além do escopo deste workshop. Os exemplos deste projeto oferecem uma abordagem representativa:

- mantenha instruções em `copilot-instructions.md` voltadas a orientações de nível do projeto;
- use arquivos `*.instructions.md` para instruções específicas de tipos de arquivo ou tarefas;
- use linguagem natural e forneça exemplos do que o código deve e não deve fazer.

Não existe uma única maneira correta de criar instruções.

> [!TIP]
> Todo projeto que usa GitHub Copilot se beneficia de uma coleção consistente de arquivos de instruções. Explore os arquivos deste projeto para ver exemplos de [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada superfície expõe essa opção de forma diferente, por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos pelo repositório. Há um arquivo central `copilot-instructions.md` e uma coleção de arquivos `*.instructions.md`.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo e observe a descrição breve do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions` e observe instruções para arquivos Astro, a camada de dados Drizzle, testes e outros componentes.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início, que determina quais arquivos correspondem à instrução.
5. Leia as instruções específicas para criar testes unitários.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o final.

> [!NOTE]
> A seção **Code formatting requirements** de `copilot-instructions.md` documenta os padrões de código, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicione um novo padrão de repositório

Adicione uma regra global que exige comentários TSDoc e um cabeçalho de comentário no nível do arquivo.

1. No terminal do codespace, crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Reabra `.github/copilot-instructions.md`.
3. Localize a seção **Code formatting requirements**, próxima da linha 27.
4. Logo abaixo das diretrizes existentes, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Salve `copilot-instructions.md`.

> [!TIP]
> Arquivos de instruções no nível do repositório fornecem orientação global. Arquivos `*.instructions.md` fornecem instruções específicas para linguagens e tipos de arquivo.

## Confirme, envie e integre a atualização

O cloud agent lê os arquivos de instruções da branch que recebe a issue. Quando atribuir uma issue a ele, o Copilot criará uma branch a partir de `main`, portanto as alterações devem chegar a `main`.

1. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no GitHub e faça o merge.

> [!TIP]
> Para simplificar, você pode trabalhar diretamente em `main`.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e adicionou um novo padrão global ao arquivo `.github/copilot-instructions.md`. Acompanhe esse padrão nos pull requests gerados pelo cloud agent.

A seguir, [atribua sua primeira issue ao GitHub Copilot cloud agent][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Boas práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
