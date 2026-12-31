---
url: /pt-br/mod/keyring/set.md
---
# x keyring set

Gravar uma senha no chaveiro; o namespace padrão é x-cmd-&lt;UID&gt;. Envie a senha pela stdin (ou pelo prompt silencioso do tty)


::: tip
Ordem posicional: primeiro o service, depois a senha opcional. O namespace não é mais posicional — ele passa por `--ns`.
:::


## Exemplo

Prompt silencioso no tty para a senha

```sh
x keyring set github alice
```

Envie pela stdin em um script (prefira printf, não echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

Sobrescrever o namespace padrão para que deploy-bot tenha seu próprio espaço

```sh
x keyring set --ns deploy-bot github alice
```

## Uso

```sh
x keyring set [FLAGS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |
| `#2` | password (omita para ler de stdin / do prompt do tty) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-&lt;UID&gt;) |
