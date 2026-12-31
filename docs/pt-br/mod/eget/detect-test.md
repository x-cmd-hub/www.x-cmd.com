---
url: /pt-br/mod/eget/detect-test.md
---
# x eget detect-test

Executar o algoritmo de pontuação com saída detalhada, sem baixar

## Exemplo

Mostrar a pontuação do ripgrep no sistema atual

```sh
x eget detect-test burntsushi/ripgrep
```

Mostrar a pontuação de cli/cli em linux/amd64

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## Uso

```sh
x eget detect-test [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Plataforma de destino (padrão: o sistema atual) |
| `-t`, `--tag` |  | Especificar a tag de versão da release |
