---
url: /pt-pt/mod/wkp/cookbook-1.md
---

# x wkp - Pesquisa na Wikipédia e extração de informações

O módulo `x wkp` oferece um conjunto de comandos práticos para procurar e extrair informações da Wikipédia. Ele tem suporte a vários métodos de pesquisa e formatos de saída, e permite proxies e endpoints de API personalizados.

## Configuração inicial

Antes do primeiro uso, é recomendável usar o comando `init` para a configuração inicial interativa:

```bash
x wkp init
```

Esse comando guia-te na configuração do proxy de rede (opcional) e do endpoint de API (opcional). Tu também podes usar o comando `--cfg` para a configuração manual:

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

## Procurar páginas da Wikipédia

Usa o comando `search` para procurar páginas da Wikipédia por título:

```bash
x wkp search OpenAI
```

Esse comando exibe os resultados da pesquisa no formato texto por defeito. Tu podes usar os parâmetros `-j` ou `-y` para exibir no formato JSON ou YAML:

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

## Obter trechos das páginas

Usa o comando `extract` para obter trechos de páginas específicas da Wikipédia:

```bash
x wkp extract OpenAI
```

Tu também podes usar os parâmetros `-j` ou `-y` para mudar o formato de saída:

```bash
# Saída no formato JSON
x wkp extract -j OpenAI

# Saída no formato YAML
x wkp extract -y OpenAI
```

## Obter sugestões de pesquisa

Usa o comando `suggest` para obter as sugestões de pesquisa da Wikipédia:

```bash
x wkp suggest OpenAI
```

## Usar a pesquisa do DuckDuckGo

Usa o comando `ddgo` para combinar o DuckDuckGo com a pesquisa da Wikipédia:

```bash
x wkp ddgo: OpenAI
```

Isso usa o DuckDuckGo para procurar informações da Wikipédia relacionadas a "OpenAI".

## Abrir páginas da Wikipédia

Usa o comando `open` para abrir a página da Wikipédia buscada no teu navegador predefinido:

```bash
x wkp open OpenAI
```

## Pesquisa e extração rápidas

Usa o comando `hop` para procurar rapidamente títulos de páginas e exibir o trecho do primeiro resultado:

```bash
x wkp hop OpenAI
```

## Gestão dos padrões da sessão

Usa o comando `--cur` para gerir os padrões da sessão atual:

```bash
# Definir o proxy
x wkp --cur set proxy=http://your_proxy:port

# Definir o endpoint de API (opcional)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
O x wkp tem suporte a vários formatos de saída, incluindo texto, JSON, YAML, CSV e interface interativa
:::

## Resumo

O módulo `x wkp` oferece um conjunto de ferramentas poderoso para interagir com a Wikipédia. Com comandos flexíveis e opções de configuração, tu pesquisas, extrai e navega pelas informações da Wikipédia com facilidade. Visita nossa página inicial para mais informações: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
