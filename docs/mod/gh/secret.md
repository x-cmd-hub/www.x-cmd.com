---
url: /mod/gh/secret.md
---
# x gh secret

GitHub secret management

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | List secrets |
| [x gh secret set](#x-gh-secret-set) | Create or update secrets |
| [x gh secret rm](#x-gh-secret-rm) | Remove secrets |


### x gh secret ls

List secrets


- **Examples**:

List x-cmd organization secrets

```sh
x gh secret ls --org x-cmd
```

- **Usage**:

```sh
x gh secret ls
```

### x gh secret set

Create or update secrets


- **Examples**:

Create or update &lt;org_name&gt; organization action secrets

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

Create or update &lt;owner/repo&gt; repository action secrets

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

Set multiple secrets imported from the ".env" file to &lt;owner/repo&gt; repository action secrets

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **Usage**:

```sh
x gh secret set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target secrets. &lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

Remove secrets


- **Usage**:

```sh
x gh secret rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The secret names |
