---
title: "Lição 7 - Criar e usar um agente de QA"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Um agente personalizado de garantia de qualidade pode revisar requisitos, cobertura de testes e evidências de navegação.

## Criar o perfil de QA

Crie um agente personalizado na pasta `.github/agents/` com responsabilidades específicas:

- revisar requisitos;
- verificar testes unitários;
- confirmar evidências no navegador;
- listar lacunas sem alterar o código.

Inclua nome e descrição no frontmatter YAML.

## Executar o agente

Selecione o agente de QA e peça que revise a funcionalidade de filtragem. Solicite um relatório que diferencie:

- requisitos atendidos;
- lacunas de cobertura;
- riscos;
- ações recomendadas.

Não aceite o relatório como substituto da revisão do código. Confirme as evidências e implemente somente as correções necessárias.

## Próximos passos

Continue para o [Exercício 8 - Criar o pull request][next-lesson].

[next-lesson]: ../8-create-pull-request/
