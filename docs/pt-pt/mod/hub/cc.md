---
url: /pt-pt/mod/hub/cc.md
---
# x hub cc

Compilar scripts em binários na nuvem (compatível com Go, Gop, Zig), descarrega para o diretório atual por defeito

## Exemplos

Compilar um script na nuvem, o binário é descarregado para o diretório atual

```sh
x hub cc <file>
```

Compilar e gerar num caminho especificado

```sh
x hub cc -o <output_path> <file>
```

Compilar e instalar no caminho do sistema

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## Utilização

```sh
x hub cc <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de script a compilar |
