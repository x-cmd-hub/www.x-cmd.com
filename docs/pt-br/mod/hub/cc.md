---
url: /pt-br/mod/hub/cc.md
---
# x hub cc

Compilar scripts em binários na nuvem (suporta Go, Gop, Zig), baixa para o diretório atual por padrão

## Exemplo

Compilar um script na nuvem, o binário é baixado para o diretório atual

```sh
x hub cc <file>
```

Compilar e gerar em um caminho especificado

```sh
x hub cc -o <output_path> <file>
```

Compilar e instalar no caminho do sistema

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## Uso

```sh
x hub cc <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo de script a compilar |
