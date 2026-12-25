---
url: /pt-pt/mod/arp/cookbook-1.md
---

# x arp - Consultar as informações da tabela de cache ARP

O módulo `x arp` exibe as informações da tabela de cache ARP do sistema local. Ele oferece vários formatos de saída, incluindo uma aplicação TUI interativo e os formatos CSV e TSV, permitindo que tu vejas e analisa os dados da tabela ARP de maneiras diferentes.

## Início rápido

A forma mais simples de usar é executar o comando `x arp` diretamente:

```bash
x arp
```

::: tip
Este comando equivale a `x arp --auto`. O sistema escolhe automaticamente o modo de saída com base em se a saída predefinida está conectada a um terminal (tty): se estiver, ele abre a aplicação TUI interativo (`--app`); caso contrário, emite a saída no formato TSV (`--tsv`).
:::

## Opções de formato de saída

`x arp` oferece várias opções de formato de saída para atender às diferentes necessidades:

:::: ul
::: li **`--app` (TUI interativa)**
Mostra a tabela ARP numa TUI quando a saída predefinida é um terminal — o padrão nesse caso.
:::
::: li **`--tsv` / `-t`**
Emite TSV, útil para folhas de cálculo ou scripts. Cabeçalhos: `ip, mac, if, suspicious, scope, type, vendor`.
:::
::: li **`--csv` / `-c`**
Igual ao TSV, mas separado por vírgulas.
:::
::: li **`--raw` / `-r`**
Imprime o fluxo ARP em formato bruto.
:::
::::

## Opções avançadas

Além das opções básicas de formato de saída, `x arp` oferece algumas opções avançadas:

:::: ul
::: li **`--all` / `-a`**
Lista todas as entradas, incluindo as linhas de MAC `incomplete` (o padrão pode ocultar algumas).
:::
::: li **`--no-vendor` / `-n`**
Pula a resolução do fabricante, deixando a saída mais silenciosa e rápida.
:::
::::

## Exemplos

Aqui vão alguns exemplos de comandos `x arp`:

:::: ul
::: li **Ver a tabela ARP no modo TUI interativo**

```bash
x arp --app
```
:::
::: li **Emitir a tabela ARP no formato TSV**

```bash
x arp --tsv
```
:::
::: li **Emitir a tabela ARP no formato CSV com todas as entradas**

```bash
x arp --csv --all
```
:::
::: li **Emitir a tabela ARP no formato bruto, sem informações do fabricante**

```bash
x arp --raw --no-vendor
```
:::
::::

## Mais informações

Visita [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp) para mais informações.
