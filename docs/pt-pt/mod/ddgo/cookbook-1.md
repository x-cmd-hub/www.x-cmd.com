---
url: /pt-pt/mod/ddgo/cookbook-1.md
---

# x ddgo - a tua ferramenta inteligente de pesquisa DuckDuckGo na linha de comandos

O DuckDuckGo é apreciado por muitos utilizadores por priorizar a privacidade. O comando `x ddgo`, como parte do ecossistema `x-cmd`, traz a capacidade de pesquisa do DuckDuckGo direto para o teu terminal e soma a conveniência e a inteligência de IA próprias do `x-cmd`, permitindo aceder informações da web de forma eficiente e precisa de a partir da linha de comandos.

Seja para consultar algo rapidamente, fazer uma pesquisa técnica ou deixar a IA filtrar e entender os resultados, o `x ddgo` pode ser o teu assistente de peso.

## Pesquisa básica: obtém as informações na hora

O uso mais básico é direto — basta acrescentar as palavras-chave depois de `x ddgo`.

```sh
x ddgo bash
```

![ddgo.1_1](/pt-pt/image/mod/ddgo.1_1.webp)

Quando executado, o `x ddgo` se conecta ao DuckDuckGo para procurar. Se o teu terminal for um ambiente interativo, ele mostra por defeito os resultados numa interface "app" limpa e interativa, normalmente com títulos, resumos e links. Se for um ambiente não interativo (por exemplo, saída em pipe), ele mostra por defeito o formato YAML.

![ddgo.1_2](/pt-pt/image/mod/ddgo.1_2.webp)

::: tip
Essa interface interativa padrão é amigável. Tu navegas pelos resultados com facilidade e fazes ações de seguimiento, como abrir links ou copiar conteúdo para a área de transferência.
:::

## Controlo preciso da quantidade de resultados: a opção `--top`

Às vezes tu não precisas de uma enorme quantidade de resultados — só dos mais relevantes. O `x ddgo` oferece a opção `--top`, que permite especificar quantos resultados de pesquisa tu queres.

Por exemplo, se quiseres os 10 melhores resultados sobre "bash":

```sh
x ddgo --top 10 bash
```

![ddgo.1_3](/pt-pt/image/mod/ddgo.1_3.webp)

Isso ajuda a chegar mais rápido às informações mais prováveis de serem relevantes, economizando tempo de triagem.

## Com IA: filtragem inteligente e insights (`--ai`)

Um diferencial do `x ddgo` são as capacidades de IA integradas. Com a opção `--ai`, tu deixas a IA intervir no fluxo de processamento dos resultados, ajudando a avaliar a relevância das informações e a gerar resumos.

- Quando tu usas `x ddgo --ai <your query>`:
    1. O `x ddgo` faz primeiro uma pesquisa padrão no DuckDuckGo.
    2. Depois passa os resultados obtidos para um modelo de IA (como Gemini ou OpenAI GPT).
    3. O modelo de IA analisa cada resultado, dá uma nota de relevância (de 1 a 5, sendo 5 a mais alta) e gera um título curto e um comentário explicando o porquê da nota.
    4. Por fim, esses resultados processados e enriquecidos pela IA aparecem para ti numa aplicação de tabela interativo, ordenados por defeito pela nota da IA — assim tu vês de relance os resultados que a IA considera mais relevantes.

Experimenta este comando para sentir a diferença que a IA traz:

```sh
x ddgo --ai bash
```

![ddgo.1_4](/pt-pt/image/mod/ddgo.1_4.webp)

Nessa tabela interativa, tu vês claramente a avaliação da IA de cada resultado, com a nota, o título e o comentário gerados pela IA, além do título, resumo e link originais da pesquisa. Isso é muito útil para filtrar rápido o conteúdo de qualidade em meio a uma grande quantidade de informação.

## Pesquisa avançada e saída formatada: `dump` e opções de saída

O subcomando `dump` do `x ddgo` (em geral também o comportamento padrão) é o núcleo para executar pesquisas e imprimir os resultados. Combinado com sintaxes de pesquisa específicas e opções de formato de saída, tu atendes a necessidades de pesquisa mais avançadas.

Por exemplo, se quiseres procurar conteúdo sobre `jq` no site específico `x-cmd.com` e quiseres os resultados em JSON:

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

![ddgo.1_5](/pt-pt/image/mod/ddgo.1_5.webp)

Aqui, `site:x-cmd.com` é a sintaxe padrão de pesquisa do DuckDuckGo para limitar o escopo da pesquisa. A opção `--json` especifica o formato da saída.

Além de `--json`, o comando `dump` oferece vários formatos de saída para diferentes necessidades:

::::ul
:::li `--yml`
Saída no formato YAML
:::

:::li `--csv`
Saída no formato CSV
:::

:::li `--raw`
Saída dos dados brutos em HTML/texto obtidos do DuckDuckGo (após um parse inicial)
:::

:::li `--llm`
Saída num formato adequado para entrar direto em Modelos de Linguagem Grande (LLM) e seguir o processamento
:::

:::li `--app` (padrão quando a saída vai para um TTY)
Exibição como uma aplicação TUI interativo
:::
::::

::: tip
Tu também podes usar a opção `--nocache` para garantir que sempre pegue os resultados de pesquisa mais recentes da rede, em vez da cache local.
:::

## Resumo

O `x ddgo` não é só um cliente de linha de comandos simples do DuckDuckGo. Com a integração profunda com o `x-cmd` — em especial a introdução das capacidades de IA — ele oferece uma experiência de pesquisa na linha de comandos poderosa, inteligente e altamente personalizável. Seja para consultas do dia a dia ou para garimpar informação em profundidade, vale a pena experimentar o `x ddgo`.
