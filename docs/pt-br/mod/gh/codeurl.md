---
url: /pt-br/mod/gh/codeurl.md
---
# x gh codeurl

Obter a URL de origem do GitHub

## Exemplo

Obter a URL do arquivo bruto do README.md para o branch padrão do repositório x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

Obter a URL do arquivo bruto de LICENSE/LICENSE.txt no branch X do repositório x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

Obter a URL do arquivo bruto do artigo wiki GitHub-Actions do repositório koalaman/shellcheck

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## Uso

```sh
x gh codeurl <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | O endereço do recurso que começa com https://github.com |
