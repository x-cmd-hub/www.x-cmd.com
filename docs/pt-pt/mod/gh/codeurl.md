---
url: /pt-pt/mod/gh/codeurl.md
---
# x gh codeurl

Obter o URL de origem do GitHub

## Exemplos

Obter o URL do ficheiro em bruto do README.md para o branch predefinido do repositório x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

Obter o URL do ficheiro em bruto de LICENSE/LICENSE.txt no branch X do repositório x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

Obter o URL do ficheiro em bruto do artigo wiki GitHub-Actions do repositório koalaman/shellcheck

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## Utilização

```sh
x gh codeurl <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | O endereço do recurso que começa por https://github.com |
