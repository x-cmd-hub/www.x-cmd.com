---
url: /pt-br/mod/pkg/upgrade.md
---
# x pkg upgrade

Atualiza a versão do pacote especificado usado no ambiente global, por padrão para a versão 'default'

## Exemplo

Atualiza todos os pacotes usados no ambiente global para a versão padrão

```sh
x pkg upgrade --all
```

Atualiza para a versão padrão os pacotes jq, yq e fzf usados no ambiente global

```sh
x pkg upgrade jq yq fzf
```

## Uso

```sh
x pkg upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Pacote e sua versão, formato: &lt;nome_do_pacote&gt;[=&lt;versão_a_atualizar&gt;] |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por padrão X |
| `--sphereroot` |  | Caminho raiz do sphere, por padrão $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não especificado, será usado o sistema e a arquitetura de CPU do ambiente atual. |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pkg upgrade --all](#x-pkg-upgrade-all) | Atualiza as versões de todos os pacotes no ambiente global |


### x pkg upgrade --all

Atualiza as versões de todos os pacotes no ambiente global


- **Uso**:

```sh
x pkg upgrade --all
```