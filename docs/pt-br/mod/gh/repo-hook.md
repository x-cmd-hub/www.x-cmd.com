---
url: /pt-br/mod/gh/repo-hook.md
---
# x gh repo hook

gestão de webhooks do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | Listar webhooks do repositório |
| [x gh repo hook create](#x-gh-repo-hook-create) | Criar webhook do repositório |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x gh repo hook info](#x-gh-repo-hook-info) | Mostrar informação detalhada do webhook do repositório |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | Remover webhook do repositório |


### x gh repo hook ls

Listar webhooks do repositório


- **Uso**:

```sh
x gh repo hook ls
```

### x gh repo hook create

Criar webhook do repositório



::: tip
eventos: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Uso**:

```sh
x gh repo hook create
```

### x gh repo hook edit

Editar a configuração do webhook do repositório



::: tip
eventos: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Uso**:

```sh
x gh repo hook edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do webhook (obter com `x gh repo hook ls`) |


### x gh repo hook info

Mostrar informação detalhada do webhook do repositório


- **Uso**:

```sh
x gh repo hook info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do webhook (obter com `x gh repo hook ls`) |


### x gh repo hook rm

Remover webhook do repositório


- **Uso**:

```sh
x gh repo hook rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do webhook (obter com `x gh repo hook ls`) |
