---
url: /pt-pt/mod/env/use.md
---
# x env use

Adicionar o pacote especificado ao ambiente do utilizador. Com base em `x pkg use`.

## Exemplos

Configurar a utilização de node no ambiente do utilizador

```sh
x env use node
```

Configurar o ambiente do utilizador para usar a versão 1.17.13 do go, a versão pypy3.9-v7.3.9 do python e a versão v18.12.0 do node

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

Atualizar todos os pacotes usados no ambiente do utilizador para a versão predefinida

```sh
x env use --upgrade --all
```

Atualizar os pacotes jq, yq e fzf usados no ambiente do utilizador para a versão predefinida

```sh
x env use --upgrade jq yq fzf
```

## Utilização

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | pacote e a sua versão, formato: &lt;nome do pacote&gt;[=&lt;versão&gt;] |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x env use --upgrade](#x-env-use-upgrade) | atualiza a versão do pacote especificado usado no ambiente global, por defeito para a versão 'default' |


### x env use --upgrade

atualiza a versão do pacote especificado usado no ambiente global, por defeito para a versão 'default'


- **Exemplos**:

Atualizar todos os pacotes usados no ambiente do utilizador para a versão predefinida

```sh
x env use --upgrade --all
```

Atualizar os pacotes jq, yq e fzf usados no ambiente do utilizador para a versão predefinida

```sh
x env use --upgrade jq yq fzf
```

- **Utilização**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Pacote e a sua versão, formato: &lt;nome_do_pacote&gt;[=&lt;versão_a_atualizar&gt;] |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x env use --upgrade --all](#x-env-use-upgrade-all) | Atualiza as versões de todos os pacotes no ambiente global |


### x env use --upgrade --all

Atualiza as versões de todos os pacotes no ambiente global


- **Utilização**:

```sh
x env use --upgrade --all
```