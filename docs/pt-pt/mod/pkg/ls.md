---
url: /pt-pt/mod/pkg/ls.md
---
# x pkg ls

Lista todo o software descarregado

## Exemplos

Lista os pacotes instalados e os respetivos números de versão

```sh
x pkg ls
```

Lista todas as versões de java disponíveis para descarregar

```sh
x pkg ls -a java
```

Lista as versões descarregadas do node

```sh
x pkg ls -i node
```

## Utilização

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-a`, `--all` |  | Lista o software ou as versões disponíveis para descarregar |
| `-d`, `--downloaded` |  | Lista todos os candidatos e versões descarregados |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-i`, `--installed` | Lista todos os candidatos e versões descarregados |
