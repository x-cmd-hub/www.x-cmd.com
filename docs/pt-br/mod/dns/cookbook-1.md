---
url: /pt-br/mod/dns/cookbook-1.md
---

# x dns - gerenciador do Sistema de Nomes de Domínio (DNS)

O módulo `x dns` oferece um conjunto de ferramentas de linha de comando práticas para gerenciar a configuração do seu Sistema de Nomes de Domínio (DNS). Você pode ver rapidamente a configuração de DNS atual, listar os endereços de DNS disponíveis e renovar o cache de DNS com comandos simples.

## Ver a configuração de DNS atual

Use o comando `x dns` ou `x dns current` para ver rápido a configuração de DNS atual do seu sistema:

```bash
x dns
```

Ou

```bash
x dns current
```

Esse comando exibe informações como os endereços de servidor DNS em uso pelo seu sistema.


## Listar os endereços de DNS disponíveis

Use o comando `x dns ls` para listar todos os endereços de DNS disponíveis no sistema:

```bash
x dns ls
```

Por padrão, esse comando exibe os resultados em formato de tabela. Você pode usar os parâmetros a seguir para imprimir os resultados em formatos diferentes:

:::::ul
::::li `--json`: imprime os resultados no formato JSON.
::::
::::li `--yml`: imprime os resultados no formato YAML.
::::
::::li `--csv`: imprime os resultados no formato CSV.

Por exemplo, para imprimir os resultados em JSON:

```bash
x dns ls --json
```

::: tip
Usar o parâmetro `--json` facilita o processamento dos resultados em scripts.
:::
::::
:::::

## Renovar o cache de DNS

Use o comando `x dns refresh` para renovar o cache de DNS do sistema:

```bash
x dns refresh
```

Essa operação garante que o seu sistema use os registros de DNS mais recentes.


## Definir a configuração de DNS (TODO)

O comando `x dns set` está em desenvolvimento. Versões futuras vão suportar a funcionalidade de definir a configuração de DNS.


## Mais informações

Visite nossa página inicial para mais informações: [https://x-cmd.com](https://x-cmd.com)


## Exemplos

Aqui vão alguns exemplos de comandos `x dns` e as respectivas saídas (a saída pode variar de sistema para sistema):

**(Supondo que o sistema use atualmente 8.8.8.8 e 8.8.4.4 como servidores DNS)**

**`x dns` ou `x dns current`:**

```
Current DNS Servers:
  8.8.8.8
  8.8.4.4
```

**`x dns ls:`**

```
+-----------------+-----------------+
| Name            | Address          |
+-----------------+-----------------+
| Google Public DNS | 8.8.8.8         |
| Google Public DNS | 8.8.4.4         |
| ...             | ...              |
+-----------------+-----------------+
```

**`x dns ls --json`:**

```json
[
  {
    "Name": "Google Public DNS",
    "Address": "8.8.8.8"
  },
  {
    "Name": "Google Public DNS",
    "Address": "8.8.4.4"
  },
  // ...
]
```


**(Observação: as saídas de exemplo acima servem apenas como referência. A saída real pode variar conforme a configuração do seu sistema.)**
