---
url: /pt-br/mod/keyring/unlock.md
---
# x keyring unlock

Opcional, desbloqueio real no macOS; outros sistemas no-op + aviso (gerenciado pelo daemon)


::: tip
Somente macOS: nos demais sistemas quem desbloqueia o chaveiro é o daemon / a sessão de login; não há unlock por linha de comando. No Linux, secret_service / kwallet são desbloqueados automaticamente no login do usuário; o Windows CM, na identificação do usuário. Para forçar um novo desbloqueio, saia da sessão e entre novamente.
:::


## Exemplo

No macOS solicita a senha; nos demais sistemas no-op + aviso

```sh
x keyring unlock
```

Script macOS: envie a senha uma vez para desbloquear

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## Uso

```sh
x keyring unlock
```