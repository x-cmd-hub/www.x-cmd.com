---
url: /pt-pt/mod/xq/cookbook-1.md
---

# xq - o teu canivete suíça para XML e HTML

Ao trabalhar com dados XML e HTML, tu costumas encontrar formatação bagunçada e dificuldade para extrair informações específicas. O xq, esta poderosa ferramenta de linha de comandos, é como uma canivete suíça que te ajuda a lidar com todos esses desafios! Ele formata códigos bagunçados, extrai com precisão os dados de que tu precisas e até converte dados num formato JSON fácil de usar.

O módulo `x xq` prepara automaticamente a ferramenta xq para ti e oferece recursos práticos como o repl interativo.

## Formatar XML e HTML: deixando o código legível

Um dos recursos mais elogiados do xq é a sua poderosa capacidade de formatação. Ele pode transformar código XML e HTML bagunçado em estruturas bem organizadas, melhorando a legibilidade e a manutenibilidade.

**Formatar ficheiros XML:**

Um único comando simples:

```bash
x xq <your-xml-file-path>
```

Substitui `<your-xml-file-path>` pelo caminho real do teu ficheiro XML. O xq embelezará automaticamente o teu código XML e o exibirá num formato claro.

**Formatar ficheiros HTML:**

Para ficheiros HTML, basta adicionar o parâmetro `-m`:

```bash
x xq -m <your-html-file-path>
```

Da mesma forma, substitui `<your-html-file-path>` pelo caminho real do teu ficheiro HTML.

**Processar dados XML vindos de pipes:**

Se os teus dados XML vierem de um pipe, por exemplo:

```bash
x html testdata 301 | x xq
```

O xq lida com isso perfeitamente, formatando diretamente os dados XML saídos do pipe.

## XPath e seletores CSS: extração precisa de dados

A verdadeira força do xq está nas tuas poderosas capacidades de extração de dados. Tu podes usar XPath e seletores CSS para extrair os dados alvo com precisão cirúrgica.

**Seletores XPath:**

- Extrair o conteúdo de texto de todos os nós chamados "body":

```bash
x html testdata 301 | x xq -x "//body"
```

- Extrair o valor do atributo "code" de todos os nós "h1":

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**Seletores CSS:**

- Extrair o conteúdo usando o seletor CSS "body > center":

```bash
x html testdata 301 | x xq -q "body > center"
```

- Extrair o valor do atributo "attr" dos nós que correspondem ao seletor CSS "head > center":

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- Extrair o conteúdo do nó "head", incluindo as tags:

```bash
x html testdata 301 | x xq -n -q "head"
```

## Saída JSON: integração perfeita com outras ferramentas

O xq não só extrai dados, como também converte os dados extraídos no formato JSON, permitindo uma integração perfeita com outras ferramentas e fluxos de trabalho.

```bash
x html testdata 301 | x xq -j
```

Esse comando converte os dados XML/HTML processados numa estrutura JSON. Tu podes usar opções como `--compact` e `-d` (definir a profundidade máxima) para ajustar o formato de saída JSON.

## Opções avançadas: controlo fino

O xq também oferece algumas opções avançadas para controlar o comportamento dele com mais precisão:

- `-c|--color`: habilita a saída colorida para resultados mais destacados.
- `--no-color`: desativa a saída colorida.
- `--indent <number>`: define o número de espaços de indentação para controlar o layout do código.
- `--tab`: usa tabulações para a indentação.
- `-e|--extract <selector>`: extrai um único nó para um alvo de dados mais preciso.

::: tip
O xq tem suporte a XPath e seletores CSS para extração precisa de dados de XML/HTML
:::

## Resumo: adeus aos desafios de processamento de XML/HTML

O xq é uma ferramenta de processamento de XML e HTML poderosa, flexível e fácil de usar. Ela reúne formatação, extração de dados e conversão para JSON numa só coisa, tornando-se um assistente indispensável para todo desenvolvedor e cientista de dados. Experimenta esses exemplos agora, explora mais recursos do xq e adeus às dores de cabeça do processamento de XML/HTML!
