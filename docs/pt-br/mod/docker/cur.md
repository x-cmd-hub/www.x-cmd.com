---
url: /pt-br/mod/docker/cur.md
---
# x docker cur

Gerenciar os valores padrão da sessão atual do Docker

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | Definir os valores padrão da sessão atual do Docker usados pelo módulo |


### x docker cur set

Definir os valores padrão da sessão atual do Docker usados pelo módulo


- **Uso**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar) |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | Imagem padrão usada para execução baseada em snap |


### x docker cur set refitcnmirror=

Usar o espelho da China durante a reconstrução da imagem (ativar ou desativar)


- **Uso**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

Imagem padrão usada para execução baseada em snap


- **Uso**:

```sh
x docker cur|--cur set snapdefault=
```