---
url: /pt-pt/mod/seq.md
---
# x seq

Gera sequências de números com a mesma funcionalidade do GNU seq, mas com uma sintaxe de intervalo compacta separada por dois pontos (`start:step:end`) e a possibilidade de invocar comandos do shell ou injetar funções para cada elemento.



Diferenças em relação ao GNU seq:
- Usa `:` como separador de intervalo — `x seq 1:10` em vez de `seq 1 10`
- Suporta invocação do shell — passe uma expressão de shell, o comando `eval` ou o nome de uma função para processar cada número
- Suporta código awk embutido — escreva `{ ... }` para usar o awk na iteração e no processamento
- Loop de shell puro por padrão — sem sobrecarga de processos externos, ideal para intervalos pequenos


::: tip
No modo awk, a variável de laço é `e`. Escreva `{ print e ** 2; }` para imprimir quadrados.
:::

::: tip
Use o prefixo `awk` para passar um programa awk completo com blocos BEGIN/END: `x seq awk 1:10 '...'`.
:::

::: tip
Sintaxe de intervalo: `end` → 1 até end; `start:end` → start até end (passo automático); `start:step:end` → controle total.
:::

::: tip
Sequências decrescentes são detectadas automaticamente: `x seq 10:1` gera 10, 9, …, 1 (o passo passa a -1).
:::

::: tip
Por padrão usa um loop de shell puro (sem comando externo) — evita a sobrecarga de inicialização de processos para intervalos pequenos. Use o modo awk `{ ... }` para grandes conjuntos de dados ou processamento complexo.
:::

::: tip
A sequência decrescente é detectada automaticamente (ex.: `x seq 10:1` gera de 10 a 1). O GNU seq exige um passo negativo explícito (`seq 10 -1 1`) — `seq 10 1` não produz saída. O BSD seq infere a direção assim como `x seq`.
:::


## Exemplos

Imprime os números de 1 a 10 (o mesmo que `seq 1 10`).

```sh
x seq 10
```

Imprime os números de 5 a 10.

```sh
x seq 5:10
```

Imprime os números de 10 a 1 em ordem decrescente (passo automático -1).

```sh
x seq 10:1
```

Imprime os números 0, 5, 10, …, 50 com passo 5.

```sh
x seq 0:5:50
```

Imprime os quadrados de 1 a 10 usando código awk embutido.

```sh
x seq 1:10 '{ print e ** 2; }'
```

Imprime quadrados usando uma expressão aritmética do shell.

```sh
x seq 1:10 '"$((e**2))"'
```

Imprime os números 001 a 010 com preenchimento por zeros.

```sh
x seq 1:10 eval 'printf "%03d\n" "$e"'
```

Usa uma função do shell para processar cada número.

```sh
pow(){ printf "%s\n" "$((e**2))"; }; x seq 1:10 pow
```

Modo awk completo com bloco BEGIN — acumula A durante a iteração.

```sh
x seq awk 1:10 '{ print (A+=10) "\t" e }; BEGIN{ A=1; }'
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x seq awk](/pt-pt/mod/seq/awk.md) | Use `x seq awk <range> '<awk-body>'` para executar um programa awk completo. A iteração é conduzida internamente pelo awk. O corpo do awk deve definir o corpo de uma função `iter(e)` (padrão: `{ print e; }`). Você também pode incluir blocos BEGIN/END para a preparação e o encerramento. |
