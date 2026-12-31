---
url: /pt-br/mod/keyring.md
---
# x keyring

Nota local criptografada em nível de sistema: guarde chaves / credenciais / informações críticas (tokens de API / chaves privadas SSH / senhas de banco de dados / certificados TLS / contas de serviço / quaisquer dados sensíveis que você não queira em texto puro) no armazenamento de credenciais criptografado nativo do sistema operacional (macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager), protegido pela segurança do sistema, com criptografia em repouso na máquina local. Acessível entre shells e sessões sem arquivos .env nem histórico do shell. O namespace padrão é x-cmd-&lt;UID&gt;. Para autenticação por acesso / aprovação de rede / sincronização entre dispositivos, use op/bw/vault.


::: tip
Escopo de uso: local + criptografia em nível de sistema + dados em repouso = nota criptografada pequena. Serve para: tudo que você não queira em texto puro — tokens de API / chaves privadas SSH / senhas de banco de dados / códigos de recuperação / certificados cliente TLS / contas de serviço. Não serve para: autenticação por acesso / aprovação de rede (`op/bw/vault`) / sincronização entre dispositivos (iCloud Keychain via `cget/cset/cls`, ou outra ferramenta).
:::

::: tip
Namespace por UID: `--ns` tem como padrão x-cmd-&lt;UID&gt;. Scripts com o mesmo UID sobrescrevem uns aos outros (vence a última gravação). Para espaços independentes, dê a cada um seu próprio `--ns` (por exemplo, `--ns deploy-bot`, `--ns ci-runner`).
:::

::: tip
Entrada do `set`: use `printf '%s' "$pw" | x keyring set ...` (evite `echo`, que adiciona quebra de linha no final), ou o prompt silencioso no tty. Senha vazia é rejeitada.
:::

::: tip
Scripts com o mesmo UID podem despejar todas as suas entradas: macOS `security find-generic-password -w`, Linux `secret-tool search` + DBus, Windows `CredEnumerate`. O x keyring não bloqueia essa camada: o modelo do sistema operacional é o mesmo nos três. Não guarde entradas críticas no chaveiro do sistema operacional; use op/bw/vault para o que for realmente sensível.
:::

::: tip
`lock` / `unlock` só bloqueia de verdade no macOS; em outros sistemas é o daemon / a sessão de login que gerencia, sem CLI. **O fluxo principal é a criptografia em repouso; lock/unlock é opcional.**
:::


## Exemplo

Persistir: gravar o token / a chave privada / a informação crítica na entrada (github, alice) do chaveiro

```sh
x keyring set github alice
```

Recuperar: $(x keyring get github alice) dentro de um script lê o segredo diretamente

```sh
x keyring get github alice
```

Com script: envie a senha pela stdin para não deixar texto puro no histórico do shell

```sh
printf '%s' "$pw" | x keyring set github alice
```

Auditar: listar quais entradas eu tenho armazenado

```sh
x keyring ls
```

Opcional: bloqueio real do chaveiro no macOS; Linux / Windows são gerenciados pelo daemon, no-op + aviso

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x keyring get](/pt-br/mod/keyring/get.md) | Recuperar do chaveiro uma senha já armazenada |
| [x keyring get_](/pt-br/mod/keyring/get_.md) | get voltado a scripts: grava em uma variável; para um round-trip byte a byte dentro de scripts |
| [x keyring set](/pt-br/mod/keyring/set.md) | Gravar uma senha no chaveiro; o namespace padrão é x-cmd-&lt;UID&gt;. Envie a senha pela stdin (ou pelo prompt silencioso do tty) |
| [x keyring ls](/pt-br/mod/keyring/ls.md) | Listar entradas (UID atual por padrão); a saída é service&lt;TAB&gt;namespace |
| [x keyring rm](/pt-br/mod/keyring/rm.md) | Excluir uma entrada |
| [x keyring lock](/pt-br/mod/keyring/lock.md) | Opcional, bloqueio real no macOS; outros sistemas no-op + aviso |
| [x keyring unlock](/pt-br/mod/keyring/unlock.md) | Opcional, desbloqueio real no macOS; outros sistemas no-op + aviso (gerenciado pelo daemon) |
| [x keyring cget](/pt-br/mod/keyring/cget.md) | Leitura do iCloud Keychain (somente macOS; `c` = cloud): contorna o chaveiro de login e sincroniza entre dispositivos Apple |
| [x keyring cget_](/pt-br/mod/keyring/cget_.md) | cget voltado a scripts: leitura do iCloud Keychain em uma variável; para um round-trip byte a byte dentro de scripts |
| [x keyring cset](/pt-br/mod/keyring/cset.md) | Gravação no iCloud Keychain (somente macOS): sincroniza com dispositivos Apple |
| [x keyring cls](/pt-br/mod/keyring/cls.md) | Listagem do iCloud Keychain (somente macOS) |
| [x keyring crm](/pt-br/mod/keyring/crm.md) | Exclusão do iCloud Keychain (somente macOS) |
| [x keyring backend](/pt-br/mod/keyring/backend.md) | Trocar ou consultar o backend do sistema operacional (keychain / secret_service / kwallet / windows / null) |
