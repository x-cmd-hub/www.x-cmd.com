---
url: /pt-br/mod/shodan/cookbook-1.md
---

# x shodan - Interface de linha de comando do Shodan

O `x shodan` é uma interface de linha de comando do Shodan baseada no `x-cmd`, que permite usar a API do Shodan com praticidade para buscar e analisar informações de rede. É implementado principalmente com posix shell, awk e curl.

## Configuração inicial e chave de API

Antes de começar a usar o `x shodan`, você precisa de uma chave de API do Shodan. Você pode obter sua chave de API no [site oficial do Shodan](https://account.shodan.io/).

Depois de obter a chave, você pode configurá-la de duas maneiras:

**Método 1: Inicialização interativa**

Rode o comando `x shodan init` e o programa vai guiar você para digitar a chave de API e salvá-la no arquivo de configuração local.

```bash
x shodan init
```

**Método 2: Configuração pela linha de comando**

Use o parâmetro `--cfg` para especificar diretamente a chave de API:

```bash
x shodan --cfg key=<your_API_key>
```

Você também pode usar o parâmetro `--cfg` para configurar um proxy:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

Ver a configuração atual:

```bash
x shodan --cfg cat
```

## Principais recursos

O `x shodan` oferece uma funcionalidade rica, cobrindo a maioria dos recursos da API do Shodan, incluindo, mas não se limitando a:

### Buscar informações de hosts

Use o comando `host` para buscar informações de hosts. Você pode especificar vários critérios de busca:

```bash
x shodan host <search_keyword>
```

Por exemplo, para buscar todos os hosts com a porta 22 aberta:

```bash
x shodan host port:22
```

Use o comando `--|search` como atalho para `x shodan host search`:

```bash
x shodan --|search port:22
```

Você pode usar o parâmetro `--facet` para especificar os atributos dos quais quer obter informação resumida:

```bash
x shodan --|search --facet country,os port:22
```

Listar todos os facets de busca:

```bash
x shodan --|search facet
```

Listar todas as opções filtráveis da busca:

```bash
x shodan --|search filter
```

### Obter o endereço IP atual

Use o comando `ip` ou `myip` para obter o endereço IP externo do host atual:

```bash
x shodan ip
```

### Consultar o banco de dados da Internet (InternetDB)

Use o comando `idb` ou `internetdb` para consultar as informações de um endereço IP no banco de dados Internet do Shodan:

```bash
x shodan idb <IP_address>  # e.g.: x shodan idb 8.8.8.8
```

Se nenhum endereço IP for informado, o programa usa automaticamente o `x shodan ip` para obter o IP externo do host atual e consultá-lo.

### Consulta de DNS

Use o comando `dns` para consultar o endereço IP correspondente a um nome de domínio:

```bash
x shodan dns res <domain>  # e.g.: x shodan dns res google.com
```

### Use o DuckDuckGo para buscar no Shodan

O `x shodan` oferece dois comandos de atalho para usar o DuckDuckGo na busca de informações no site oficial do Shodan:

- `x shodan :|ddgo <keyword>`: busca informações relacionadas no site oficial do Shodan.
- `x shodan ::|ddai <keyword>`: usa o DuckDuckGo e o módulo de IA para resumir conteúdos relacionados ao software Shodan.

### Outros recursos

O `x shodan` também oferece muitos outros recursos, como:

::::ul
:::li Gerenciamento de varreduras (scan)
Crie, gerencie e visualize tarefas de varredura do Shodan
:::

:::li Gerenciamento de alertas de rede (alert)
Crie, gerencie e visualize alertas de rede
:::

:::li Análise de tendências (trend)
Veja a análise mês a mês dos resultados históricos do Shodan
:::

:::li Verificação de CVE (cve)
Verifique se um produto específico tem vulnerabilidades
:::

:::li Consulta de CPE (cpe)
Recupere o dicionário CPE 2.3 com base nos produtos especificados
:::

:::li Informação de geolocalização (geo)
Faça ping ou consultas DNS de diferentes localizações geográficas
:::

:::li Busca avançada (query)
Faça consultas de busca avançadas
:::

:::li Gerenciamento da conta (account management)
Veja o status da conta, configure proxies etc.
:::
::::

## Mais informações

Para métodos de uso e exemplos mais detalhados, consulte o comando `x shodan --help` ou visite a [documentação do x-cmd](https://x-cmd.com/) (a ser adicionada).

::: warning
Observe que o uso da API do Shodan exige conformidade com os termos de serviço e as políticas dele
:::
