---
url: /pt-pt/mod/sudo.md
---
# x sudo

Encapsula sudo/doas/su para executar comandos com privilégios elevados,

preservando o PATH e as variáveis de ambiente do utilizador no processo

privilegiado.


::: tip Ordem de recurso: prefere sudo, depois doas e por fim su.
Se a autenticação do sudo falhar, pergunta se deve tentar novamente com su.
:::

::: tip su vs sudo: o su é executado através de `su <user> -s /bin/sh <script>`, exige a
palavra-passe de root (não a palavra-passe do utilizador) e por defeito muda para root.

Usa --suuser para especificar um utilizador; por defeito é root.
:::

::: tip Porquê x sudo em vez do sudo simples: por exemplo, instalaste o jq através de
`x env use jq` em HOME, `sudo jq` falha com "command not found" porque o sudo

repõe o PATH. `x sudo jq` funciona porque o PATH é preservado. O mesmo se aplica

a qualquer software instalado sob HOME (node, python, etc.).
:::


## Exemplos

Editar o ficheiro hosts do sistema com privilégios de root

```sh
x sudo vim /etc/hosts
```

Atualizar o índice de pacotes (escolhe automaticamente sudo/doas/su)

```sh
x sudo apt update
```

Executar como um utilizador específico usando su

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
| `#n` | Comando e argumentos a executar com privilégios elevados |
