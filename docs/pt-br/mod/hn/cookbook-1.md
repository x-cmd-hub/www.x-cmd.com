---
url: /pt-br/mod/hn/cookbook-1.md
---

# x hn - navegador do Hacker News na linha de comando

O módulo `x hn` oferece uma interface de linha de comando poderosa para navegar por notícias e informações no site Hacker News (HN). Ele permite ver os diversos posts do HN em formato de tabela interativa, com recursos práticos de abertura de links e visualização de dados.

## Início rápido

Por padrão, o `x hn` mostra os posts mais votados do HN:

```bash
x hn
```

Você pode ver outros tipos de posts pelos comandos a seguir:

::::ul
:::li Posts novos
`x hn new`
:::

:::li Melhores posts
`x hn best`
:::

:::li Posts de perguntas
`x hn ask`
:::

:::li Posts de showcase
`x hn show`
:::

:::li Posts de vagas
`x hn job`
:::
::::

## Ver os detalhes de um post

Use o subcomando `item` para ver o conteúdo de um post indicado:

```bash
x hn item <item_id>
```

`<item_id>` é o número de ID do post. Você pode customizar o formato de saída pelas opções a seguir:

::::ul
:::li `--browse`
Abre a página de comentários do artigo no HN
:::

:::li `--link`
Abre a página de link do artigo no HN (se existir)
:::

:::li `--reader`
Usa o jina reader para obter informações da página de link do artigo no HN
:::

:::li `--preview`
Exibe no estilo de pré-visualização
:::

:::li `--csv`
Exibe no estilo CSV
:::

:::li `--json`
Exibe no estilo JSON
:::
::::

Por exemplo, para ver a página de comentários do post com ID 12345:

```bash
x hn item 12345 --browse
```

## Ver informações do usuário

Use o subcomando `user` para ver as informações de um usuário do HN:

```bash
x hn user <user_id>
```

`<user_id>` é o número de ID do usuário. Da mesma forma, você pode usar as opções `--app` (padrão, formato legível por humanos), `--csv` e `--json` para customizar o formato de saída.

## Calcular o h-index do usuário

Use o subcomando `hi` ou `hidx` para calcular o h-index de um usuário:

```bash
x hn hi <user_id>
```

`<user_id>` é o número de ID do usuário.

## Gerenciamento de configuração

O `x hn` oferece recursos flexíveis de gerenciamento de configuração:

::::ul
:::li `init`
Inicializa a configuração usando o modo interativo
:::

:::li `cfg`
Gerencia itens de configuração como tempo de armazenamento dos dados, local dos dados e informações de proxy. Você pode usar `cfg set` para definir configurações e `cfg cat` para ver as configurações atuais. `cfg clear` limpa as configurações da sessão atual e restaura os padrões
:::
::::

## Buscar usando o DuckDuckGo

O `x hn` integra a funcionalidade de busca do DuckDuckGo, deixando fácil buscar informações no site Hacker News:

::::ul
:::li `x hn : <keyword>`
Usa o DuckDuckGo para buscar informações relacionadas no site Hacker News
:::

:::li `x hn :: <keyword>`
Usa o DuckDuckGo e a IA para buscar informações relacionadas no Hacker News
:::
::::

## Outros recursos

* **Paginação:** o `x hn` suporta exibição paginada de grandes quantidades de posts, facilitando a navegação.
* **Tradução:** combinado com outras ferramentas, como o `@zh` (tradução para chinês simplificado), você pode traduzir convenientemente o conteúdo dos posts do HN.
* **Intervalo de dados:** você pode especificar o intervalo de posts a ver, por exemplo, `x hn top 11,20` para ver do 11º ao 20º post mais votado.

## Exemplos

::::ul
:::li Ver os melhores posts do HN e exibir no estilo de pré-visualização
`x hn best --preview`
:::

:::li Ver os posts mais votados do HN de 11 a 20, com saída em JSON
`x hn top --json 11,20`
:::

:::li Buscar informações relacionadas a "nodejs" no Hacker News
`x hn : nodejs`
:::

:::li Buscar informações relacionadas a "llama3" no Hacker News, usando a IA para ajudar nos resultados
`x hn :: llama3`
:::

:::li Traduzir o conteúdo em estilo de pré-visualização dos melhores posts do HN (requer a instalação das ferramentas de tradução correspondentes)
`x hn best --preview | @zh`
:::
::::

Espero que esta documentação ajude você a usar melhor o módulo `x hn`. Para mais informações, visite [https://x-cmd.com](https://x-cmd.com)
