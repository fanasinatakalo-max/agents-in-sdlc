---
title: "Exercício 1 - Instruções personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

Contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] ajudam o Copilot a entender não apenas o que você deseja fazer, mas também como o projeto espera que o trabalho seja realizado.

Neste exercício, você vai:

- explorar instruções personalizadas do repositório;
- adicionar uma instrução específica;
- verificar o efeito dela no Copilot Chat.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto, os padrões de código e a estrutura do repositório.
3. Abra `.github/instructions/unit-tests.instructions.md`.
4. Observe o campo `applyTo` e as orientações específicas para testes.
5. Explore também `.github/instructions/astro.instructions.md` e `.github/instructions/drizzle.instructions.md`.

> [!NOTE]
> Arquivos `.github/copilot-instructions.md` fornecem contexto global. Arquivos em `.github/instructions/*.instructions.md` podem ser limitados a tipos de arquivo ou tarefas específicas.

## Adicionar uma instrução

1. Abra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**.
3. Adicione abaixo das diretrizes existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

## Verificar no Copilot Chat

Abra o Copilot Chat no modo Ask e peça que ele explique o propósito de um arquivo existente. Em seguida, peça uma alteração pequena em uma função exportada. Revise se o Copilot aplica os padrões e adota a estrutura esperada.

> [!TIP]
> Use o modo agente somente depois de revisar o plano e confirmar que o escopo está correto.

## Resumo

Você explorou instruções personalizadas e adicionou padrões para comentários no código.

## Próximo passo

Continue para o [Exercício 2 - Modo agente][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
