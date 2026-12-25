---
url: /pt-pt/mod/cwe/info.md
---
# x cwe info

Consultar um ou mais registos CWE por id (descrição completa, fraquezas relacionadas, mitigações, consequências, etc.)

## Exemplos

Apresentar o registo completo do CWE-79 (XSS) como um bloco YAML

```sh
x cwe info CWE-79
```

Forma de id puro (o prefixo `CWE-` é opcional)

```sh
x cwe info 79
```

Consultar vários ids de CWE numa única chamada

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

Emitir uma linha JSON por id

```sh
x cwe info CWE-79 --json
```

Emitir apenas o id canónico (bom para pipelines)

```sh
x cwe info CWE-79 --raw
```

## Utilização

```sh
x cwe info
```