---
url: /pt-pt/mod/se/cookbook-1.md
---

# x se - Ferramenta de pesquisa do Stack Exchange

O módulo `x se` é uma poderosa ferramenta de linha de comandos para procurar e navegar com eficiência por perguntas e respostas na rede Stack Exchange. Ele tem suporte a vários métodos de pesquisa e oferece diversos formatos de saída, facilitando para o utilizador encontrar rapidamente a informação de que precisa.

## Configuração inicial (nenhuma configuração necessária)

O módulo `x se` pode ser usado diretamente sem nenhuma configuração inicial.

## Procurar perguntas

Usa o comando `search` ou `s` para procurar perguntas que correspondam a critérios específicos.

```bash
x se search "how to use jq"
```

Este comando pesquisa na rede Stack Exchange perguntas que contenham "how to use jq".

Tu podes usar o parâmetro `-j` ou `--json` para a saída no formato JSON, o parâmetro `-c` ou `--csv` para a saída no formato CSV e o parâmetro `--app` para ver os resultados numa interface interativa.

```bash
x se search -j "how to use jq"  # Saída JSON
x se search -c "how to use jq"  # Saída CSV
x se search --app "how to use jq" # Interface interativa
```

## Pesquisa num site específico

Tu podes especificar em qual site do Stack Exchange fazer a pesquisa adicionando a abreviatura do site depois do comando de pesquisa. Por exemplo, para procurar "how to use jq" no Ask Ubuntu:

```bash
x se :au search "how to use jq"
```

Para ver todas as abreviaturas de site compatíveis, usa o comando `x se site ls`. Tu também podes usar `x se site domain <abbreviation>` para ver o nome de domínio completo de uma abreviação.

## Obter as respostas de uma pergunta

Usa o comando `question` ou `q` para obter as respostas de uma pergunta específica. Tu precisas informar o ID da pergunta.

```bash
x se question 75261408
```

Este comando obtém a resposta da pergunta com o ID 75261408. Da mesma forma, tu podes usar os parâmetros `-j`, `-c`, `--app` para controlar o formato de saída e o método de visualização. O parâmetro `--showall` pode exibir todas as respostas da pergunta, e não apenas a resposta aceita.

```bash
x se question --app 75261408 # Visualização interativa das respostas
x se question --showall 75261408 # Ver todas as respostas
```

## Obter uma resposta específica

Usa o comando `answer` ou `a` para obter informações detalhadas de uma resposta específica. Tu precisas informar o ID da resposta.

```bash
x se answer <answer_id>
```

## Usar a pesquisa do DuckDuckGo

O comando `x se ddgo` permite que tu uses o DuckDuckGo para procurar informações nos sites do Stack Exchange. Tu precisas informar a abreviatura do site e o conteúdo da pesquisa.

```bash
x se ddgo :stackoverflow "how to use python"
```

Este comando usa o DuckDuckGo para procurar "how to use python" no Stack Overflow.

::: tip
O x se tem suporte a múltiplos formatos de saída, incluindo JSON, CSV e interface interativa
:::

## Resumo

O módulo `x se` oferece uma interface de linha de comandos simples e fácil de usar para procurar e navegar com eficiência pela rede Stack Exchange. Com opções de pesquisa flexíveis e múltiplos formatos de saída, ele atende às necessidades de diferentes utilizadores. Visita [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) para mais informações.
