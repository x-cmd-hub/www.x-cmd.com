---
url: /pt-pt/mod/sudo.md
---
# x sudo

Encapsula sudo/doas/su para executar comandos com privilégios elevados,

preservando o PATH e as variáveis de ambiente do usuário no processo

privilegiado.


::: tip Ordem de reserva: prefere sudo, depois doas e por fim su.
Se a autenticação do sudo falhar, pergunta se deve tentar novamente com su.
:::

::: tip su vs sudo: su é executado via `su <user> -s /bin/sh <script>`, exige a
senha de root (não a senha do usuário) e por padrão muda para root.

Use --suuser para especificar um usuário; por padrão é root.
:::

::: tip Por que x sudo em vez do sudo puro: por exemplo, você instalou o jq via
`x env use jq` em HOME, `sudo jq` falha com "command not found" porque o sudo

redefine o PATH. `x sudo jq` funciona porque o PATH é preservado. O mesmo vale

para qualquer software instalado sob HOME (node, python, etc.).
:::


## Exemplos

Editar o arquivo hosts do sistema com privilégios de root

```sh
x sudo vim /etc/hosts
```

Atualizar o índice de pacotes (escolhe automaticamente sudo/doas/su)

```sh
x sudo apt update
```

Executar como um usuário específico usando su

```sh
x sudo --suuser admin whoami
```

Executar um comando do x-cmd com sudo (preservando o PATH)

```sh
x sudo hostname set myhost
```

## Utilização

```sh
x sudo <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Comando e argumentos a serem executados com privilégios elevados |
