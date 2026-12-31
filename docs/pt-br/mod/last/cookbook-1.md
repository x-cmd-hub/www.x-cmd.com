---
url: /pt-br/mod/last/cookbook-1.md
---

# x last - Ver registros de login/logout do usuário e reinicialização do sistema

O comando `x last` serve para ver os registros recentes de login e logout do usuário, bem como os registros de reinicialização do sistema. Ele suporta múltiplos formatos de saída (JSON, CSV) e visões (visão em árvore), o que facilita para o usuário visualizar e analisar rapidamente as informações de login/logout.

## Início rápido

Aqui estão alguns exemplos comuns do comando `x last`:

::::ul
:::li Ver registros recentes de login e logout do usuário
```bash
x last
```
:::

:::li Ver no formato CSV
```bash
x last --csv
```
:::

:::li Ver no formato JSON
```bash
x last --json
```
:::

:::li Ver registros de reinicialização do sistema
```bash
x last --reboot
```
:::

:::li Agrupar por reinicialização e exibir em árvore
```bash
x last --tree
```
:::
::::

## Formatos de saída e visões

O comando `x last` suporta os seguintes formatos de saída e visões:

::::ul
:::li Formato padrão
Exibe os horários de login e logout do usuário, nomes de usuário e outras informações em um formato de tabela fácil de ler
:::

:::li Formato JSON (`--json`)
Emite os dados em formato JSON para facilitar o processamento e a análise por programas
:::

:::li Formato CSV (`--csv`)
Emite os dados em formato CSV para facilitar a importação em planilhas
:::

:::li Visão em árvore (`--tree`)
Agrupa os registros de login e logout por reinicialização do sistema e os exibe em uma estrutura de árvore, mostrando com clareza as atividades de login de cada ciclo de reinicialização
:::
::::

## Uso com outros comandos

O comando `x last` pode ser combinado com outros comandos do `x-cmd`. Por exemplo, você pode combiná-lo com o `x grep` para filtrar os registros de login de usuários específicos.

::: tip
Combinar com o `x grep` permite localizar rapidamente o histórico de login de usuários específicos
:::

## Mais informações

O comando `x last` oferece uma funcionalidade rica para ajudar você a entender melhor as atividades de login do sistema. Visita [https://x-cmd.com](https://x-cmd.com) para mais informações.
