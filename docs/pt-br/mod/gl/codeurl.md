---
url: /pt-br/mod/gl/codeurl.md
---
# x gl codeurl

Obter a URL de origem do GitLab

## Exemplo

Obter a URL do arquivo bruto do README.md da branch padrão do repositório x-cmd/x-cmd

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd
```

Obter a URL do arquivo bruto de LICENSE/LICENSE.txt no branch X do repositório x-cmd/x-cmd

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Uso

```sh
x gl codeurl <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | O endereço do recurso que começa com https://gitlab.com |
