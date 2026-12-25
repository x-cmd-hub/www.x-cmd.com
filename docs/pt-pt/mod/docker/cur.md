---
url: /pt-pt/mod/docker/cur.md
---
# x docker cur

Gerir os valores predefinidos da sessão atual do Docker

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | Definir os valores predefinidos da sessão atual do Docker usados pelo módulo |


### x docker cur set

Definir os valores predefinidos da sessão atual do Docker usados pelo módulo


- **Utilização**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar) |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | Imagem predefinida usada para execução baseada em snap |


### x docker cur set refitcnmirror=

Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar)


- **Utilização**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

Imagem predefinida usada para execução baseada em snap


- **Utilização**:

```sh
x docker cur|--cur set snapdefault=
```