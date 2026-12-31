---
url: /pt-br/mod/se/cookbook-1.md
---

# x se - Ferramenta de busca do Stack Exchange

O módulo `x se` é uma poderosa ferramenta de linha de comando para buscar e navegar com eficiência por perguntas e respostas na rede Stack Exchange. Ele suporta vários métodos de busca e oferece diversos formatos de saída, facilitando para o usuário encontrar rapidamente a informação de que precisa.

## Configuração inicial (nenhuma configuração necessária)

O módulo `x se` pode ser usado diretamente sem nenhuma configuração inicial.

## Buscar perguntas

Use o comando `search` ou `s` para buscar perguntas que correspondam a critérios específicos.

```bash
x se search "how to use jq"
```

Este comando busca na rede Stack Exchange perguntas que contenham "how to use jq".

Você pode usar o parâmetro `-j` ou `--json` para a saída no formato JSON, o parâmetro `-c` ou `--csv` para a saída no formato CSV e o parâmetro `--app` para ver os resultados em uma interface interativa.

```bash
x se search -j "how to use jq"  # Saída JSON
x se search -c "how to use jq"  # Saída CSV
x se search --app "how to use jq" # Interface interativa
```

## Busca em um site específico

Você pode especificar em qual site do Stack Exchange fazer a busca adicionando a abreviatura do site depois do comando de busca. Por exemplo, para buscar "how to use jq" no Ask Ubuntu:

```bash
x se :au search "how to use jq"
```

Para ver todas as abreviaturas de site suportadas, use o comando `x se site ls`. Você também pode usar `x se site domain <abbreviation>` para ver o nome de domínio completo de uma abreviação.

## Obter as respostas de uma pergunta

Use o comando `question` ou `q` para obter as respostas de uma pergunta específica. Você precisa informar o ID da pergunta.

```bash
x se question 75261408
```

Este comando obtém a resposta da pergunta com o ID 75261408. Da mesma forma, você pode usar os parâmetros `-j`, `-c`, `--app` para controlar o formato de saída e o método de visualização. O parâmetro `--showall` pode exibir todas as respostas da pergunta, e não apenas a resposta aceita.

```bash
x se question --app 75261408 # Visualização interativa das respostas
x se question --showall 75261408 # Ver todas as respostas
```

## Obter uma resposta específica

Use o comando `answer` ou `a` para obter informações detalhadas de uma resposta específica. Você precisa informar o ID da resposta.

```bash
x se answer <answer_id>
```

## Usar a busca do DuckDuckGo

O comando `x se ddgo` permite que você use o DuckDuckGo para buscar informações nos sites do Stack Exchange. Você precisa informar a abreviatura do site e o conteúdo da busca.

```bash
x se ddgo :stackoverflow "how to use python"
```

Este comando usa o DuckDuckGo para buscar "how to use python" no Stack Overflow.

::: tip
O x se suporta múltiplos formatos de saída, incluindo JSON, CSV e interface interativa
:::

## Resumo

O módulo `x se` oferece uma interface de linha de comando simples e fácil de usar para buscar e navegar com eficiência pela rede Stack Exchange. Com opções de busca flexíveis e múltiplos formatos de saída, ele atende às necessidades de diferentes usuários. Visite [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) para mais informações.
