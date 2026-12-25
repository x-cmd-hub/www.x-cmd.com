---
url: /pt-pt/mod/keyring/set.md
---
# x keyring set

Guardar uma palavra-passe no porta-chaves; o namespace predefinido é x-cmd-&lt;UID&gt;. Envia a palavra-passe pelo stdin (ou pelo prompt silencioso do tty)


::: tip
Ordem posicional: primeiro o service, depois a palavra-passe opcional. O namespace já não é posicional — é passado por `--ns`.
:::


## Exemplos

Prompt silencioso no tty para a palavra-passe

```sh
x keyring set github alice
```

Envia pelo stdin num script (dá preferência a printf, não a echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

Substituir o namespace predefinido para que o deploy-bot tenha o seu próprio espaço

```sh
x keyring set --ns deploy-bot github alice
```

## Utilização

```sh
x keyring set [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |
| `#2` | password (omite para ler do stdin / do prompt do tty) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (predefinição x-cmd-&lt;UID&gt;) |
