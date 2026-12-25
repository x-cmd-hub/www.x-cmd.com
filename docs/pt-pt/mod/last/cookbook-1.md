---
url: /pt-pt/mod/last/cookbook-1.md
---

# x last - Ver registos de login/logout do utilizador e reinicialização do sistema

O comando `x last` serve para ver os registos recentes de login e logout do utilizador, bem como os registos de reinicialização do sistema. Ele tem suporte a múltiplos formatos de saída (JSON, CSV) e visões (visão em árvore), o que facilita para o utilizador visualizar e analisar rapidamente as informações de login/logout.

## Início rápido

Aqui estão alguns exemplos comuns do comando `x last`:

::::ul
:::li Ver registos recentes de login e logout do utilizador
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

:::li Ver registos de reinicialização do sistema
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

O comando `x last` tem suporte aos seguintes formatos de saída e visões:

::::ul
:::li Formato predefinido
Exibe os horários de login e logout do utilizador, nomes de utilizador e outras informações num formato de tabela fácil de ler
:::

:::li Formato JSON (`--json`)
Emite os dados em formato JSON para facilitar o processamento e a análise por programas
:::

:::li Formato CSV (`--csv`)
Emite os dados em formato CSV para facilitar a importação em folhas de cálculo
:::

:::li Visão em árvore (`--tree`)
Agrupa os registos de login e logout por reinicialização do sistema e os exibe numa estrutura de árvore, mostrando com clareza as atividades de login de cada ciclo de reinicialização
:::
::::

## Uso com outros comandos

O comando `x last` pode ser combinado com outros comandos do `x-cmd`. Por exemplo, tu podes combiná-lo com o `x grep` para filtrar os registos de login de utilizadores específicos.

::: tip
Combinar com o `x grep` permite localizar rapidamente o histórico de login de utilizadores específicos
:::

## Mais informações

O comando `x last` oferece uma funcionalidade rica para ajudar-te a entender melhor as atividades de login do sistema. Visita [https://x-cmd.com](https://x-cmd.com) para mais informações.
