---
url: /pt-br/mod/cb/codeurl.md
---
# x cb codeurl

Obter a URL de origem do Codeberg

## Exemplo

Obter a URL do arquivo raw do README.md do branch padrão do repositório x-cmd/x-cmd

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd
```

Obter a URL do arquivo raw de LICENSE/LICENSE.txt no branch X do repositório x-cmd/x-cmd

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Uso

```sh
x cb codeurl <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | O endereço do recurso que começa com https://codeberg.org |
