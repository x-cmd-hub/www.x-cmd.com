---
url: /pt-br/mod/wkp/cookbook-1.md
---

# x wkp - Busca na Wikipédia e extração de informações

O módulo `x wkp` oferece um conjunto de comandos práticos para buscar e extrair informações da Wikipédia. Ele suporta vários métodos de busca e formatos de saída, e permite proxies e endpoints de API personalizados.

## Configuração inicial

Antes do primeiro uso, é recomendável usar o comando `init` para a configuração inicial interativa:

```bash
x wkp init
```

Esse comando te guia na configuração do proxy de rede (opcional) e do endpoint de API (opcional). Você também pode usar o comando `--cfg` para a configuração manual:

```bash
# Definir o proxy
x wkp --cfg proxy=http://your_proxy:port

# Definir o endpoint de API (opcional)
x wkp --cfg endpoint=https://your_api_endpoint
```

Ver a configuração da sessão atual:

```bash
x wkp --cfg cat
```

Limpar a configuração da sessão atual e restaurar os padrões:

```bash
x wkp --cfg clear
```

## Buscando páginas da Wikipédia

Use o comando `search` para buscar páginas da Wikipédia por título:

```bash
x wkp search OpenAI
```

Esse comando exibe os resultados da busca no formato texto por padrão. Você pode usar os parâmetros `-j` ou `-y` para exibir no formato JSON ou YAML:

```bash
# Saída no formato JSON
x wkp search -j OpenAI

# Saída no formato YAML
x wkp search -y OpenAI

# Saída no formato CSV
x wkp search --csv OpenAI

# Ver com a interface interativa
x wkp search --app OpenAI
```

## Obtendo trechos das páginas

Use o comando `extract` para obter trechos de páginas específicas da Wikipédia:

```bash
x wkp extract OpenAI
```

Você também pode usar os parâmetros `-j` ou `-y` para mudar o formato de saída:

```bash
# Saída no formato JSON
x wkp extract -j OpenAI

# Saída no formato YAML
x wkp extract -y OpenAI
```

## Obtendo sugestões de busca

Use o comando `suggest` para obter as sugestões de busca da Wikipédia:

```bash
x wkp suggest OpenAI
```

## Usando a busca do DuckDuckGo

Use o comando `ddgo` para combinar o DuckDuckGo com a busca da Wikipédia:

```bash
x wkp ddgo: OpenAI
```

Isso usa o DuckDuckGo para buscar informações da Wikipédia relacionadas a "OpenAI".

## Abrindo páginas da Wikipédia

Use o comando `open` para abrir a página da Wikipédia buscada no seu navegador padrão:

```bash
x wkp open OpenAI
```

## Busca e extração rápidas

Use o comando `hop` para buscar rapidamente títulos de páginas e exibir o trecho do primeiro resultado:

```bash
x wkp hop OpenAI
```

## Gerenciamento dos padrões da sessão

Use o comando `--cur` para gerenciar os padrões da sessão atual:

```bash
# Definir o proxy
x wkp --cur set proxy=http://your_proxy:port

# Definir o endpoint de API (opcional)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
O x wkp suporta vários formatos de saída, incluindo texto, JSON, YAML, CSV e interface interativa
:::

## Resumo

O módulo `x wkp` oferece um conjunto de ferramentas poderoso para interagir com a Wikipédia. Com comandos flexíveis e opções de configuração, você busca, extrai e navega pelas informações da Wikipédia com facilidade. Visite nossa página inicial para mais informações: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
