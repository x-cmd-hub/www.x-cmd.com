---
url: /pt-pt/mod/env/upgrade.md
---
# x env upgrade

Atualizar os pacotes no ambiente do utilizador para a versão 'default'. Com base em `x pkg upgrade`.

## Exemplos

Atualizar todos os pacotes usados no ambiente do utilizador para a versão predefinida

```sh
x env upgrade --all
```

Atualizar os pacotes jq, yq e fzf usados no ambiente do utilizador para a versão predefinida

```sh
x env upgrade jq yq fzf
```

## Utilização

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Pacote e a sua versão, formato: &lt;nome_do_pacote&gt;[=&lt;versão_a_atualizar&gt;] |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador do sphere, por defeito X |
| `--sphereroot` |  | Caminho raiz do sphere, por defeito $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | O sistema e a arquitetura de CPU a que o pacote corresponde, no formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Se não forem especificados, são usados o sistema e a arquitetura de CPU do ambiente atual. |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x env upgrade --all](#x-env-upgrade-all) | Atualiza as versões de todos os pacotes no ambiente global |


### x env upgrade --all

Atualiza as versões de todos os pacotes no ambiente global


- **Utilização**:

```sh
x env upgrade --all
```