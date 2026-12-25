---
url: /pt-pt/mod/kev/cookbook-1.md
---

# x kev - ferramenta de consulta de Vulnerabilidades Exploradas Conhecidas (KEV)

## Introdução

O módulo `x kev` é uma ferramenta de linha de comandos para consultar o catálogo de Vulnerabilidades Exploradas Conhecidas (KEV). Esta ferramenta oferece duas funções principais: listar todas as vulnerabilidades do KEV e listar as N vulnerabilidades mais importantes do KEV.

## Uso

O módulo `x kev` aceita os seguintes subcomandos:

### Comando `ls`

Lista todas as vulnerabilidades do catálogo KEV.

```bash
x kev ls
```

Esse comando imprime todas as informações de vulnerabilidades do catálogo KEV.

### Comando `top`

Lista as N vulnerabilidades mais importantes do catálogo KEV.

```bash
x kev top <number>
```

Onde `<number>` é o número de vulnerabilidades a listar. Por exemplo, para listar as 100 vulnerabilidades mais importantes, usa:

```bash
x kev top 100
```

Esse comando imprime as informações sobre as N vulnerabilidades mais importantes do catálogo KEV.

## Exemplos de uso

Estes são alguns exemplos de uso do módulo `x kev`:

::::ul
:::li Listar todas as vulnerabilidades do KEV
```bash
x kev ls
```
Esse comando lista todas as vulnerabilidades do catálogo KEV.
:::

:::li Listar as 100 vulnerabilidades mais importantes do KEV
```bash
x kev top 100
```
Esse comando lista as 100 vulnerabilidades de maior impacto do catálogo KEV.
:::
::::

::: tip
O catálogo KEV vem da CISA (Cybersecurity and Infrastructure Security Agency) e traz informações sobre vulnerabilidades que já foram confirmadas como exploradas na prática.
:::

## Mais informações

Visita nossa página inicial [https://x-cmd.com](https://x-cmd.com) para mais informações.
