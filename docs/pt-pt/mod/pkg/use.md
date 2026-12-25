---
url: /pt-pt/mod/pkg/use.md
---
# x pkg use

Define o pacote especificado no ambiente global para utilização

## Exemplos

Configura o node para utilização no ambiente global

```sh
x pkg use node
```

Configura o ambiente global para usar a versão 1.17.13 do go, a versão pypy3.9-v7.3.9 do python e a versão v18.12.0 do node

```sh
x pkg use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

## Utilização

```sh
x pkg use [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade](#x-pkg-use-upgrade) | atualiza a versão do pacote especificado usado no ambiente global, por defeito para a versão 'default' |


### x pkg use --upgrade

atualiza a versão do pacote especificado usado no ambiente global, por defeito para a versão 'default'


- **Exemplos**:

Atualiza todos os pacotes usados no ambiente global para a versão predefinida

```sh
x pkg use --upgrade --all
```

Atualiza para a versão predefinida os pacotes jq, yq e fzf usados no ambiente global

```sh
x pkg use --upgrade jq yq fzf
```

- **Utilização**:

```sh
x pkg use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade --all](#x-pkg-use-upgrade-all) | Atualiza as versões de todos os pacotes no ambiente global |


### x pkg use --upgrade --all

Atualiza as versões de todos os pacotes no ambiente global


- **Utilização**:

```sh
x pkg use --upgrade --all
```