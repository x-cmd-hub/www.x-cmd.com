---
url: /pt-pt/mod/gh/repo-hook.md
---
# x gh repo hook

gestão de webhooks do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | Listar webhooks do repositório |
| [x gh repo hook create](#x-gh-repo-hook-create) | Criar webhook do repositório |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x gh repo hook info](#x-gh-repo-hook-info) | Mostrar informação detalhada do webhook do repositório |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | Remover webhook do repositório |


### x gh repo hook ls

Listar webhooks do repositório


- **Utilização**:

```sh
x gh repo hook ls
```

### x gh repo hook create

Criar webhook do repositório



::: tip
eventos: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Utilização**:

```sh
x gh repo hook create
```

### x gh repo hook edit

Editar a configuração do webhook do repositório



::: tip
eventos: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Utilização**:

```sh
x gh repo hook edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do webhook (obter com `x gh repo hook ls`) |


### x gh repo hook info

Mostrar informação detalhada do webhook do repositório


- **Utilização**:

```sh
x gh repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do webhook (obter com `x gh repo hook ls`) |


### x gh repo hook rm

Remover webhook do repositório


- **Utilização**:

```sh
x gh repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do webhook (obter com `x gh repo hook ls`) |
