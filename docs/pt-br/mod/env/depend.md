---
url: /pt-br/mod/env/depend.md
---
# x env depend

Verificar as dependências dos pacotes

## Exemplo

Encontrar quais pacotes instalados dependem do node

```sh
x env depend dependency node
```

Encontrar as dependências do pacote ts-node

```sh
x env depend dependent ts-node
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | Encontrar as dependências de um pacote especificado |
| [x env depend dependency](#x-env-depend-dependency) | Encontrar os pacotes instalados que dependem de um software especificado |


### x env depend dependent

Encontrar as dependências de um pacote especificado


- **Uso**:

```sh
x env depend dependent
```

### x env depend dependency

Encontrar os pacotes instalados que dependem de um software especificado


- **Uso**:

```sh
x env depend dependency
```