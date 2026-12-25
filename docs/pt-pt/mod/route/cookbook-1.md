---
url: /pt-pt/mod/route/cookbook-1.md
---

# x route - Ver a tabela de rotas

O comando `x route` é usado para ver as informações da tabela de rotas do sistema. Ele oferece múltiplos formatos de saída, permitindo que o utilizador escolha o método de exibição adequado conforme a necessidade.

## Início rápido

O uso mais simples é executar o comando `x route` diretamente:

```bash
x route
```

Isso exibe as informações da tabela de rotas no formato predefinido (geralmente em forma de tabela).

## Opções de formato de saída

O comando `x route` tem suporte a múltiplos formatos de saída, que podem ser especificados pelas opções abaixo:

::::ul
:::li `-c` ou `--csv`
Exibe a tabela de rotas no formato CSV (Comma Separated Values). O formato CSV é conveniente para importar em folhas de cálculo e assim processar e analisar os dados
```bash
x route --csv
```
:::

:::li `-t` ou `--tsv`
Exibe a tabela de rotas no formato TSV (Tab Separated Values). O formato TSV é parecido com o CSV, mas usa tabs como separador
```bash
x route --tsv
```
:::

:::li `-r` ou `--raw`
Exibe a tabela de rotas no formato de dados bruto. Isso mostra a estrutura de dados bruta das informações da tabela de rotas, adequada para processamento em programas
```bash
x route --raw
```
:::
::::

## Exemplos

Aqui estão alguns exemplos de comandos `x route` e as suas saídas:

**Saída predefinida (formato de tabela):**

```bash
x route
```

**(Saída de exemplo)**

```
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
10.0.0.0        10.0.0.1        255.255.0.0     UG    100    0   0   eth1
```

**Saída CSV:**

```bash
x route --csv
```

**(Saída de exemplo)**

```csv
Destination,Gateway,Genmask,Flags,Metric,Ref,Use,Iface
0.0.0.0,192.168.1.1,0.0.0.0,UG,0,0,0,eth0
192.168.1.0,0.0.0.0,255.255.255.0,U,0,0,0,eth0
10.0.0.0,10.0.0.1,255.255.0.0,UG,100,0,0,eth1
```

**Saída em dados brutos:**

```bash
x route --raw
```

**(Saída de exemplo — o formato específico depende da implementação interna, mostrada aqui apenas como exemplo)**

```json
[
  {"Destination": "0.0.0.0", "Gateway": "192.168.1.1", ...},
  {"Destination": "192.168.1.0", "Gateway": "0.0.0.0", ...},
  ...
]
```

## Observações

::: tip
- Este comando depende da interface de obtenção das informações da tabela de rotas fornecida pelo sistema operativo.
- O conteúdo específico dos formatos de saída pode variar de acordo com o sistema operativo.
:::
