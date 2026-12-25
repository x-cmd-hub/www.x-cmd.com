---
url: /pt-pt/mod/keyring.md
---
# x keyring

Nota local cifrada ao nível do sistema: guarda chaves / credenciais / informações críticas (tokens de API / chaves privadas SSH / palavras-passe de bases de dados / certificados TLS / contas de serviço / quaisquer dados sensíveis que não queiras em texto simples) no armazenamento de credenciais cifrado nativo do sistema operativo (macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager), protegido pela segurança do sistema, com cifragem em repouso na máquina local. Acessível entre shells e sessões sem ficheiros .env nem histórico da shell. O namespace predefinido é x-cmd-&lt;UID&gt;. Para autenticação por acesso / aprovação de rede / sincronização entre dispositivos, usa op/bw/vault.


::: tip
Âmbito de utilização: local + cifragem ao nível do sistema + dados em repouso = pequena nota cifrada. Serve para: tudo o que não queiras em texto simples — tokens de API / chaves privadas SSH / palavras-passe de bases de dados / códigos de recuperação / certificados cliente TLS / contas de serviço. Não serve para: autenticação por acesso / aprovação de rede (`op/bw/vault`) / sincronização entre dispositivos (iCloud Keychain via `cget/cset/cls`, ou outra ferramenta).
:::

::: tip
Namespace por UID: `--ns` tem como predefinição x-cmd-&lt;UID&gt;. Scripts com o mesmo UID substituem-se uns aos outros (vence a última escrita). Para espaços independentes, dá a cada um o seu próprio `--ns` (por exemplo, `--ns deploy-bot`, `--ns ci-runner`).
:::

::: tip
Entrada do `set`: usa `printf '%s' "$pw" | x keyring set ...` (evita `echo`, que acrescenta uma quebra de linha no final), ou o prompt silencioso no tty. Uma palavra-passe vazia é rejeitada.
:::

::: tip
Scripts com o mesmo UID podem despejar todas as tuas entradas: macOS `security find-generic-password -w`, Linux `secret-tool search` + DBus, Windows `CredEnumerate`. O x keyring não bloqueia essa camada: o modelo do sistema operativo é o mesmo nos três. Não guardes entradas críticas no porta-chaves do sistema operativo; usa op/bw/vault para o que for realmente sensível.
:::

::: tip
`lock` / `unlock` só bloqueia de facto no macOS; noutros sistemas é o daemon / a sessão de login que faz a gestão, sem CLI. **O fluxo principal é a cifragem em repouso; lock/unlock é opcional.**
:::


## Exemplos

Persistir: guardar o token / a chave privada / a informação crítica na entrada (github, alice) do porta-chaves

```sh
x keyring set github alice
```

Recuperar: $(x keyring get github alice) dentro de um script lê o segredo diretamente

```sh
x keyring get github alice
```

Com script: envia a palavra-passe pelo stdin para não deixar texto simples no histórico da shell

```sh
printf '%s' "$pw" | x keyring set github alice
```

Auditar: listar que entradas tenho armazenadas

```sh
x keyring ls
```

Opcional: bloqueio real do porta-chaves no macOS; Linux / Windows são geridos pelo daemon, no-op + aviso

```sh
x keyring lock
```

iCloud Keychain (macOS): igual a `set`, mas sincronizado com dispositivos Apple

```sh
x keyring cset github alice
```

Troca de backend: no Linux SecretService / KWallet, no macOS Keychain

```sh
x keyring backend set secret_service
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x keyring get](/pt-pt/mod/keyring/get.md) | Recuperar do porta-chaves uma palavra-passe já armazenada |
| [x keyring get_](/pt-pt/mod/keyring/get_.md) | get orientado para scripts: guarda numa variável; para um round-trip byte a byte dentro de scripts |
| [x keyring set](/pt-pt/mod/keyring/set.md) | Guardar uma palavra-passe no porta-chaves; o namespace predefinido é x-cmd-&lt;UID&gt;. Envia a palavra-passe pelo stdin (ou pelo prompt silencioso do tty) |
| [x keyring ls](/pt-pt/mod/keyring/ls.md) | Listar entradas (UID atual por predefinição); a saída é service&lt;TAB&gt;namespace |
| [x keyring rm](/pt-pt/mod/keyring/rm.md) | Eliminar uma entrada |
| [x keyring lock](/pt-pt/mod/keyring/lock.md) | Opcional, bloqueio real no macOS; noutros sistemas no-op + aviso |
| [x keyring unlock](/pt-pt/mod/keyring/unlock.md) | Opcional, desbloqueio real no macOS; noutros sistemas no-op + aviso (gerido pelo daemon) |
| [x keyring cget](/pt-pt/mod/keyring/cget.md) | Leitura do iCloud Keychain (apenas macOS; `c` = cloud): contorna o porta-chaves de login e sincroniza entre dispositivos Apple |
| [x keyring cget_](/pt-pt/mod/keyring/cget_.md) | cget orientado para scripts: leitura do iCloud Keychain para uma variável; para um round-trip byte a byte dentro de scripts |
| [x keyring cset](/pt-pt/mod/keyring/cset.md) | Escrita no iCloud Keychain (apenas macOS): sincroniza com dispositivos Apple |
| [x keyring cls](/pt-pt/mod/keyring/cls.md) | Listagem do iCloud Keychain (apenas macOS) |
| [x keyring crm](/pt-pt/mod/keyring/crm.md) | Eliminação do iCloud Keychain (apenas macOS) |
| [x keyring backend](/pt-pt/mod/keyring/backend.md) | Trocar ou consultar o backend do sistema operativo (keychain / secret_service / kwallet / windows / null) |
