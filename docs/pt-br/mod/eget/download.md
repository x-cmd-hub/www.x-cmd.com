---
url: /pt-br/mod/eget/download.md
---
# x eget download

Baixar e instalar o binário — o comportamento padrão; o subcomando pode ser omitido (`x eget <repo>`)

## Exemplo

Baixar o binário padrão no diretório atual

```sh
x eget BurntSushi/ripgrep
```

Baixar em um diretório específico

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Baixar uma versão específica

```sh
x eget --tag v2.42.1 cli/cli
```

Download multiplataforma

```sh
x eget --system linux/amd64 cli/cli
```

Apenas baixar, sem extrair

```sh
x eget --download-only cli/cli
```

## Uso

```sh
x eget download [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--to` |  | Diretório de instalação (padrão: diretório atual) |
| `-t`, `--tag` |  | Especificar a tag de versão |
| `-s`, `--system` |  | Especificar a plataforma de destino (por ex. linux/amd64, darwin/arm64) |
| `--speed-limit` |  | Limite de estagnação (bytes/s); abaixo disso por N segundos, abortar e tentar novamente via espelho (padrão 50000) |
| `--speed-time` |  | Segundos de velocidade lenta sustentada antes de abortar via espelho (padrão 5) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--download-only` | Baixar apenas o arquivo em tmp, sem extrair |
| `--source` | Baixar o tarball do código-fonte em vez do binário pré-compilado |
| `--pre-release` | Permitir versões preliminares |
| `--forge` | Especificar forge (github / gitlab / codeberg) |
| `-q`, `--quiet` | Modo silencioso |
| `--no-verify` | Ignorar a verificação SHA-256 |
| `--no-mirror` | Desativar a hospedagem do eget; baixar sempre diretamente |
