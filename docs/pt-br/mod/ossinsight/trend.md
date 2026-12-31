---
url: /pt-br/mod/ossinsight/trend.md
---
# x ossinsight trend

Obter repositórios em alta

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | Listar repositórios em alta |


### x ossinsight trend ls

Listar repositórios em alta


- **Exemplo**:

Listar repositórios em alta (tabela interativa padrão)

```sh
x ossinsight trend ls
```

Obter repositórios em alta dos últimos 7 dias

```sh
x ossinsight trend ls --period 7d
```

Obter repositórios em alta dos últimos 30 dias

```sh
x ossinsight trend ls --period 30d
```

Filtrar pela linguagem Python

```sh
x ossinsight trend ls --language python
```

Listar repositórios em alta em CSV

```sh
x ossinsight trend ls --csv
```

Listar repositórios em alta em JSON

```sh
x ossinsight trend ls --json
```

Obter a segunda página de repositórios em alta

```sh
x ossinsight trend ls --page 2
```

- **Uso**:

```sh
x ossinsight trend ls
```