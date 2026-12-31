---
url: /pt-br/mod/speckit.md
---
# x speckit

Um módulo de extensão para o Spec Kit, projetado para ajudar os usuários a instalar e usar rapidamente seu componente principal, a CLI Specify (comando: specify).

O Spec Kit é uma ferramenta de desenvolvimento orientado por especificações que orienta desenvolvedores e ferramentas de IA a padronizar o fluxo de trabalho "requisito → plano → tarefa → implementação".

Esta metodologia tem como objetivo eliminar a incerteza da programação por "intuição", garantindo que cada etapa do processo de desenvolvimento esteja alinhada aos objetivos iniciais, obtendo assim resultados altamente previsíveis e de alta qualidade.

## Exemplo

Inicializar no diretório atual (seleção interativa de IA)

```sh
x speckit init
```

Inicializar com o assistente Claude

```sh
x speckit init my-project --ai claude
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x speckit init](/pt-br/mod/speckit/init.md) | Inicializar um novo projeto Specify a partir do modelo mais recente (equivalente a `x speckit specify init`) |
| [x speckit check](/pt-br/mod/speckit/check.md) | Verificar se todas as ferramentas necessárias estão instaladas |
| [x speckit specify](/pt-br/mod/speckit/specify.md) | Usar o comando specify |
