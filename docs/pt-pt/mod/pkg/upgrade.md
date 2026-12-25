---
url: /pt-pt/mod/pkg/upgrade.md
---
# x pkg upgrade

Atualiza a versão do pacote especificado usado no ambiente global, por defeito para a versão 'default'

## Exemplos

Atualiza todos os pacotes usados no ambiente global para a versão predefinida

```sh
x pkg upgrade --all
```

Atualiza para a versão predefinida os pacotes jq, yq e fzf usados no ambiente global

```sh
x pkg upgrade jq yq fzf
```

## Utilização

```sh
x pkg upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg upgrade --all](#x-pkg-upgrade-all) | Atualiza as versões de todos os pacotes no ambiente global |


### x pkg upgrade --all

Atualiza as versões de todos os pacotes no ambiente global


- **Utilização**:

```sh
x pkg upgrade --all
```