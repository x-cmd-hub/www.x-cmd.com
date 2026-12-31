---
url: /pt-br/mod/umami/me.md
---
# x umami me

Obter informações do usuário atual, equipes e sites

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x umami me ls](#x-umami-me-ls) | Obter informações do usuário, equipes ou sites |


### x umami me ls

Obter informações do usuário, equipes ou sites


- **Exemplo**:

Obter informações do usuário atual

```sh
x umami me ls --me
```

Obter a lista de equipes do usuário

```sh
x umami me ls --teams
```

Obter a lista de sites do usuário

```sh
x umami me ls --websites
```

Obter informações do usuário em formato JSON

```sh
x umami me ls --me --json
```

Obter equipes em formato JSON

```sh
x umami me ls --teams --json
```

Obter sites em formato JSON

```sh
x umami me ls --websites --json
```

- **Uso**:

```sh
x umami me ls
```