---
url: /pt-br/mod/osv/q.md
---
# x osv q

Consultar as vulnerabilidades de um pacote e versão especificados

## Exemplo

Consultar as vulnerabilidades da versão especificada do software

```sh
x osv q -p jq -v 1.7.1
```

Consultar as vulnerabilidades do software especificado

```sh
x osv q -p OSS-Fuzz,jq
```

Consultar as vulnerabilidades relacionadas com o commit especificado

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Uso

```sh
x osv q|query [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | Especificar um pacote |
| `-c`, `--commit` |  | Especificar um commit |
| `-v`, `-version` |  | Especificar uma versão |
