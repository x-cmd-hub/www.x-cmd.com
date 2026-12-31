---
url: /pt-br/mod/rfc/cookbook-1.md
---

# Consulta de RFC pela linha de comando com prévia interativa

## Prévia interativa de documentos RFC

Os **documentos RFC (Request for Comments)** são o conjunto autoritativo de padrões e práticas da Internet, cobrindo vários protocolos de rede, arquiteturas de sistema, boas práticas e muito mais. Com o `x rfc`, você pode navegar rapidamente e consultar esses documentos sem precisar baixar ou buscar manualmente.

Basta executar o comando abaixo para abrir o APP interativo e ver rapidamente as informações básicas de um documento RFC:

```sh
x rfc
```

![x rfc](/pt-br/image/mod/rfc.1_1.webp)

No APP interativo:

::::ul
:::li Tabela à esquerda
Navegue pelos IDs e pelos títulos dos documentos RFC para localizar rapidamente o documento desejado
:::

:::li Janela de prévia à direita
Exibe as informações principais do documento, como autor, data de publicação, referências a outras RFCs etc.
:::

:::li Próximos passos
Depois de selecionar um documento e pressionar Enter, você pode ver o conteúdo completo do documento em modo de divisão de tela
:::
::::

## Ver documentos RFC específicos

Se você já sabe o número do documento RFC, pode ver diretamente o conteúdo completo dele. Por exemplo, para ver a `RFC 1003`:

```sh
x rfc 1003
```

![x rfc 1003](/pt-br/image/mod/rfc.1_2.webp)

Isso abre diretamente o documento RFC 1003, permitindo que você obtenha rapidamente as especificações técnicas relevantes ou as descrições de padrões.

## Busca online de documentos RFC

Se você não tem certeza do número do documento RFC e quer encontrar conteúdo relacionado a um certo assunto, pode usar o `x rfc :` para buscar online.

Este comando equivale a `x rfc ddgo` (atalho para a busca no DuckDuckGo), que encontra documentos correspondentes ao assunto no site das RFCs e apresenta os resultados de busca em um APP interativo. Por exemplo, para encontrar documentos RFC relacionados a CSV:

```sh
x rfc : csv
```

![x rfc : 1](/pt-br/image/mod/rfc.1_3.webp)
![x rfc : 2](/pt-br/image/mod/rfc.1_4.webp)

No APP interativo:

::::ul
:::li Tabela à esquerda
Lista os títulos dos resultados de busca para entender rapidamente os documentos relacionados
:::

:::li Janela de prévia à direita
Exibe informações detalhadas sobre os resultados de busca, como introdução, URL etc.
:::

:::li Próximos passos
Depois de selecionar um resultado de busca e pressionar Enter, um menu rápido de próximos passos é oferecido, como exportar os resultados de busca, abrir a URL correspondente no navegador etc.
:::
::::

::: tip
Use `x rfc :` para buscar rapidamente documentos RFC, muito conveniente
:::

---
[Mais] Para mais informações sobre o módulo rfc, visite o site oficial do x-cmd - x-cmd.com/mod/rfc
