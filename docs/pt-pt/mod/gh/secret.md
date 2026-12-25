---
url: /pt-pt/mod/gh/secret.md
---
# x gh secret

gestão de GitHub Secrets

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | Listar segredos |
| [x gh secret set](#x-gh-secret-set) | Criar ou atualizar segredos |
| [x gh secret rm](#x-gh-secret-rm) | Remover segredos |


### x gh secret ls

Listar segredos


- **Exemplos**:

Listar os segredos da organização x-cmd

```sh
x gh secret ls --org x-cmd
```

- **Utilização**:

```sh
x gh secret ls
```

### x gh secret set

Criar ou atualizar segredos


- **Exemplos**:

Criar ou atualizar os segredos de action da organização &lt;org_name&gt;

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

Criar ou atualizar os segredos de action do repositório &lt;owner/repo&gt;

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

Definir vários segredos importados do ficheiro ".env" como segredos de action do repositório &lt;owner/repo&gt;

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **Utilização**:

```sh
x gh secret set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Segredos de destino. &lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

Remover segredos


- **Utilização**:

```sh
x gh secret rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nomes dos segredos |
