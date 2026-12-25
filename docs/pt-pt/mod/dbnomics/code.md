---
url: /pt-pt/mod/dbnomics/code.md
---
# x dbnomics code

Ver tabelas de referência de códigos para criar aliases dinâmicos. Detalhes: x dbnomics code --help

## Exemplos

Códigos de país (de 2 letras para 3 letras do FMI WEO, para aliases imf.&lt;cc&gt;.*)

```sh
x dbnomics code region2
```

Sufixos de indicadores do FMI WEO (para aliases imf.*.&lt;suffix&gt;)

```sh
x dbnomics code weoseries
```

Códigos de moeda (ISO 4217 para par BIS, para aliases bis.&lt;currency&gt;)

```sh
x dbnomics code currency
```

Códigos de país das taxas dos bancos centrais (para aliases bis.rate.&lt;cc&gt;)

```sh
x dbnomics code cbpol
```

Códigos de grupos económicos (para aliases imf.&lt;group&gt;.*, por exemplo eu, g7, asean)

```sh
x dbnomics code weoagg
```

## Utilização

```sh
x dbnomics code <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da tabela de códigos (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
