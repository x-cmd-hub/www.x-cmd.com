---
url: /pt-pt/mod/keyring/unlock.md
---
# x keyring unlock

Opcional, desbloqueio real no macOS; noutros sistemas no-op + aviso (gerido pelo daemon)


::: tip
Apenas macOS: nos restantes sistemas quem desbloqueia o porta-chaves é o daemon / a sessão de login; não há unlock pela linha de comandos. No Linux, secret_service / kwallet são desbloqueados automaticamente no login do utilizador; o Windows CM, na identificação do utilizador. Para forçar um novo desbloqueio, termina a sessão e volta a iniciá-la.
:::


## Exemplos

No macOS pede a palavra-passe; nos restantes sistemas no-op + aviso

```sh
x keyring unlock
```

Script macOS: envia a palavra-passe uma vez para desbloquear

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## Utilização

```sh
x keyring unlock
```