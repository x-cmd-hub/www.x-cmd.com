---
url: /pt-pt/mod/keyring/backend.md
---
# x keyring backend

Trocar ou consultar o backend do sistema operativo (keychain / secret_service / kwallet / windows / null)


::: tip
Prioridade: variável de ambiente &gt; ficheiro marcador &gt; deteção do sistema operativo (Darwin = keychain, Linux = secret_service, Windows = Credential Manager local).
:::

::: tip
Backend `windows`: armazena no Credential Manager do Windows (`x keyring backend set windows`); a primeira chamada tem ~1 s de arranque a frio, o que é aceitável para acessos pouco frequentes.
:::

::: tip
`null` = desativar o porta-chaves; útil para CI / sandbox.
:::


## Exemplos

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

Desativar o porta-chaves por completo (recusa todas as operações)

```sh
x keyring backend set null
```

## Utilização

```sh
x keyring backend
```