---
url: /pt-br/mod/apt.md
---
# x apt

Ferramenta de aprimoramento do comando apt do Debian/Ubuntu.

Fornece interface interativa, gerenciamento de espelhos, configurações de proxy, verificação de vulnerabilidades e muito mais.

Encapsula comandos que exigem privilégios sudo para garantir o formato unificado `x apt <subcmd>`.

## Exemplo

Usar o aplicativo interativo para pesquisar todos os pacotes disponíveis

```sh
x apt
```

Definir a fonte do espelho apt como o espelho da Universidade Tsinghua (TUNA)

```sh
x apt mirror set tuna
```

Listar as fontes de espelho disponíveis

```sh
x apt mirror ls
```

Instalar curl usando o apt

```sh
x apt install curl
```

Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências dos pacotes de software instalados

```sh
x apt osv
```

Atualizar a lista de pacotes disponíveis

```sh
x apt update
```

## Uso

```sh
x apt [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende os subcomandos ou opções do `apt` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x apt osv](/pt-br/mod/apt/osv.md) | Usar o OSV-Scanner para verificar vulnerabilidades existentes nas dependências dos pacotes de software instalados |
| [x apt mirror](/pt-br/mod/apt/mirror.md) | Definir o espelho do apt para Debian/Ubuntu |
| [x apt proxy](/pt-br/mod/apt/proxy.md) | Exibir ou alterar o proxy atual usado pelo apt |
| [x apt fz](/pt-br/mod/apt/fz.md) | Usar o fzf como interface interativa para selecionar os aplicativos que deseja instalar |
| [x apt install](/pt-br/mod/apt/install.md) | Instalar software ou aplicativos |
| [x apt ls](/pt-br/mod/apt/ls.md) | Listar o software instalado |
| [x apt la](/pt-br/mod/apt/la.md) | Listar o software instalável, equivalente a `x apt ls -A` |
