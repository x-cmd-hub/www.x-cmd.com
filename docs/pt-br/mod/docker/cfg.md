---
url: /pt-br/mod/docker/cfg.md
---
# x docker cfg

Gerenciar arquivos de configuração e preferências relacionadas ao módulo Docker

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | Limpar todos os padrões da sessão e voltar aos padrões do arquivo de configuração |
| [x docker cfg cat](#x-docker-cfg-cat) | Mostrar todos os valores padrão atuais da sessão |
| [x docker cfg set](#x-docker-cfg-set) | Definir os valores padrão da sessão atual do Docker usados pelo módulo |


### x docker cfg clear

Limpar todos os padrões da sessão e voltar aos padrões do arquivo de configuração


- **Uso**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

Mostrar todos os valores padrão atuais da sessão


- **Uso**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

Definir os valores padrão da sessão atual do Docker usados pelo módulo


- **Uso**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar) |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | Imagem padrão usada para execução baseada em snap |


### x docker cfg set refitcnmirror=

Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar)


- **Uso**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

Imagem padrão usada para execução baseada em snap


- **Uso**:

```sh
x docker cfg|--cfg set snapdefault=
```