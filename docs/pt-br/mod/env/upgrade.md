---
url: /pt-br/mod/env/upgrade.md
---
# x env upgrade

Atualizar os pacotes no ambiente do usuário para a versão 'default'. Com base em `x pkg upgrade`.

## Exemplo

Atualizar todos os pacotes usados no ambiente do usuário para a versão padrão

```sh
x env upgrade --all
```

Atualizar os pacotes jq, yq e fzf usados no ambiente do usuário para a versão padrão

```sh
x env upgrade jq yq fzf
```

## Uso

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x env upgrade --all](#x-env-upgrade-all) | Atualiza as versões de todos os pacotes no ambiente global |


### x env upgrade --all

Atualiza as versões de todos os pacotes no ambiente global


- **Uso**:

```sh
x env upgrade --all
```