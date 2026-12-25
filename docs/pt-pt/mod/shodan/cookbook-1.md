---
url: /pt-pt/mod/shodan/cookbook-1.md
---

# x shodan - Interface de linha de comandos do Shodan

O `x shodan` é uma interface de linha de comandos do Shodan baseada no `x-cmd`, que permite usar a API do Shodan com praticidade para procurar e analisar informações de rede. É implementado principalmente com posix shell, awk e curl.

## Configuração inicial e chave de API

Antes de começar a usar o `x shodan`, tu precisas de uma chave de API do Shodan. Tu podes obter a tua chave de API no [site oficial do Shodan](https://account.shodan.io/).

Depois de obter a chave, tu podes configurá-la de duas maneiras:

**Método 1: Inicialização interativa**

Executa o comando `x shodan init` e o programa vai guiar-te para digitar a chave de API e salvá-la no ficheiro de configuração local.

```bash
x shodan init
```

**Método 2: Configuração pela linha de comandos**

Usa o parâmetro `--cfg` para especificar diretamente a chave de API:

```bash
x shodan --cfg key=<your_API_key>
```

Tu também podes usar o parâmetro `--cfg` para configurar um proxy:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

Ver a configuração atual:

```bash
x shodan --cfg cat
```

## Principais recursos

O `x shodan` oferece uma funcionalidade rica, cobrindo a maioria dos recursos da API do Shodan, incluindo, mas não se limitando a:

### Procurar informações de hosts

Usa o comando `host` para procurar informações de hosts. Tu podes especificar vários critérios de pesquisa:

```bash
x shodan host <search_keyword>
```

Por exemplo, para procurar todos os hosts com a porta 22 aberta:

```bash
x shodan host port:22
```

Usa o comando `--|search` como atalho para `x shodan host search`:

```bash
x shodan --|search port:22
```

Tu podes usar o parâmetro `--facet` para especificar os atributos dos quais quer obter informação resumida:

```bash
x shodan --|search --facet country,os port:22
```

Listar todos os facets de pesquisa:

```bash
x shodan --|search facet
```

Listar todas as opções filtráveis da pesquisa:

```bash
x shodan --|search filter
```

### Obter o endereço IP atual

Usa o comando `ip` ou `myip` para obter o endereço IP externo do host atual:

```bash
x shodan ip
```

### Consultar a base de dados da Internet (InternetDB)

Usa o comando `idb` ou `internetdb` para consultar as informações de um endereço IP na base de dados Internet do Shodan:

```bash
x shodan idb <IP_address>  # e.g.: x shodan idb 8.8.8.8
```

Se nenhum endereço IP for informado, o programa usa automaticamente o `x shodan ip` para obter o IP externo do host atual e consultá-lo.

### Consulta de DNS

Usa o comando `dns` para consultar o endereço IP correspondente a um nome de domínio:

```bash
x shodan dns res <domain>  # e.g.: x shodan dns res google.com
```

### Usa o DuckDuckGo para procurar no Shodan

O `x shodan` oferece dois comandos de atalho para usar o DuckDuckGo na pesquisa de informações no site oficial do Shodan:

- `x shodan :|ddgo <keyword>`: procura informações relacionadas no site oficial do Shodan.
- `x shodan ::|ddai <keyword>`: usa o DuckDuckGo e o módulo de IA para resumir conteúdos relacionados ao software Shodan.

### Outros recursos

O `x shodan` também oferece muitos outros recursos, como:

::::ul
:::li Gestão de varreduras (scan)
Cria, gere e visualize tarefas de varredura do Shodan
:::

:::li Gestão de alertas de rede (alert)
Cria, gere e visualize alertas de rede
:::

:::li Análise de tendências (trend)
Vê a análise mês a mês dos resultados históricos do Shodan
:::

:::li Verificação de CVE (cve)
Verifica se um produto específico tem vulnerabilidades
:::

:::li Consulta de CPE (cpe)
Recupera o dicionário CPE 2.3 com base nos produtos especificados
:::

:::li Informação de geolocalização (geo)
Faz ping ou consultas DNS de diferentes localizações geográficas
:::

:::li Pesquisa avançada (query)
Faz consultas de pesquisa avançadas
:::

:::li Gestão da conta (account management)
Vê o status da conta, configura proxies etc.
:::
::::

## Mais informações

Para métodos de uso e exemplos mais detalhados, consulta o comando `x shodan --help` ou visita a [documentação do x-cmd](https://x-cmd.com/) (a ser adicionada).

::: warning
Observa que o uso da API do Shodan exige conformidade com os termos de serviço e as políticas dele
:::
