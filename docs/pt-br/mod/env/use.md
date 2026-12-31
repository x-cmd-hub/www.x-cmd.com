---
url: /pt-br/mod/env/use.md
---
# x env use

Adicionar o pacote especificado ao ambiente do usuário. Com base em `x pkg use`.

## Exemplo

Configurar o uso de node no ambiente do usuário

```sh
x env use node
```

Configurar o ambiente do usuário para usar a versão 1.17.13 do go, a versão pypy3.9-v7.3.9 do python e a versão v18.12.0 do node

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

Atualizar todos os pacotes usados no ambiente do usuário para a versão padrão

```sh
x env use --upgrade --all
```

Atualizar os pacotes jq, yq e fzf usados no ambiente do usuário para a versão padrão

```sh
x env use --upgrade jq yq fzf
```

## Uso

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | pacote e a sua versão, formato: &lt;nome do pacote&gt;[=&lt;versão&gt;] |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x env use --upgrade](#x-env-use-upgrade) | atualiza a versão do pacote especificado usado no ambiente global, por padrão para a versão 'default' |


### x env use --upgrade

atualiza a versão do pacote especificado usado no ambiente global, por padrão para a versão 'default'


- **Exemplo**:

Atualizar todos os pacotes usados no ambiente do usuário para a versão padrão

```sh
x env use --upgrade --all
```

Atualizar os pacotes jq, yq e fzf usados no ambiente do usuário para a versão padrão

```sh
x env use --upgrade jq yq fzf
```

- **Uso**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Pacote e sua versão, formato: &lt;nome_do_pacote&gt;[=&lt;versão_a_atualizar&gt;] |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x env use --upgrade --all](#x-env-use-upgrade-all) | Atualiza as versões de todos os pacotes no ambiente global |


### x env use --upgrade --all

Atualiza as versões de todos os pacotes no ambiente global


- **Uso**:

```sh
x env use --upgrade --all
```