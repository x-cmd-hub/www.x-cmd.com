---
url: /pt-br/mod/keyring/backend.md
---
# x keyring backend

Trocar ou consultar o backend do sistema operacional (keychain / secret_service / kwallet / windows / null)


::: tip
Prioridade: variável de ambiente &gt; arquivo marcador &gt; detecção do sistema operacional (Darwin = keychain, Linux = secret_service, Windows = Credential Manager local).
:::

::: tip
Backend `windows`: armazena no Credential Manager do Windows (`x keyring backend set windows`); a primeira chamada tem ~1 s de partida a frio, o que é aceitável para acessos pouco frequentes.
:::

::: tip
`null` = desabilitar o chaveiro; útil para CI / sandbox.
:::


## Exemplo

Listar os backends disponíveis

```sh
x keyring backend ls
```

Mostrar o backend ativo

```sh
x keyring backend get
```

Fixar em secret_service

```sh
x keyring backend set secret_service
```

Fixar no Windows Credential Manager

```sh
x keyring backend set windows
```

Desativar o chaveiro por completo (recusa todas as operações)

```sh
x keyring backend set null
```

## Uso

```sh
x keyring backend
```