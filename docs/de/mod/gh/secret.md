---
url: /de/mod/gh/secret.md
---
# x gh secret

GitHub-Secrets-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | Secrets auflisten |
| [x gh secret set](#x-gh-secret-set) | 创建或更新 secrets |
| [x gh secret rm](#x-gh-secret-rm) | 移除 secrets |


### x gh secret ls

Secrets auflisten


- **Beispiele**:

x-cmd 组织的 secrets 列表

```sh
x gh secret ls --org x-cmd
```

- **Verwendung**:

```sh
x gh secret ls
```

### x gh secret set

创建或更新 secrets


- **Beispiele**:

创建或更新 &lt;org_name&gt; 组织的 action secrets

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

创建或更新 &lt;owner/repo&gt; 仓库的 action secrets

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

从 ".env" 文件导入多个 secrets 并设置到 &lt;owner/repo&gt; 仓库的 action secrets

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **Verwendung**:

```sh
x gh secret set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | 目标 secrets。&lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

移除 secrets


- **Verwendung**:

```sh
x gh secret rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | secret 的名称 |
