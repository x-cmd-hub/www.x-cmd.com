---
url: /pt-pt/mod/docker/cfg.md
---
# x docker cfg

Gerir ficheiros de configuração e preferências relacionadas com o módulo Docker

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | Limpar todas as predefinições da sessão e voltar às predefinições do ficheiro de configuração |
| [x docker cfg cat](#x-docker-cfg-cat) | Mostrar todos os valores predefinidos atuais da sessão |
| [x docker cfg set](#x-docker-cfg-set) | Definir os valores predefinidos da sessão atual do Docker usados pelo módulo |


### x docker cfg clear

Limpar todas as predefinições da sessão e voltar às predefinições do ficheiro de configuração


- **Utilização**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

Mostrar todos os valores predefinidos atuais da sessão


- **Utilização**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

Definir os valores predefinidos da sessão atual do Docker usados pelo módulo


- **Utilização**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar) |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | Imagem predefinida usada para execução baseada em snap |


### x docker cfg set refitcnmirror=

Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar)


- **Utilização**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

Imagem predefinida usada para execução baseada em snap


- **Utilização**:

```sh
x docker cfg|--cfg set snapdefault=
```